

---

# **Day 13 — Batch Ingest & E2E Smoke Test**

## 🎯 今日目标

* `/ingest` 支持大文件分批入库（Batch Processing）
* 结构化批日志（batch index / latency）
* 完成 **Ingest → Embed → Milvus → Query** 的 E2E 冒烟测试脚本

---

## 🚀 1. Batch Ingest（大文件分批入库）

### ✨ 为什么要做分批？

之前的逻辑：

```text
chunk all → embed all → insert all
```

会在 10MB~100MB 文档中出现：

* Python 内存暴涨
* grpc 消息超过 4MB 限制
* Milvus WAL OOM / flush 阻塞

因此 Day 13 引入 **流式分批处理**：

```
for each batch:
    embed(batch)
    insert(batch)
    log(batch)
flush()
```

### ✨ 核心实现

修改 `services/embedding_worker/worker.py`：

* 新增 `INGEST_BATCH_SIZE`（默认 2000）
* 按批次切 chunks → batch_texts → embed_batch → batch_insert
* 记录结构化日志：

```
[INGEST] doc_id=... batch=1/3 batch_size=2000 embed_ms=18 insert_ms=75 cumulative_inserted=2000
```

* flush 一次写 WAL
* 返回总插入数量

### ✨ 效果

* 能稳定处理大文本（数万 chunks）
* Milvus 插入速度更平滑
* 内存平稳，不会 OOM

---

## 🚀 2. E2E 冒烟测试（scripts/e2e_test.py）

新增文件 `scripts/e2e_test.py`，作用：

1. POST `/ingest?dry_run=false` 写入测试文本（多句）
2. 等待 worker 插入
3. 调用 `/query?hybrid=true`
4. 检查是否能命中刚插入的文本内容
5. 输出 PASS / FAIL

### ✨ 主要验证项

* ingest → chunk → embed → Milvus insert 全链路
* Hybrid：vector + BM25 + RRF
* text 返回正确
* latency 合理（vector 10–20ms）

### ✨ 运行

```
python scripts/e2e_test.py
```

### ✨ 示例输出

```
[INGEST] total_chunks=5
[INGEST] batch_size=5 ...
[QUERY latency_ms total=16ms]
PASS: Query successfully hit inserted text
```

---

## 🚀 3. 今日产出（AI）

* `services/embedding_worker/worker.py`（Batch ingest v1）
* `scripts/e2e_test.py`
* 完整 E2E：Ingest → Query 验证通过
* 日志改进：结构化 batch 日志
* 支持大尺寸文档 ingestion

---


