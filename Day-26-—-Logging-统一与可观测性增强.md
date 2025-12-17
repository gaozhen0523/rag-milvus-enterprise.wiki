
---

# 📘 **Wiki 文档：Day 26 — Logging 统一与可观测性增强**

---

## 🎯 **背景与目标**

随着两个项目（RAG 系统 & 分布式任务队列）演进，组件数量不断增加：
API → Worker → Scheduler → Retriever → Milvus → Redis → ALB → ECS → CloudWatch…

在多服务、多模块的架构下，如果：

* 各服务日志字段不一致
* 无统一 trace_id
* 无法跨组件查询链路
* 无结构化日志（JSON）

会导致**排查问题非常困难**。

因此 Day 26 的核心目标是：

> **实现两个项目的日志标准化、可观测性增强、故障排查链路打通。**

---

## ✅ **主要产出**

### 1. 新增统一结构化日志模块

两个项目新增：

```
libs/logging/structured_logger.py
```

特性：

* JSON 格式输出
* 自动带上：

  * `trace_id`
  * `correlation_id`
  * `service`
  * `env`
  * `timestamp`
* 与 CloudWatch / Loki / ELK 兼容

### 2. 统一 trace_id / correlation_id 注入流程

标准规则：

| 字段               | 来源                  | 用途                 |
| ---------------- | ------------------- | ------------------ |
| `trace_id`       | 请求入口生成或透传           | 用于跨服务串联链路          |
| `correlation_id` | 调用方业务端提供            | 用于区分某用户/某批请求等业务逻辑  |
| `service`        | ECS Task Definition | CloudWatch 按服务维度检索 |
| `env`            | ECS Task Definition | dev / prod 区分      |

落地方式：

#### API Gateway（RAG 项目）

* 从 `X-Trace-Id` / `X-Correlation-Id` 读取
* 若未提供，trace_id 自动生成
* 注入 `request.state.trace_id`
* 返回响应带上 trace_id

#### Dist API（任务队列）

* 同样逻辑
* trace_id、correlation_id 会写入任务 payload，传递给 worker/scheduler

---

### 3. API 服务与 Dist API 全面切换为结构化日志

所有日志现在类似：

```json
{
  "timestamp": "2025-12-16T22:18:01.218Z",
  "level": "INFO",
  "service": "rag-api-gateway",
  "env": "dev",
  "trace_id": "5b19e...",
  "correlation_id": null,
  "message": "INGEST_ACCEPTED",
  "extra": {
    "task_id": "8e6f-...",
    "kind": "text",
    "chunk": {"strategy": "sentence", "size": 800, "overlap": 100},
    "dry_run": true
  }
}
```

优势：

* 结构化字段可聚合
* CloudWatch Logs Insights 查询极其友好
* 调试链路只需 `filter trace_id = 'xxx'`
* 为未来 OpenTelemetry 全链路 tracing 做铺垫

---

### 4. 任务队列：Task API 注入 trace_id + payload 透传

`POST /tasks`：

* 从 header 注入 trace_id
* 创建任务时写入 payload

worker 处理日志将自动包含 trace_id（Day 27 完成）。

---

## 📈 **效果与收益**

* **排查错误可在 CloudWatch 一键查询全链路**
* **RAG 的 query → Retriever → Milvus → Cache → API 的链路首次可视化**
* **队列系统的 enqueue → worker → retry → DLQ 可用 trace_id 串联**
* **所有日志统一形态，避免 grep 解析困难**
* **运维成本大幅降低**

---

## 📌 下一步（Day 27）

* 对 worker / scheduler 接入 structured_logger
* trace_id 完整贯穿 ingest → embed → milvus → query
* Scheduler 迁移任务也保留 trace_id
* Wiki 增补可观测性章节

---

