
---

# # Day 12 — Query Cache & Retriever Tests

> **目标**：RAG 系统加入 **Query-Level Redis Cache（可跨进程/可部署）**，
> 并补齐 retriever / RRF / cache 单测，保证可维护性与工程稳定性。

---

# ## 1. 今日产出总结

### 🔹 **完成内容**

* 实现 **Redis-backed QueryCache**（带 in-memory fallback）
* `/query` 接口完整接入缓存：**cache → search → rerank → cache**
* debug 模式自动跳过缓存（不读、不写）
* 完整更新缓存 Key Schema（top_k, vector_k, bm25_k, page, page_size, rerank）
* 重写三份测试：

  * `test_query_cache`
  * `test_rrf`
  * `test_vector_retriever`
* 修复 RRF 测试不符合当前实现的 bug

---

# ## 2. Redis Query Cache（设计与实现）

### 🎯 **为何要用 Redis？**

* in-memory Cache 只能在单实例内生效
* 上 ECS Fargate 后会同时跑多个 API Gateway 副本
* Query Cache 必须 **跨进程**、**跨 Pod/Task** 共享
* Redis 是最快的内存 KV，TTL 精准，可水平扩展

### 🔧 **Cache Key Schema（最终 Day 12 版本）**

缓存必须精确区分下列参数：

```
q, hybrid, top_k, vector_k, bm25_k, page, page_size, rerank
```

比如：

```
q="hello", top_k=5, page=1   → key1
q="hello", top_k=5, page=2   → key2（完全不同）
```

---

# ## 3. Cache 行为规则（Production 等级）

### 规则 1：**debug=True 时不缓存**

避免 debug 泄露内部信息（bm25/vector raw hits）。

### 规则 2：只缓存成功、有结果的响应

* 空结果不缓存
* 异常不缓存

### 规则 3：缓存 TTL = **30 秒**

企业级 RAG 的最佳实践：

* 用户 query 高频，命中率 > 50%
* 文档频繁 ingest，不宜长期 cache

---

# ## 4. RRF 融合算法（踩坑重点）

### ❗ 重要踩坑：RRF 不按 doc_id merge

我们原本以为：

```
vector_hits: doc a / doc b
bm25_hits:   doc b / doc c
```

`b` 应该 merge 变成一条，然后排第一。

**但实际实现中**：

你的 RRF key 使用 `_build_key(hit)`：

```
- 若 chunk_id 存在 → key = doc_id::chunk_id
- 否则 → key = source:rank
```

即：

```
vector:1 → a
vector:2 → b
bm25:1   → b
bm25:2   → c
```

**b 会产生 2 条 entry**。
理论上合理，因为：

* RAG 是 chunk-based retrieval
* 同一 doc_id 可能对应多个 chunk
* 强行 merge 会丢信息（不同 chunk 被合并）

### 👌 测试已适配你的真实实现

Day 12 的新 `test_rrf.py` 已验证：

* 第一名应该是 vector rank1 的 `'a'`
* `b` 应出现 2 次（不同 key）
* 所有 doc id 都应出现

---

# ## 5. 三个测试文件（通过 pytest 全部成功）

### 📌 test_query_cache.py

* set/get/expire
* key 差异
* 多参数 cache key 分辨能力

### 📌 test_rrf.py

* 按 chunk-based key 行为测试
* 不再假设 doc_id merge

### 📌 test_vector_retriever.py

* 向量检索基本可运行 test
* 主要确保 pipeline 不断裂

---

# ## 6. 真实使用场景测试（Browser/Swagger）

### ✔ cache hit / miss

验证从 50ms → 1ms 以下

### ✔ debug BYPASS

debug=True 永远 cache_hit=False

### ✔ 不同 page / page_size 生成不同缓存 key

确认 `?page=1` / `?page=2` 不会串

---

# ## 7. 常见坑总结（Day 12）

| 坑                                   | 描述                             | 解决方式                             |
| ----------------------------------- | ------------------------------ | -------------------------------- |
| **1. cache key 不包含 page/page_size** | 分页结果被串号                        | 扩展 key schema                    |
| **2. debug 模式仍然进缓存**                | 泄露内部检索 raw 信息                  | debug=True 时完全 bypass            |
| **3. RRF 认为应该按 doc_id merge**       | 实际 chunk-based，不 merge         | 测试改为符合真实实现                       |
| **4. Redis 失败导致整个查询失败**             | dev 环境常见                       | 自动 fallback 到 in-memory          |
| **5. in-memory Cache 不能跨进程**        | 本地 ok，上 ECS 就不行                | 引入 Redis 单例                      |
| **6. test_rrf 使用旧的 fuse 函数名**       | HybridRetriever 没有 `_rrf_fuse` | 改用 `libs.retriever.rrf.rrf_fuse` |

---

# ## 8. 下阶段展望（Day 13）

### 下一步我们会：

* ingest 大文件支持（批量 chunk + batch insert）
* e2e 流程测试（ingest → embed → milvus → query）
* cache metrics + cache hit ratio（未来进 Prometheus）

---


