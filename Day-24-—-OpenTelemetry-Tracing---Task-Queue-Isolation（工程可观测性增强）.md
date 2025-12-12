
---

# 📘 **Day 24 — OpenTelemetry Tracing + Task Queue Isolation（工程可观测性增强）**

> 日期：2025-12-12
> 进度标签：`observability v1`
> 目标：为 RAG / Dist 两个系统补充基本可观测性能力，完善任务隔离设计，为后续可视化追踪（Tempo / Jaeger）做准备。

---

# #️⃣ **1. 背景**

随着两个项目（AI Infra + Distributed Queue）进入 AWS 部署阶段，我们需要增加：

* **基础链路追踪（Distributed Tracing）**
* **统一 trace_id（HTTP → retriever → worker）**
* **队列任务隔离（不同任务分类）**

本日目标是：

✔ 在 rag-milvus-enterprise 中接入 *轻量级 OTEL tracing*（ConsoleSpanExporter）
✔ 为未来 OTLP Collector 发送埋点做好架构准备
✔ dist 系统实现 **Category-based 队列隔离设计（仅完成架构与接口，不做部署）**

---

# #️⃣ **2. AI 项目：基础 Tracing 接入（OpenTelemetry）**

## ✅ 2.1 增加 OpenTelemetry 自动注入

新增文件：`services/api_gateway/tracing.py`

主要工作：

* 配置 **TracerProvider**
* 配置 **BatchSpanProcessor**
* 将 spans 输出到控制台（用于本地验证）
* 自动 instrument FastAPI / Requests

---

## ✅ 2.2 在 API Gateway 加入 trace_id 中间件

新增一个 HTTP middleware：

```python
@app.middleware("http")
async def inject_trace_id(request, call_next):
    span = trace.get_current_span()
    trace_id = format(span.get_span_context().trace_id, "032x")

    request.state.trace_id = trace_id

    response = await call_next(request)
    response.headers["X-Trace-ID"] = trace_id
    return response
```

功能包括：

* 为每个请求生成 **稳定 trace_id**
* 下传给 Python 日志 / Query Logger
* 写回 **响应头 X-Trace-ID**
* retriever 内部可以自动感知当前 trace

---

## ✅ 2.3 Retriever 内部自动生成子 span

验证结果：

* `vector.search`
* `bm25.search`
* `hybrid.search`
* `rrf.merge`（如启用）

均打印在控制台：

```
{
  "name": "vector.search",
  "trace_id": "3a1e31064eb251350495a40efe3b8b91"
  ...
}
```

说明 OpenTelemetry 已成功捕获内部调用链。

---

## ✅ 2.4 OTLP（未来接入项）

当前我们使用：

```
ConsoleSpanExporter
```

后续（进入 Week 4）会替换为 **OTLPSpanExporter**，将 trace 发至：

* Grafana Tempo（推荐）
* Jaeger
* AWS OTEL Collector

改动量极小，只需替换 exporter：

```python
OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")
```

---

# #️⃣ **3. Dist 项目：队列隔离（Task Queue Isolation）设计**

本日完成的不是代码，而是 **隔离策略设计文档 + API 建议**。

未来会将不同任务分离到不同队列，避免竞态与队头阻塞（head-of-line blocking）。

## 🎯 场景例子

* 高优先级：同步任务（例如支付、通知）
* 中优先级：分析任务（embedding、统计）
* 低优先级：批处理、数据修复

## 🧩 隔离设计（最终定稿）

| 类型     | 队列             | 行为          | 失败策略               |
| ------ | -------------- | ----------- | ------------------ |
| high   | `queue:high`   | worker 数量最高 | retry: fast        |
| medium | `queue:medium` | 默认队列        | retry: exponential |
| low    | `queue:low`    | 限制 worker   | retry: slow + DLQ  |

Worker 将通过：

```python
queue.dequeue_priority()
```

自动选择优先级队列（高 → 中 → 低）。

Scheduler（retry queue）将继续统一处理。

---

# #️⃣ **4. curl 测试记录**

## RAG Query

### 纯向量检索（vector search）

```bash
curl -i "http://localhost:8000/query?q=RAGsystems&top_k=5"
```

### Hybrid 检索

```bash
curl -i "http://localhost:8000/query?q=vectorsearchandbm25&hybrid=true&top_k=5"
```

Trace 头将出现在响应：

```
x-trace-id: 3a1e31064eb251350495a40efe3b8b91
```

---

# #️⃣ **5. 今日产出**

### ✔ rag-milvus-enterprise

* 基础 tracing 接入（OpenTelemetry）
* 中间件：`trace_id` 自动注入
* retriever 子 span 可见
* query 日志写入带 traceid 的结构化 JSON
* curl 测试通过

### ✔ distributed-task-queue-aws

* “任务类别隔离（Queue Isolation）”方案定稿
* worker / scheduler 架构无冲突，可增量升级

---

# #️⃣ **6. 明日计划（Day 25）**

| 项    | 内容                              |
| ---- | ------------------------------- |
| AI   | 增加 API Key + Rate Limit（轻量版）    |
| AI   | 分层缓存（query cache + chunk cache） |
| Dist | 幂等性策略补强（去重缓存 / 一致性案例）           |
| 产出   | 两个 PR + Wiki                    |

---

# 🎉 **本日总结**

Day 24 已成功实现：

* 可观测性（Tracing v1）
* 可追踪请求链路（X-Trace-ID）
* 队列隔离设计（Isolation v1）

是非常关键的一天，为后续云上 observability 奠定基础。

---


