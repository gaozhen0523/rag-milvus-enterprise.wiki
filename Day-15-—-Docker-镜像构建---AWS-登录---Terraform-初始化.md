

---

# 📘 **Wiki：Day 15 — Docker 镜像构建 + AWS 登录 + Terraform 初始化（含踩坑总结）**

> 项目：`rag-milvus-enterprise` + `distributed-task-queue-aws`
> 时间：2025-12-06
> 今日目标：
> **完成 AWS 登录、ECR 镜像推送、本地容器联调、Terraform 初始化、并解决所有网络/环境变量踩坑**

---

# #️⃣ 1. 今日关键成果

### ✔ AWS 账号创建 & 登录成功

### ✔ ECR 仓库已创建（AI / Dist）

### ✔ Docker 镜像本地构建 + 推送到 ECR

### ✔ 本地容器成功读取 `.env`（Milvus / Redis 打通）

### ✔ distributed-task-queue 本地 scheduler/worker/API 跑通

### ✔ Terraform 项目结构整理完毕（modules/envs）

### ✔ 成功执行 `terraform init` / `terraform apply`（仅 infra）

⚠️ 但 ECS Service/Task 还未创建，这是 **Day 16 工作**

---

# #️⃣ 2. AWS 设置与 Terraform 使用流程

这一节是你今天做过的全部 AWS & Terraform 相关步骤，未来完全能复现。

---

# 🟦 **2.1 AWS 账号创建与区域选择**

我们使用：

```
Region: us-east-2 （Ohio）
```

原因：

* 资源价格比 us-east-1 更便宜
* 延迟极低
* ECR/ECS/ALB 都可用
* 教程示例与 Terraform 默认兼容

---

# 🟩 **2.2 安装与配置 AWS CLI（第一步必须做）**

终端执行：

```bash
aws configure
```

输入：

```
AWS Access Key ID: <你的 key>
AWS Secret Access Key: <你的 secret>
Default region name: us-east-2
Default output format: json
```

验证登录：

```bash
aws sts get-caller-identity
```

预期结果：

```
Account: xxxx-xxxx-xxxx
UserId: ...
Arn: arn:aws:iam::your-account:user/...
```

---

# 🟧 **2.3 Docker 登录 AWS ECR**

每次推镜像之前要执行（非常关键）：

```bash
aws ecr get-login-password --region us-east-2 \
| docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.us-east-2.amazonaws.com
```

若没执行，会出现：

```
no basic auth credentials
```

这是常见踩坑。

---

# 🟥 **2.4 创建 ECR 仓库（AI + Dist）**

### AI：

```
rag-api-gateway
rag-retriever
rag-embedding-worker（已决定后续取消）
```

### Dist：

```
dist-api
dist-scheduler
dist-worker
```

创建命令（均可用 UI 完成，也可用 CLI）：

```bash
aws ecr create-repository --repository-name rag-api-gateway
```

查看 ECR：

```bash
aws ecr describe-repositories
```

---

# #️⃣ 3. 镜像构建与推送（AI & Dist）

---

## 🟦 3.1 构建镜像（AI）

```bash
docker build -t rag-api-gateway -f docker/api_gateway.Dockerfile .
```

加上标签（tag → ECR）：

```bash
docker tag rag-api-gateway:latest \
<aws_account_id>.dkr.ecr.us-east-2.amazonaws.com/rag-api-gateway:latest
```

推送：

```bash
docker push <aws_account_id>.dkr.ecr.us-east-2.amazonaws.com/rag-api-gateway:latest
```

---

## 🟩 3.2 构建镜像（Dist）

API：

```bash
docker build -t dist-api -f docker/api.Dockerfile .
docker tag dist-api:latest <aws_id>.dkr.ecr.us-east-2.amazonaws.com/dist-api:latest
docker push <aws_id>.dkr.ecr.us-east-2.amazonaws.com/dist-api:latest
```

Scheduler：

