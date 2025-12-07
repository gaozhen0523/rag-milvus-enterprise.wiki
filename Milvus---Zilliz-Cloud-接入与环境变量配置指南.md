

---

# 📘 **Wiki：Milvus / Zilliz Cloud 接入与环境变量配置指南**

## 🧩 **1. 背景与目标**

为了让我们的 RAG 系统（ingest → embedding → vector search）在本地与云端都能一致运行，我们实现了：

* 本地 Milvus（开发模式）
* Zilliz Cloud（托管生产模式）
* 自动切换机制（通过环境变量）
* Terraform 注入 ECS Task Environment
* Zilliz API Key 的安全存储（SSM Parameter Store）

该文档介绍整个流程与配置方法。

---

# 🟦 **2. Milvus 双模式设计**

系统支持两种运行模式：

| 模式                          | 用途        | 配置                       |
| --------------------------- | --------- | ------------------------ |
| **本地 Milvus**               | 本地开发 / 调试 | `MILVUS_IS_ZILLIZ=False` |
| **Zilliz Cloud（托管 Milvus）** | 云端部署 / 生产 | `MILVUS_IS_ZILLIZ=True`  |

通过一个环境变量即可切换：

```
MILVUS_IS_ZILLIZ=True / False
```

Python 端根据此值自动选择连接逻辑。

---

# 🟦 **3. Zilliz Cloud 集群配置流程**

## **3.1 创建 Zilliz Cloud Cluster**

1. 登录 [https://cloud.zilliz.com](https://cloud.zilliz.com)
2. 选择 **Create Cluster → Free Tier**（永久免费）
3. 等待 1~2 分钟完成部署

## **3.2 获取连接信息**

从「Connection Info」页面复制：

* **Public Endpoint**
* **API Key**

示例：

```
MILVUS_ZILLIZ_HOST=https://xxxx-xxxx.api.zillizcloud.com
MILVUS_ZILLIZ_API_KEY=ZCxxxxxxxxxxxxxxxx
```

这两项将在本地与 ECS 环境中使用。

---

# 🟦 **4. Python 端 Milvus/Zilliz 自动连接逻辑**

我们实现了一个自动切换机制：

```python
IS_ZILLIZ = os.getenv("MILVUS_IS_ZILLIZ", "False").lower() == "true"

if IS_ZILLIZ:
    connections.connect(
        alias="default",
        uri=os.getenv("MILVUS_ZILLIZ_HOST"),
        token=os.getenv("MILVUS_ZILLIZ_API_KEY"),
    )
else:
    connections.connect(
        alias="default",
        host=os.getenv("MILVUS_HOST"),
        port=os.getenv("MILVUS_PORT"),
    )
```

优点：

* 本地与 ECS 统一代码逻辑
* 环境变量可随时切换模式
* 开发 / 测试 / 生产自由切换

---

# 🟦 **5. 本地 `.env` 配置**

示例：

```
# Milvus Local
MILVUS_IS_ZILLIZ=False
MILVUS_HOST=localhost
MILVUS_PORT=19530

# Zilliz Cloud
MILVUS_ZILLIZ_HOST=https://xxx.api.zillizcloud.com
MILVUS_ZILLIZ_API_KEY=ZCxxxxxx

# Embedding settings
EMBEDDING_MODEL=dummy
EMBEDDING_DIM=768
EMBEDDING_METRIC=IP
TEST_DOC=sample.txt

# Redis (local)
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
REDIS_DB=0
```

---

# 🟦 **6. Terraform 环境变量注入（ECS）**

在 `envs/dev/ecs.tf` 中配置：

```hcl
environment_variables = {
  MILVUS_IS_ZILLIZ       = "True"
  MILVUS_ZILLIZ_HOST     = "https://xxx.api.zillizcloud.com"
  MILVUS_ZILLIZ_API_KEY  = data.aws_ssm_parameter.milvus_api_key.value

  MILVUS_HOST            = "host.docker.internal"
  MILVUS_PORT            = "19530"

  EMBEDDING_MODEL        = "dummy"
  EMBEDDING_DIM          = "768"
  EMBEDDING_METRIC       = "IP"
  TEST_DOC               = "sample.txt"

  REDIS_HOST             = "host.docker.internal"
  REDIS_PORT             = "6379"
  REDIS_DB               = "0"

  ENVIRONMENT            = var.environment
}
```

---

# 🟦 **7. Zilliz API Key 安全存储（SSM Parameter Store）**

我们不把密钥写到 Terraform 里，而是放到 AWS SSM SecureString 中。

## **7.1 创建参数**

```
aws ssm put-parameter \
  --name "/dev/milvus/api_key" \
  --value "ZCxxxxxxxxxxxx" \
  --type SecureString
```

## **7.2 Terraform 读取参数**

```hcl
data "aws_ssm_parameter" "milvus_api_key" {
  name            = "/dev/milvus/api_key"
  with_decryption = true
}
```

## **7.3 通过 environment_variables 注入 ECS**

```hcl
MILVUS_ZILLIZ_API_KEY = data.aws_ssm_parameter.milvus_api_key.value
```

优势：

* 不进入 Terraform state
* 不进入 GitHub
* 由 KMS 加密
* ECS 自动注入明文给容器
* 最标准的企业级密钥管理方式

---

# 🟦 **8. 验证 Zilliz Cloud 连接成功**

本地测试：

```
python test_milvus_connect.py
```

输出示例：

```
Connected to Milvus at https://xxx.api.zillizcloud.com
Collections: []
```

说明 Zilliz 连接成功。

---

# 🟦 **9. 当前成果**

通过上述流程，我们已经实现：

✔ 本地与云端统一 Milvus 客户端逻辑
✔ 自动切换 Milvus / Zilliz 模式
✔ Terraform → ECS 自动环境变量注入
✔ API Key 通过 SSM 管理（安全合规）
✔ 可以本地跑 ingest/query，并将数据写入 Zilliz Cloud
✔ ECS 上也能无缝连接 Zilliz（无需 host/port）

整个链路已经是“企业级工程体系”。

---

