

# 🗂️ **Day 8（≈3–3.5h）Hybrid Retrieval：向量检索 + BM25 检索**

## 快速恢复仓库
python -m scripts.init_collection
python -m scripts.load_test_corpus --file sample.txt
---

## 📌 今日目标

* 实现 **全文检索（BM25）**，补上向量检索盲点（无法处理关键词匹配）
* 增加 **混合检索 Hybrid Retrieval（初版）**
* 扩展 `/query` 参数：`hybrid / vector_k / bm25_k`
* 增加脚本：批量插入长文本 → 构建 BM25 corpus
* 修复大量细节问题（Milvus metric、空 corpus、meta 无 text 等）

---

# 🧩 **今日产出（代码）**

### 1. retriever 模块新增三个核心组件

* `retriever/vector_retriever.py`
* `retriever/bm25_retriever.py`
* `retriever/hybrid_retriever.py`

Hybrid Retriever（执行流程）：

1. 先 Milvus 做向量 ANN 检索
2. 再 BM25 做全文检索
3. Day 8：简单合并
4. Day 9：会加 **RRF 融合 ranking**

---

### 2. API Gateway 增加 Hybrid query

`GET /query?hybrid=true&vector_k=5&bm25_k=5`

---

### 3. MilvusClientFactory 增强

* search_vectors 统一返回格式（score/doc_id/chunk_id/meta）
* meta 中加入 `"text"`（非常关键）

---

### 4. 额外脚本

`scripts/load_test_corpus.py`
用于批量导入本文测试用长段落（BM25 就靠这个 corpus）

---

# ⚠️ **Day 8 踩坑与解决方案**

整理得很完整，保证未来重装环境不会踩二次坑。

---

## 🧱 1. **Milvus collection 消失 / volume 未持久化？**

现象：
Milvus startup 显示 **Existing collections: []**，而你之前明明插入过。

原因：
WSL + Docker Desktop 的 volume 偶发 mapping bug（你也看到：`nov 4` 的旧数据，但新 Milvus 容器没关联到那条 volume）。

解决：

* 看 volume mapping：`docker inspect milvus-standalone | grep Source -n`
* 重新 init collection + load_demo_corpus

最终确认 volume 正常后恢复运行。

---

## 🧱 2. **BM25 空 corpus → ZeroDivisionError**

rank_bm25 初始化时：

```
avgdl = num_doc / corpus_size
```

如果 corpus_size = 0 → crash。

解决：

在 BM25Retriever 加：

```python
if not rows:
    self.corpus = []
    self.bm25 = None
    return
```

---

## 🧱 3. **meta 中没有 text，BM25 不能用**

你原来 process_document 写的是：

```python
meta = {source, received_at, user_meta}
```

导致 BM25 拿不到 chunk 文本 → corpus 全是空 → 検索一直返回 0。

解决：在 Day 8 更新为：

```python
"text": chunk_texts[i]
```

---

## 🧱 4. **Hybrid Retriever KeyError: 'score'**

因为向量检索报错时，返回：

```json
{"error": "..."}
```

但 BM25 合并代码默认 hit["score"] 存在，所以报错。

解决：

```python
if "error" in hit: continue
```

---

## 🧱 5. **Milvus metric mismatch (expected=IP, actual=L2)**

Milvus 索引 metric 设置为：

```
metric_type = L2
```

你 `.env` 里 EMBEDDING_METRIC 设置为：

```
IP
```

导致：

```
RPC error: metric type not match
```

解决：

* 统一 metric：全部用 L2（dummy embedding是 normalized vector）

---

## 🧱 6. **/query 返回乱码或过长**

插入了太大文本，浏览器显示一整屏 JSON。

这是正常行为（我们还没做前端）。

---

# 🚀 **Day 8 最终效果（已验证成功）**

访问：

```
http://127.0.0.1:8000/query?q=test document&hybrid=true&vector_k=5&bm25_k=5
```

返回：

* vector 检索结果
* bm25 检索结果
* combined（初版融合）

**系统可运行，BM25 文本 corpus 正确工作，Hybrid query OK。**

---

# 📅 **Next：Day 9 计划（明天）**

* 实现 **RRF – Reciprocal Rank Fusion**（权重可调）
* 增加结果 explain（为什么这段匹配）
* 去重 + merge 分数（normalize）
* 增加 chunk-level debug 输出
* Hybrid retrieval 单元测试


