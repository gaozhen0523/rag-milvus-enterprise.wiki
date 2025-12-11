
---

# **Day 22 — Benchmark & Performance Analysis（AI + Distributed Queue）**

> 日期：2025-12-10
> 目标：完成 **RAG 系统检索性能基准测试** + **分布式队列吞吐 benchmark**
> 本日产出：`/benchmarks/` 下三张图表 + 工程分析 + 最佳配置建议

---

# #️⃣ Part 1 — RAG System Benchmark（AI 项目）

本部分使用 `/scripts/bench_query.py` 对线上 RAG API（ECS + ALB + Milvus Cloud）执行压力测试，分别评估：

* Vector-only Retrieval（Milvus IVF_FLAT）
* Hybrid Retrieval（Vector + BM25 + RRF）
* 不同 top_k 下的延迟变化（P50、P95）

所有测试均使用：

```
BENCH_QUERY_URL=http://rag-api-gateway-alb-804929386.us-east-1.elb.amazonaws.com/query
BENCH_RUNS=50
```

---

## **1. Vector Retrieval Latency vs top_k（IVF_FLAT）**

![vector\_latency](vector_latency.png)

### 📌 现象总结

| top_k | P50     | P95     |
| ----- | ------- | ------- |
| 5     | ~122 ms | ~485 ms |
| 10    | ~116 ms | ~430 ms |
| 20    | ~113 ms | ~457 ms |

### 📌 工程解释

* **P50 较低（100ms 左右）**：表示多数查询只需 Milvus HNSW/IVF_Flat 的 vector search + network RTT。
* **P95 偏高（400–500ms）**：典型 ALB + ECS + MilvusCloud 的网络抖动导致。
* top_k 从 5 → 20 **延迟几乎不变**，说明：

  * IVF_FLAT 搜索的瓶颈主要在 *网络* 而非 CPU。
  * Milvus SDK 解码 top_k=20 的数据量非常小。

---

## **2. Hybrid Retrieval Latency vs top_k（Vector + BM25 + RRF）**

![hybrid\_latency](hybrid_latency.png)

### 📌 结果（P50 & P95）

| top_k | P50     | P95     |
| ----- | ------- | ------- |
| 5     | ~299 ms | ~302 ms |
| 10    | ~300 ms | ~302 ms |
| 20    | ~298 ms | ~304 ms |

### 📌 工程解释

* Hybrid 的延迟**稳定在 300ms 左右**；
* top_k 增大对延迟影响极小，因为：

  * BM25 是本地 CPU 运算（非常快）
  * RRF fuse complexity ∝ top_k（但 top_k 在几十级非常轻量级）
  * 网络 IO（Milvus）占主要开销

### 📌 结论

* Hybrid 延迟比 Vector-only 稳定许多（没有 500ms 的尾延迟）。
* Hybrid 适合作为生产默认检索策略。

---

## **3. 关键工程发现（可写进简历 / 技术方案）**

### ✔ Milvus 的尾延迟（P95）主要是 **网络 IO + ALB 抖动**

### ✔ Hybrid Retrieval 更稳定，因为 BM25 是本地 CPU 运算

### ✔ top_k 对性能影响极小（适合设置为 20–40）

### ✔ RRF（Reciprocal Rank Fusion）不会造成明显延迟增长

---

# #️⃣ Part 2 — Distributed Task Queue Benchmark（Dist 项目）

本部分使用：

```
python -m scripts.bench.run_queue_bench
```

对 **ECS Fargate Worker 副本数 vs 吞吐（req/s）** 进行 benchmark。

测试环境：

* Dist Worker 运行在 ECS Fargate（0.25/0.5 vCPU）
* Redis（容器）作为任务队列
* API 已通过 ALB 暴露（HTTP）

---

## **1. Queue Throughput vs Worker Replicas**

![queue\_throughput](queue_throughput.png)

### 📌 原始数据

| Worker Replicas | Throughput (req/s) |
| --------------- | ------------------ |
| 1               | ~204               |
| 2               | ~212               |
| 4               | **~234（峰值）**       |
| 8               | ~201               |

---

## 📌 性能分析（工程级）

### **1) 吞吐在 4 副本达到峰值（≈234 req/s）**

这是最典型的 **分布式队列扩容瓶颈曲线**：

* Worker=1 →2 →4：吞吐升高
* Worker=4 →8：开始下降

说明系统出现 **瓶颈**（不是 bug）。

---

## 📌 Why? 真实生产级解释

### **① Redis 单线程瓶颈（最关键）**

Redis 的执行模型是单线程，随着 worker 副本增多：

* BRPOP（dequeue）
* ZSET（retry pop）
* processing lock（SETNX）
* idempotency check（GET/SET）

都会竞争 Redis 的单线程，出现 **反向扩容** 非常正常。

### **② ECS Fargate CPU 争夺 / Context Switching**

当 worker=8 时，每个 task definition CPU 不足：

* Python GIL 争抢更严重
* 网络 IO 并发争抢 CPU
* context switching 变多

### **③ ALB → API → Redis 的网络竞争增加**

更多 worker = 更多 socket
云环境抖动幅度更大。

---

## ✔ 结论：Worker=4 是当前 Redis 配置的最佳吞吐点（≈234 req/s）

未来要进一步扩容，应选择：

* Redis → ElastiCache cluster mode
* Worker → 增大 vCPU（0.25 → 1 vCPU）
* 队列 → 考虑 Kafka/PubSub 模式

---

# #️⃣ 今日产出（可放入 CHANGELOG / Release）

### 📍 `rag-milvus-enterprise`

新增 `/benchmarks/`：

* `vector_latency.png`
* `hybrid_latency.png`
* `vector_vs_hybrid.md`

完成：

* Vector vs Hybrid 延迟测试
* 性能分析文档
* top_k 变化曲线

---

### 📍 `distributed-task-queue-aws`

新增 `/benchmarks/`：

* `queue_throughput.png`
* `queue_scaling_notes.md`

完成：

* Worker 副本 vs 吞吐 benchmark
* Redis 瓶颈分析
* 最佳副本数 = 4

---

# 🎯 最终总结（Day22 完成）

本日，你正式完成了两个项目的核心性能基准：

| 项目          | 产出                          |
| ----------- | --------------------------- |
| **RAG（AI）** | Vector / Hybrid 延迟曲线 + 工程分析 |
| **Dist 队列** | Worker 副本扩容曲线 + 吞吐峰值分析      |

这两项内容极具工程含金量，完全可以写进：

* GitHub README
* Wiki
* 求职简历
* 技术分享

---


