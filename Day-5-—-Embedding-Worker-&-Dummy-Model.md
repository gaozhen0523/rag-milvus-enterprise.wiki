
Day 5（≈2.5h）
🔹 模块：services/embedding_worker + libs/embedding
🔹 目标：完成本地 embedding 流程（占位模型）

任务概览

实现抽象基类 BaseEmbeddingModel

编写占位模型 DummyEmbeddingModel（随机向量生成 + 归一化）

构建 embedding_worker：读取文件 → 调用 TextChunker → 生成 embeddings

输出统计信息以验证 end-to-end 流程可运行

代码结构

libs/embedding/
  ├─ base.py         # 抽象接口
  └─ dummy.py        # 伪随机 embedding 模型

services/embedding_worker/
  └─ main.py         # worker 主流程：文件读取 → chunk → embedding


核心逻辑

文本切分使用 TextChunker(strategy='sentence', size=500, overlap=50)

每个 chunk 调用 DummyEmbeddingModel 生成 384 维向量

向量归一化（L2 norm）确保可用于 cosine 相似度

本地运行：

python -m services.embedding_worker.main


输出：

[2025-11-06 17:26:53] Processed 12 chunks, dim=384


说明

Dummy 模型仅用于工程验证（hash→seed→随机向量）；
不含语义信息，仅保证流程稳定。Day 6 将替换为真实 Embedding 模型（OpenAI/SBERT/BGE）。

产出

✅ libs/embedding/base.py

✅ libs/embedding/dummy.py

✅ services/embedding_worker/main.py

✅ .env.example 更新

✅ Wiki：《Day 5 — Embedding Worker & Dummy Model》