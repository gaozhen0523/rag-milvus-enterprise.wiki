
---

## 🧭 **Day 7 — RAG Query & Embedding Pipeline & Benchmark**

> **目标**：打通 `/ingest → worker → Milvus → /query` 全流程，实现可检索、可测量的 RAG 系统主干。

---

### 🧩 1. 项目目标

| 模块                       | 目标                                      |
| ------------------------ | --------------------------------------- |
| `/ingest`                | 文本分块 + embedding 生成 + Milvus 向量入库       |
| `/query`                 | 向量检索接口（统一 Embedding 工厂 + Milvus search） |
| `libs/embedding`         | 规范化 embedding 基类与 dummy 模型              |
| `.env`                   | 全局参数控制（模型类型、维度、度量方式）                    |
| `scripts/bench_query.py` | 性能基准脚本（P50/P95/Mean 延迟）                 |

---

### 🧱 2. 核心改动与结构

| 文件                                 | 说明                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| **`libs/embedding/base.py`**       | 新增 `BaseEmbeddingModel` 抽象基类，统一 `embed_one` / `embed_batch` 接口与 normalize 逻辑 |
| **`libs/embedding/dummy.py`**      | Dummy embedding 实现（可复现随机向量，支持 normalize = True）                              |
| **`libs/embedding/factory.py`**    | 工厂函数 `get_embedding_model()` 支持 dummy / sentence / openai 三种模式（从 `.env` 读取）  |
| **`libs/db/milvus_client.py`**     | 新增 `ensure_index_and_load()` 支持 `.env` 读取 metric 类型 (IP/L2)；增加 dim 一致性 校验    |
| **`services/api_gateway/main.py`** | 实现 `/query` 接口：加载 embedding 模型 → 生成 向量 → Milvus 检索 → 返回 结果                   |
| **`scripts/bench_query.py`**       | 基准测试脚本：多次调用 /query 计算 P50 / P95 / Mean 延迟                                    |
| **`.env`**                         | 统一 `EMBEDDING_MODEL=dummy` 、`EMBEDDING_DIM=768` 、`EMBEDDING_METRIC=IP`       |

---

### ⚙️ 3. 执行流程

#### 🧮 (1) 初始化 Milvus Collection

```bash
python -m scripts.init_collection
```

输出：

```
✅ Connected to Milvus at 127.0.0.1:19530
✅ Created new collection: rag_collection (dim=768)
✅ Index created and collection loaded: rag_collection
```

#### 🧩 (2) 执行 Ingest

```bash
curl -X POST "http://localhost:8000/ingest?dry_run=false" \
     -H "Content-Type: application/json" \
     -d '{"text":"Milvus is a vector database. FastAPI provides API access for retrieval testing."}'
```

输出：

```
✅ Inserted N chunks into Milvus.
```

#### 🔍 (3) 执行 Query Benchmark

```bash
python -m scripts.bench_query
```

输出：

```
✅ Benchmarking http://localhost:8000/query ...
Runs: 10/10 successful
P50: 612.01 ms
P95: 629.45 ms
Mean: 614.98 ms
```

---

### 📊 4. 性能结果

| Metric   | 值 (ms)   | 说明                                     |
| -------- | -------- | -------------------------------------- |
| **P50**  | ≈ 612 ms | 本地单机 FastAPI + Milvus 延迟（含网络 I/O 与序列化） |
| **P95**  | ≈ 629 ms | 高频稳定，无异常峰值                             |
| **Mean** | ≈ 615 ms | 平均响应时间                                 |

✅ 10/10 请求 成功，说明整个 pipeline（chunk → embedding → insert → search）完全闭环。

---

### 🧠 5. 技术要点

* **Embedding 统一入口**：`get_embedding_model()` 由 `.env` 控制，支持 dummy → sentence → openai 平滑切换。
* **度量自动匹配**：

  * 若 embedding 已归一化 → `IP` (内积/cosine)
  * 若 未归一化 → `L2` (欧式距离)
* **Milvus Schema 安全检测**：

  * 自动检查 `dim` 一致性，否则 raise ValueError 提醒重新创建。
* **Benchmark 模块化**：

  * 输出 P50/P95/Mean
  * 后续可集成 Prometheus 或 Grafana 监控。

---

