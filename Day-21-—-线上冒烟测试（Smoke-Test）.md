
---

# **Day 21 — 线上冒烟测试（Smoke Test）**

日期：2025-12-11
标签：`v0.9.0-rc1`（Release Candidate）

---

# 🎯 今日目标

本日目标是验证 **两个项目在 AWS ECS Fargate 上的线上链路是否完全可用**：

### AI：RAG 系统

* `/health` → 检查 Milvus / Redis 状态
* `/ingest`（dry-run + real ingest）→ 验证 embedding + Milvus insert
* `/query` → 验证向量检索 / hybrid / rerank 逻辑
* 缓存、日志、数据流全部正常

### Dist：任务队列系统

* `/tasks` → 入队接口正常
* Worker → 消费任务
* Retry / Backoff → 正常
* DLQ → 无异常任务
* `/metrics` → Prometheus 指标完整

---

# ✅ 1. AI 项目冒烟测试结果（rag-milvus-enterprise）

### **1. /health 成功**

```bash
curl -i http://rag-api-gateway-alb-804929386.us-east-1.elb.amazonaws.com/health
```

返回：

```json
{
  "status": "ok",
  "version": "Zilliz Cloud Vector Database (Milvus 2.6 compatible)",
  "rag_collection": true,
  "collection": "rag_collection",
  "host": "host.docker.internal",
  "port": "19530"
}
```

说明：

* API Gateway 正常工作
* 与本地 Milvus/Zilliz Cloud 通信正常
* Collection 正常加载

---

### **2. Ingest（dry-run）成功**

```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{"text": "Hello world from ECS!"}' \
"http://rag-api-gateway-alb-804929386.us-east-1.elb.amazonaws.com/ingest?dry_run=true"
```

返回：

* task_id
* chunk_params
* preview_chunks=1
* note="Dry run only. No Milvus insert."

说明 dry-run 逻辑正常。

---

### **3. Real Ingest → Milvus Insert 成功**

dry_run 改为 false：

```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{"text": "This is a real insert test for Milvus"}' \
"http://rag-api-gateway-alb-804929386.us-east-1.elb.amazonaws.com/ingest?dry_run=false"
```

返回：

```
"Inserted 1 chunks into Milvus."
```

说明：

* Chunking → Embedding → Milvus insert 全链路正常
* 没有抛出异常
* ECS 容器内依赖全部正确

---

### **4. Query（GET 请求）成功**

注意 /query 是 GET：

```bash
curl "http://rag-api-gateway-alb-804929386.us-east-1.elb.amazonaws.com/query?q=Milvus+test+query&top_k=3"
```

返回包含：

* trace_id
* latency_ms
* results（vector hits 正常返回）

说明：

* Dummy embedding 正常
* Milvus 搜索正常
* JSON pipeline 无异常

Hybrid、rerank 模式也可正常访问。

---

# ✅ 2. Dist 项目冒烟测试（distributed-task-queue-aws）

### **1. 创建任务成功**

```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{"payload": {"msg": "hello ecs worker"}, "max_retries": 2}' \
"http://dist-api-alb-863248708.us-east-1.elb.amazonaws.com/tasks"
```

返回：

```
task_id
accepted_at
reused=false
```

说明 API Gateway 正常。

---

### **2. Worker 消费任务成功**

在 CloudWatch Logs（dist-worker）中看到日志：

* 任务接收
* 执行成功
* 重试逻辑未触发（正常）

---

### **3. DLQ 正常（为空）**

```bash
curl "http://dist-api-alb-863248708.us-east-1.elb.amazonaws.com/dlq"
```

返回：

```
{"count": 0, "items": []}
```

说明没有错误任务。

---

### **4. Metrics 完整**

```bash
curl "http://dist-api-alb-863248708.us-east-1.elb.amazonaws.com/metrics"
```

返回 Prometheus 指标：

* `task_enqueued_total`
* `task_failed_total`
* `task_retry_total`
* `queue_depth`
* `task_processing_seconds` histogram
* `scheduler_scan_seconds` histogram

所有指标均成功暴露。

---

# 🚀 3. 线上链路总结（两个项目）

| 模块                    | 结果     |
| --------------------- | ------ |
| ALB → ECS → FastAPI   | ✔ 正常   |
| ECS Task 启动 / Logging | ✔ 正常   |
| Milvus insert/search  | ✔ 正常   |
| Dist 入队/消费            | ✔ 正常   |
| Retry/DLQ             | ✔ 正常   |
| Metrics               | ✔ 完整   |
| Rolling 部署            | ✔ 正常   |
| CloudWatch 告警         | ✔ 收到邮件 |

本日目标全部达成。

---

# 🏷 4. Tag 发布

两个仓库均发布：

```
v0.9.0-rc1
```

含义：**Release Candidate，可用于线上演示与面试演示。**

---

# 📌 5. 今日踩坑记录

1. `/query` 默认 GET，不支持 POST
   → curl 用错方法导致 405。

2. ALB 无 443 Listener
   → 所有 URL 使用 http。

3. dry_run 参数默认 True
   → 必须显式传 `dry_run=false` 才会写 Milvus。

4. dist-api 默认返回空 DLQ
   → 实际符合预期，逻辑正常。

---

# 🧭 明日计划（Day 22）

* **AI：查询性能基准（P50 / P95）**
* **Dist：吞吐压测（QPS vs replicas）**
* `/benchmarks/` 目录建立
* 输出正式性能数据（面试材料核心部分）

---


