📘 Day 6 — Ingest Pipeline（chunk → embed → Milvus insert）

日期：2025-11-xx
项目：rag-milvus-enterprise
目标：把 Day 1~5 的基础能力全部串成真正可用的 RAG Ingest 流水线

✅ 概述（Overview）

Day 6 是 AI 项目中真正“动起来”的一天。
我们打通了完整的 RAG Ingest Pipeline：

POST /ingest?dry_run=false
    → chunk 文本
    → 生成 embedding（Dummy embedding，可换 OpenAI）
    → 写入 Milvus
    → 返回实际插入数量


最终实现效果：

✅ 支持 text / file_url 两种输入
✅ 支持 sentence/char chunking
✅ 支持大型文档（验证过 2000+ chunks）
✅ 支持 metadata 写入
✅ 端到端真实写入 Milvus
✅ Milvus num_entities 增长一致
✅ 完整日志记录（trace-friendly）

✅ 架构流程（Day 6）
flowchart TD

A[/POST /ingest/] --> B{dry_run?}

B -- yes --> B1[chunk → preview_count]
B1 --> R

B -- no --> C[text OR file_url]

C --> D[chunk]
D --> E[DummyEmbeddingModel<br>generate embeddings]
E --> F[MilvusClientFactory<br>insert vectors]
F --> R[return inserted_count]

✅ 核心代码落点（Changes）
✅ 新增：services/embedding_worker/worker.py

提供 process_document(...)

输入：doc_id / text / chunk_params / metadata

输出：插入的向量数量

负责：

Chunking

Dummy Embedding

Milvus Insert

✅ 更新：services/api_gateway/main.py

/ingest 新增 dry_run=false 实际 ingest 模式

file_url 下载逻辑

实际调用 process_document

✅ 更新：libs/embedding/dummy.py

dim 改为 768（与 Milvus schema 一致）

deterministic + normalized

✅ 更新：requirements.txt

新增：requests

✅ 运行与测试（Results）
✅ 1. Health Check
GET /health
{
  "status": "ok",
  "version": "v2.4.0",
  "rag_collection": true
}

✅ 2. Text ingest（dry_run=false）
Inserted 1 chunks → num_entities: 6

✅ 3. File URL ingest（large document）
"Inserted 2333 chunks into Milvus."


Milvus 计数：

>>> coll.num_entities
2339


验证了系统可以稳定处理大规模文本。

✅ 验收清单（Acceptance Checklist ✅）

你要求写到 wiki，这里是完整版本：

✅ Ingest API

 支持 dry_run=true（预览 chunk 数）

 支持 dry_run=false（真实入库）

 支持 text 输入

 支持 file_url 下载 & 错误处理

✅ Chunking

 句子模式

 重叠机制（overlap < size）

 支持大型文本（>2000 chunks）

✅ Embedding

 Dummy embedding（dim=768）

 deterministic（同文本 → 同 embedding）

 float32 / normalized

 batch embedding

✅ Milvus

 collection 存在（rag_collection）

 IVF_FLAT index loaded

 insert 成功（row count 增长）

 metadata 写入成功

 支持大批量 insert（2000+ rows）

✅ 日志与错误处理

 file_url 下载失败返回 502

 插入失败返回 500

 API 端可观察、可追踪

✅ 全部通过。

✅ Day 6 Summary

Day 6 完成了整个 RAG 系统的关键基建：

“把文档塞进向量库”能力首次完整打通

包含所有实际企业级系统的核心能力。

系统现在可以稳定 ingest：

大文本

多段内容

结构化 metadata

API → Worker → Milvus 全链路

下一步（Day 7）：
我们开始构建 /query → top-k → retrieval → latency benchmark。