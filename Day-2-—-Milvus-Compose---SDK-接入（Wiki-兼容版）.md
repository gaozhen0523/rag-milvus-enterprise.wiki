<html>
<body>
<!--StartFragment--><h3>🎯 今日目标</h3>
<p>在本地成功启动 Milvus 向量数据库，并通过 Python SDK (<code>pymilvus</code>) 建立连接验证，为后续向量检索与嵌入入库打下基础。</p>
<hr>
<h3>🧱 主要内容</h3>

模块 | 内容
-- | --
环境配置 | 创建 .env.example、完善 requirements.txt、激活虚拟环境
Docker Compose | 启动 Milvus Standalone（包含 etcd + MinIO）
Python SDK 接入 | 使用 pymilvus 连接本地 Milvus 实例
验证脚本 | 新增 scripts/load_demo_corpus.py 验证连接状态
依赖管理 | 修复 marshmallow 兼容问题并冻结依赖版本


<!-- notionvc: 93741595-470d-4a02-b87e-3181ae6c41ca --><!--EndFragment-->
</body>
</html>
### ⚙️ 环境搭建流程

### 1. 启动 Milvus 服务

```bash
docker compose up -d

```

验证容器状态：

```bash
docker ps

```

输出应包含：

```
milvus-standalone   Up (healthy)
milvus-etcd         Up (healthy)
milvus-minio        Up (healthy)

```

可选验证：

```bash
curl http://localhost:9091/healthz
# {"status": "healthy"}

```

---

### 2. 安装依赖环境

```bash
source .venv/bin/activate
pip install -r requirements.txt

```

关键依赖：

```
pymilvus==2.4.4
marshmallow<4.0.0
python-dotenv==1.0.1
fastapi
uvicorn[standard]

```

验证版本：

```bash
pip show pymilvus marshmallow

```

输出应为：

```
pymilvus 2.4.4
marshmallow 3.26.1

```

---

### 3. 验证 Milvus SDK 连接

```bash
python -m scripts.load_demo_corpus

```

预期输出：

```
✅ Connected to Milvus at 127.0.0.1:19530
Server version: v2.4.0
Existing collections: []

```

---

### 🧩 新增文件结构

```
rag-milvus-enterprise/
  ├── .env.example
  ├── docker-compose.yml
  ├── requirements.txt
  ├── libs/
  │   └── db/
  │       ├── __init__.py
  │       └── milvus_client.py
  └── scripts/
      ├── __init__.py
      └── load_demo_corpus.py

```

---

### 🧠 技术要点与问题记录

- `pymilvus 2.4.4` 不再支持旧版 `get_connection()`，改用 `has_connection()`。
- `marshmallow 4.x` 与 `environs` 不兼容，需要锁定 `<4.0.0`。
- PyCharm 报红不影响运行（WSL 索引问题，可用 *Invalidate Caches* 修复）。
- 推荐运行方式：`python -m scripts.load_demo_corpus`（保证包路径正确）。

---

### 🔒 环境冻结

为保证环境可复现：

```bash
pip freeze > requirements.txt
git add requirements.txt
git commit -m "chore: freeze dependencies after Milvus setup"

```

<html>
<body>
<!--StartFragment--><h3>✅ 本日成果</h3>

项目 | 状态
-- | --
Docker Compose 启动 Milvus | ✅ 成功
Python SDK 接入验证 | ✅ 成功
.env 模板建立 | ✅ 完成
依赖锁定（requirements.txt） | ✅ 已冻结
Wiki 与 Commit 更新 | ✅ 已完成


<!-- notionvc: e8f31e47-673a-40bf-b461-085cd0d91ad1 --><!--EndFragment-->
</body>
</html>