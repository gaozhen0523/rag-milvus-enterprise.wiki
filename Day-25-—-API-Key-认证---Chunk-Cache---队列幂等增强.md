
---

# 📘 **Day 25 — API Key 认证 + Chunk Cache + 队列幂等增强（Wiki）**

本日主要内容：

* 🔐 **RAG API Gateway 增加 API Key 认证**
* ⚡ **Chunk 去重缓存（避免重复嵌入 & 重复写入 Milvus）**
* 🔁 **分布式任务队列：幂等增强（biz_key 一致性）**
* 🔒 **processing lock（避免相同任务并发执行）**
* 🧪 完整测试用例

---

# ---------------------------------------------------------

# 🔐 1. API Key 认证（rag-milvus-enterprise）

# ---------------------------------------------------------

## ✨ 背景

RAG 系统已对外提供 `/query`、`/ingest` 接口，默认无鉴权。
Day25 引入 **简单有效的 API Key 模式**：

* Token 来自环境变量 `API_GATEWAY_TOKEN`
* 客户端通过 Header `X-API-Key` 传入
* `/health` 不需要鉴权（用于 ALB、K8s、监控探活）
* 生产场景可进一步扩展到：

  * JWT
  * HMAC request signing
  * 客户 / 用户级别的 rate-limit

---

## 🧩 代码结构（简化版）

```python
API_GATEWAY_TOKEN = os.getenv("API_GATEWAY_TOKEN")

def require_api_key(request: Request):
    if not API_GATEWAY_TOKEN:
        return
    key = request.headers.get("X-API-Key")
    if key != API_GATEWAY_TOKEN:
        raise HTTPException(status_code=401, detail="Invalid API Key")
```

然后在 `/ingest` `/query` 注入依赖：

```python
api_ok: None = Depends(require_api_key)
```

---

## 🔧 使用方法

### 本地：

```
export API_GATEWAY_TOKEN="123"
```

### 请求时携带：

```
-H "X-API-Key: 123"
```

---

# ---------------------------------------------------------

# ⚡ 2. Chunk Cache（避免重复嵌入 & 避免重复写入 Milvus）

# ---------------------------------------------------------

## ✨ 动机

RAG ingest 过程中常见情况：

* 用户反复上传重复文档
* 长文本中部分内容重复
* 多文档共享大量内容（如 FAQ、合同模板）

如果每次 ingest 都重新 chunk + embed + insert，会非常浪费：

* 吞吐降低
* Milvus 数据膨胀
* 向量冗余导致 query 性能下降

---

## 🧠 核心思想：**Chunk 级别去重**

* 使用 **MD5(text)** 作为 chunk 唯一标识
* 存入 Redis（TTL=24h，可调）
* 在 ingest 阶段过滤掉所有重复 chunks
* 调用新增的 `process_document_incremental()` 仅写入新增 chunk

---

## 🏗️ 工作流程（示意）

```
原始文本
   ↓ chunk()
多个 chunks
   ↓ 对每个 chunk 做 MD5
查询 Redis chunk:{md5}
   - 已存在 → 跳过
   - 不存在 → 新增 chunk
   ↓
process_document_incremental()
   ↓
Milvus insert（仅新增）
```

---

## 🧩 新增 API：process_document_incremental()

**不破坏原先 Day13 的大文件 ingest 逻辑**。
用于插入 *已经过滤后的 chunk 列表*。

```python
def process_document_incremental(doc_id, chunks, metadata):
    # embed → insert → flush
```

---

## 🧪 测试结果（实际验证）

### 第一次 ingest

```
Inserted 2 chunks
```

### 第二次（相同文本）

```
Inserted 0 chunks
```

### 第二次（部分重复文本）

```
Inserted 1 chunks
```

✔️ 去重策略完全生效
✔️ Milvus schema 使用 `auto_id=True` → 不存在主键冲突风险

---

# ---------------------------------------------------------

# 🔁 3. 分布式队列：幂等增强（API 侧）

# ---------------------------------------------------------

## ✨ 背景

原有幂等设计：

```
if biz_key exists → reused = True
```

但不足点：

* 正在执行中的任务未被写入 idempotency key，API 可能误判 “不存在”
* 导致两个 worker 并发执行同一个业务任务 → 业务不一致 / 扣费两次 / 下单多单

---

## 🧩 增强后逻辑（完整一致性）

### API /tasks 新逻辑：

```
if biz_key in idempotency:
    reused = True
elif biz_key in processing:
    reused = True
else:
    enqueue new task
```

也就是：

### ✔️ 已入队 → reused

### ✔️ 正在被 worker 执行 → reused

### ✔️ 不存在 → 创建任务

这样才能保证同一 biz_key 全程只有一个任务生命周期。

---

# ---------------------------------------------------------

# 🔒 4. processing lock（队列层）

# ---------------------------------------------------------

## ✨ 动机

一个 biz_key 在执行过程中再次提交，API 必须返回 reused，但 worker 也必须保证：

### ✔️ 同一个任务 **不能被两个 worker 并行执行**

否则业务会出现：

* 数据库更新重复
* 外部 API 触发两次
* 财务事件重复记账

---

## 🧩 设计

在 Redis 设置：

```
processing:{biz_key} = task_id (TTL=3600)
```

### Worker 流程：

```
if not start_processing(biz_key, task_id):
    push_retry(task, delay=1)
    continue

try:
    execute()
finally:
    end_processing(biz_key)
```

---

## 🧪 实测行为

```
提交 slow01 → reused:false
worker 执行中
再次提交 slow01 → reused:true（未新建任务）
worker 日志出现 [processing-lock]
```

行为完全符合预期。

---

# ---------------------------------------------------------

# 🧪 5. Day25 完整测试用例

# ---------------------------------------------------------

### 🔹 **(1) API Key**

```
curl ... -H "X-API-Key: 123"
```

返回正常。
不带 key → `401 Invalid API Key`。

---

### 🔹 **(2) Chunk 去重**

重复文本 → 第二次 `Inserted 0 chunks`。

---

### 🔹 **(3) 幂等性（API 层）**

```
POST /tasks?biz_key=test123
→ reused=false

POST /tasks?biz_key=test123
→ reused=true
```

---

### 🔹 **(4) processing lock（worker 层）**

worker 正在处理某个 biz_key：

API 再次提交：

```
reused=true
```

worker 日志：

```
[processing-lock] biz_key=slow01 already processing
```

---

### 🔹 **(5) 重试 + DLQ**

force_fail → worker retry 3 次 → push DLQ
`/dlq` 可看到任务。

---

# ---------------------------------------------------------

# 🧩 6. 面试可讲的亮点总结（可直接贴到简历）

# ---------------------------------------------------------

### ✔️ API Gateway 增加轻量级鉴权（支持扩展为多租户 / Rate Limit）

### ✔️ RAG ingest 增加 chunk 去重 → 生产级优化点

* 避免重复向量写入
* 减少 Milvus 写入压力
* 降低存储成本
* 提升 Hybrid Query 性能

### ✔️ 分布式队列的“完整幂等性”设计（强一致性）

包括：

1. API 层幂等
2. Worker 层处理锁（processing lock）
3. 重试 → DLQ 完整链路
4. 解决“双写”与“并发执行”业务风险

这是 **真实企业级任务队列必须具备** 的能力。

---


