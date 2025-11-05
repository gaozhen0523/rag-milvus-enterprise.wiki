Day 3 — Milvus Collection + Index Initialization

目标

设计 Milvus 向量集合 Schema

创建 IVF_FLAT 索引

插入 demo 数据验证通信

建立 /health 探针返回连接状态与版本信息

产出文件

libs/db/milvus_client.py

scripts/init_collection.py

services/api_gateway/main.py

验证步骤

python -m scripts.init_collection
uvicorn services.api_gateway.main:app --reload
curl http://127.0.0.1:8000/health


输出示例

{"status":"ok","version":"v2.4.0","rag_collection":true}