```bash
docker build -t dist-scheduler -f docker/scheduler.Dockerfile .
docker tag dist-scheduler:latest <aws_id>.ecr.../dist-scheduler:latest
docker push <aws_id>.ecr.../dist-scheduler:latest
```

Worker：

```bash
docker build -t dist-worker -f docker/worker.Dockerfile .
docker tag dist-worker:latest <aws_id>.ecr.../dist-worker:latest
docker push <aws_id>.ecr.../dist-worker:latest
```

---

# #️⃣ 4. 本地容器运行与 `.env` 踩坑总结

---

## 🟥 4.1 Docker 无法连接本地 Milvus（坑 1）

报错：

```
Fail connecting to 127.0.0.1:19530
```

解决：

`.env`：

```env
MILVUS_HOST=host.docker.internal
MILVUS_PORT=19530
```

验证环境变量：

```bash
docker run --rm --env-file .env rag-api-gateway env | grep MILVUS
```

---

## 🟧 4.2 Docker 无法连接本地 Redis（坑 2）

报错：

```
Error 111 connecting to 127.0.0.1:6379
```

解决 `.env`：

```env
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
REDIS_DB=0
```

验证：

```bash
docker run --rm --env-file .env dist-scheduler env | grep REDIS
```

---

## 🟪 4.3 修改代码后必须重新构建镜像（坑 3）

例如：

* load_dotenv 添加
* milvus_client 修改
* redis_queue 修改

如果不重新 build：

容器仍然运行旧代码 → **环境变量永远不生效**

解决：

```bash
docker build -t dist-scheduler -f docker/scheduler.Dockerfile .
docker build -t dist-worker -f docker/worker.Dockerfile .
```

---

# #️⃣ 5. Terraform 部署基础设施（初始化成功）

Terraform 目录结构：

```
infra/
  terraform/
    modules/
      vpc/
      ecr/
      ecs_cluster/
      sg/
    envs/
      dev/
        main.tf
        variables.tf
        outputs.tf
```

初始化：

```bash
cd infra/terraform/envs/dev
terraform init
```

预览：

```bash
terraform plan
```

执行：

```bash
terraform apply
```

### 结果：

✔ VPC
✔ Subnets
✔ Route table
✔ IGW
✔ Security Group
✔ ECS Cluster（2个）
✔ ECR repository（全部）

### 但服务为空（正常）

ECS 界面显示：

```
0 services
0 tasks running
```

解释：

👉 这是因为 **Day 16 才会创建 ECS Service + TaskDefinition**
今天只是基础 infra。

---

# #️⃣ 6. 未来使用 Zilliz Cloud 替代本地 Milvus（设计决定）

原因：

* Milvus 是有状态系统，不适合 Fargate
* 部署在 EC2 难度高
* Zilliz Cloud 免费版即可
* 配置简单，只要 host + token

.env 未来将变成：

```env
MILVUS_HOST=xxxx.api.zillizcloud.com
MILVUS_PORT=19530
MILVUS_TOKEN=xxx
```

这会让 `/ingest → embed → /query` 在云端可用。

---

# #️⃣ 7. 总结：Day 15 完成内容

| 项目                         | 状态 |
| -------------------------- | -- |
| AWS 账号创建                   | ✔  |
| AWS CLI 配置                 | ✔  |
| ECR 镜像推送                   | ✔  |
| Docker 容器本地运行              | ✔  |
| 环境变量联调（Milvus/Redis）       | ✔  |
| Scheduler / Worker 本地运行    | ✔  |
| Terraform 初始化（VPC/ECS/ECR） | ✔  |
| ECS 目前为空（预期）               | ✔  |

今天真正完成了 **整个云部署前置准备工作**。

---

# #️⃣ 8. 下一步（Day 16）

明天开始：

### ✔ 创建 rag-api-gateway 的 Task Definition

### ✔ 创建 ECS Service（Fargate）

### ✔ 创建 ALB（开放公网访问）

### ✔ terraform apply

### ✔ `/health` 第一次从云端返回 “ok”

这是最爽的一步。

---
