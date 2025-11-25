

# **Day 10 — Rerank + Pagination for Hybrid Query**

## 🎯 **今日目标**

在已有 Hybrid 检索（Vector + BM25 + RRF）基础上，补齐企业级检索系统的关键能力：

1. **二阶段 Rerank（Re-ranking）**

   * 使用 embedding 重新评估候选 chunk 与 query 的语义相似度
   * 提升检索精度（从 “召回” 到 “精排”）

2. **Pagination（分页）**

   * Hybrid 查询支持 `page / page_size`
   * 前端/用户可浏览更多候选结果

3. **Debug 模式（可观测性增强）**

   * 返回 RRF 结果、候选池、各阶段 latency breakdown
   * 便于模型调优与排错

---

## 📦 **今日核心产出**

### 1) `services/retriever/rerank.py`（新增模块）

实现轻量级 Reranker：

* 基于 DummyEmbeddingModel（可替换为 BGE/Cohere 等）
* 计算余弦相似度
* 加权融合：

  * cosine（主）
  * BM25
  * vector
  * RRF
* 对候选池排序并返回最终得分

公式：

```
rerank_score = α * cos_sim
             + β * bm25_norm
             + γ * vector_norm
             + δ * rrf_norm
```

默认：α=1.0, β=0.2, γ=0.2, δ=0.3

---

### 2) HybridRetriever 改造

新增搜索流程：

```
vector → bm25 → rrf → candidate_pool(top_k)
→ rerank(optional) → pagination → final_results
```

新增能力：

* `rerank=True/False`
* `page` / `page_size`
* `debug=True` 显示所有中间结果（vector/bm25/RRF/candidates）

---

### 3) `/query` API 扩展

新增参数：

| 参数          | 描述          |
| ----------- | ----------- |
| `rerank`    | 是否启用 rerank |
| `page`      | 页码          |
| `page_size` | 每页数量        |
| `debug`     | 返回调试信息      |

返回结构新增：

* `final_results`
* `pagination`
* `debug`
* `latency_ms.rerank`

保持向量模式（hybrid=false）完全兼容。

---

## 🧪 **测试验证**

完成以下用例：

```
/query?q=test&top_k=3
/query?q=test&hybrid=true&rerank=true
/query?q=test&hybrid=true&rerank=true&page=1&page_size=5&debug=true
```

验证要点：

* rerank 后排序明显变化
* latency 中出现 rerank
* debug 内包含全链路结果
* 分页维持正确的 page/page_size/total

全部通过。

---

## 📘 **工程亮点**

* 实现了 **企业级 RAG 的二阶段检索（First-stage retrieval + Re-ranking）**
* 支持向量 & 文本 BM25 多路召回 → 融合 → rerank
* 支持完整 **检索可观测性**（latency breakdown / candidates）
* API 结构对齐业界（OpenAI, Elastic, Vespa 常见结构）

---

## 🔜 **下一步（Day 11 Preview）**

* 查询结构化日志（trace_id）
* Redis 缓存（短期 query cache）
* 完善检索链路 metrics（P50/P95）

---

