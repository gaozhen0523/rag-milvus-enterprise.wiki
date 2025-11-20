

# **Day 9 — Hybrid + RRF 融合（Retrieval Fusion）**

**今日目标：为 Hybrid 检索加入 Reciprocal Rank Fusion（RRF）并规范 `/query` 响应结构。**

### ✅ 主要产出

1. **新增 RRF 模块**

   * 新增：`libs/retriever/rrf.py`
   * 实现 Reciprocal Rank Fusion（RRF）：
     [
     RRF(d) = \sum_s \frac{1}{k + rank_s(d)}
     ]
   * 支持对 vector 与 BM25 两个检索路线做 rank-level 融合
   * 解决不同检索模型 score 不同尺度的问题

2. **HybridRetriever 升级**

   * 为 hybrid 搜索添加：

     * `vector_results`
     * `bm25_results`
     * **`fused_results`（RRF 融合结果）**
     * `latency_ms`（vector / bm25 / fusion / total）
   * 融合后的单条结果结构包含：

     * `doc_id`
     * `chunk_id`
     * `text`
     * `score_vector`
     * `score_bm25`
     * `rrf_score`
     * `sources`（vector / bm25 / both）

3. **/query 响应结构统一**

   * vector-only 模式与 hybrid 模式完全对齐字段（便于前端、bench、评估）
   * 新增：

     * `top_k`
     * `latency_ms`
     * 正规化的 result item 字段（统一 text / doc_id / chunk_id）

4. **Bugfix**

   * 修复 vector-only 分支的缩进问题，避免结果被丢弃。

---

### 🧪 示例（Hybrid）

```
/query?q=test&hybrid=true&vector_k=5&bm25_k=5
```

返回：

```
{
  "query": "test",
  "hybrid": true,
  "latency_ms": {
    "vector": 9.1,
    "bm25": 3.0,
    "fusion": 0.15,
    "total": 12.5
  },
  "results": [
    {
      "doc_id": "test_doc_1",
      "chunk_id": 0,
      "text": "...",
      "score_vector": 0.67,
      "score_bm25": 3.45,
      "rrf_score": 0.021,
      "sources": ["vector", "bm25"]
    }
  ]
}
```

---
