### Day 16 — rag-api-gateway 上 ECS + ALB（含 Zilliz Cloud 接入踩坑记录）

---

## 1️⃣ 今日目标

* 基于 **Day15** 已有的 `VPC / Subnets / SG / ECR / ECS Cluster` 模块：

  * 新增 `ecs_service` 模块，为 **rag-api-gateway** 创建：

    * Fargate **Task Definition + Service**
    * 绑定 **ALB + Target Group + Listener**
  * 完成从 **ECR 镜像 → ECS Service → ALB DNS → /health** 的闭环
* 把 Milvus 改成 **Zilliz Cloud 模式**，并把敏感 key 放到 **SSM Parameter** 中，再注入 ECS 环境变量。

---

## 2️⃣ 主要代码 / 结构改动

### 2.1 Terraform 目录结构（AI 项目）

`rag-milvus-enterprise/infra/terraform/`：

```text
envs/
  dev/
    main.tf
    variables.tf
    outputs.tf
modules/
  vpc/
  ecs_cluster/
  ecr/
  ecs_service/          # 今日新增/完善
  sg/                   # Security group 模块
```

### 2.2 `envs/dev/main.tf` 关键点

* 复用已有模块：

```hcl
module "vpc" { ... }
module "ecs_cluster" { ... }
module "ecr" { ... }
module "sg" { ... }   # 提供 alb_sg_id, ecs_service_sg_id
```

* 新增 **rag-api-gateway** 服务：

```hcl
module "rag_api_gateway_service" {
  source = "../../modules/ecs_service"

  name_prefix       = "rag-api-gateway"
  cluster_arn       = module.ecs_cluster.cluster_arn
  vpc_id            = module.vpc.vpc_id
  private_subnet_ids = module.vpc.private_subnet_ids
  public_subnet_ids  = module.vpc.public_subnet_ids

  security_group_id = module.sg.ecs_service_sg_id
  alb_security_group_id = module.sg.alb_sg_id

  container_image = "${module.ecr.repository_urls["rag-api-gateway"]}:latest"
  container_port  = 8000
  health_check_path = "/health"

  environment_variables = {
    ENVIRONMENT      = var.environment

    # 本地 Milvus 保留（占位）
    MILVUS_HOST      = "host.docker.internal"
    MILVUS_PORT      = "19530"

    # 启用 Zilliz Cloud
    MILVUS_IS_ZILLIZ = "True"
    MILVUS_ZILLIZ_HOST    = "https://<zilliz-endpoint>"
    MILVUS_ZILLIZ_API_KEY = data.aws_ssm_parameter.milvus_api_key.value  # → 后面修坑

    # Embedding/Redis 占位
    EMBEDDING_MODEL  = "dummy"
    EMBEDDING_DIM    = "768"
    EMBEDDING_METRIC = "IP"
    TEST_DOC         = "sample.txt"
    REDIS_HOST       = "host.docker.internal"
    REDIS_PORT       = "6379"
    REDIS_DB         = "0"
  }
}
```

* 使用 `data "aws_ssm_parameter"` 读取 Zilliz API key：

```hcl
data "aws_ssm_parameter" "milvus_api_key" {
  name            = "/dev/milvus/api_key"
  with_decryption = true
}
```

* `outputs.tf` 输出：

```hcl
output "alb_dns_name" {
  value = module.rag_api_gateway_service.alb_dns_name
}
```

### 2.3 `modules/vpc`：补充 AZ 信息（修复 ALB Subnet 错误）

`main.tf` 对 `aws_subnet.public` / `aws_subnet.private`：

* 从仅有 CIDR → 加上 **Availability Zone**，避免两个 Subnet 在同一个 AZ：

```hcl
data "aws_availability_zones" "available" {}

resource "aws_subnet" "public" {
  for_each = {
    for idx, cidr in var.public_subnet_cidrs :
    idx => {
      cidr = cidr
      az   = data.aws_availability_zones.available.names[idx]
    }
  }

  vpc_id                  = aws_vpc.this.id
  cidr_block              = each.value.cidr
  availability_zone       = each.value.az
  map_public_ip_on_launch = true
  ...
}

resource "aws_subnet" "private" {
  for_each = {
    for idx, cidr in var.private_subnet_cidrs :
    idx => {
      cidr = cidr
      az   = data.aws_availability_zones.available.names[idx]
    }
  }

  vpc_id            = aws_vpc.this.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
  ...
}
```

> 这样保证 public/private 子网在 **不同的 AZ**，满足 ALB 要求。

### 2.4 `modules/ecs_service`：ALB + ECS Service

* 创建 ALB：

```hcl
resource "aws_lb" "this" {
  name               = "${local.name_prefix}-alb"
  load_balancer_type = "application"
  internal           = false

  security_groups = [var.alb_security_group_id]
  subnets         = var.public_subnet_ids
}
```

* Target Group + Listener：

```hcl
resource "aws_lb_target_group" "this" {
  name        = "${local.name_prefix}-tg"
  port        = var.container_port
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = var.vpc_id

  health_check {
    path                = var.health_check_path
    matcher             = "200"
    healthy_threshold   = 2
    unhealthy_threshold = 2
    interval            = 30
    timeout             = 5
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this.arn
  }
}
```

* ECS Task Definition + Service：

```hcl
resource "aws_ecs_task_definition" "this" {
  family                   = local.name_prefix
  cpu                      = var.task_cpu
  memory                   = var.task_memory
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  execution_role_arn       = var.execution_role_arn
  task_role_arn            = var.task_role_arn

  container_definitions = jsonencode([
    {
      name      = local.name_prefix
      image     = var.container_image
      essential = true
      portMappings = [{
        containerPort = var.container_port
        hostPort      = var.container_port
        protocol      = "tcp"
      }]
      environment = [
        for k, v in var.environment_variables : {
          name  = k
          value = v
        }
      ]
      logConfiguration = { ... }
    }
  ])
}

resource "aws_ecs_service" "this" {
  name            = local.name_prefix
  cluster         = var.cluster_arn
  launch_type     = "FARGATE"
  desired_count   = var.desired_count
  task_definition = aws_ecs_task_definition.this.arn

  network_configuration {
    subnets         = var.private_subnet_ids
    security_groups = [var.security_group_id]
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.this.arn
    container_name   = local.name_prefix
    container_port   = var.container_port
  }
}
```

---

## 3️⃣ 部署步骤 & 验证命令

### 3.1 本地 build + push 镜像

> 注意 `.dockerignore` 里忽略 `.env`、`.env.example`，防止敏感信息打进镜像。

```bash
# 在项目根目录
docker build -f docker/api_gateway.Dockerfile . \
  --no-cache \
  -t rag-api-gateway:latest

docker tag rag-api-gateway:latest \
  356129343552.dkr.ecr.us-east-1.amazonaws.com/rag-api-gateway:latest

docker push 356129343552.dkr.ecr.us-east-1.amazonaws.com/rag-api-gateway:latest
```

### 3.2 Terraform 部署

```bash
cd infra/terraform/envs/dev

terraform init
terraform apply -auto-approve
```

> 注意：在项目根目录运行 `terraform apply` 会报
> `Error: No configuration files` —— 必须在 `envs/dev` 目录下。

### 3.3 查看输出 & 访问 ALB

```bash
terraform output
# 获取：
# alb_dns_name = "rag-api-gateway-alb-xxxx.us-east-1.elb.amazonaws.com"
```

浏览器访问：

* `http://<alb_dns_name>/health`
  （第一次会 503，要等 ECS 任务成功 & health check 过）

---

## 4️⃣ 今日踩坑记录（重点）

### 4.1 ALB：A load balancer cannot be attached to multiple subnets in the same Availability Zone

**现象：**

* `terraform apply` 报错：

  > A load balancer cannot be attached to multiple subnets in the same Availability Zone

* 用 CLI 查询：

  ```bash
  aws ec2 describe-subnets --subnet-ids subnet-xxx subnet-yyy \
    --query "Subnets[*].{ID:SubnetId,AZ:AvailabilityZone}" --output table
  ```

  发现两个 public subnet 都是 `us-east-1c`。

**原因：**

* `vpc` 模块里只根据 CIDR 创建 subnet，没有指定 `availability_zone`，两个 subnet 默认到同一区域。

**解决：**

* 增加 `data "aws_availability_zones"`，并在 `aws_subnet` 里显式指定 `availability_zone`，按 index 轮询。

---

### 4.2 把 ECR URL 当成 HTTP 访问

**错误操作：**

* 把 ECR 镜像地址当成 API endpoint 打开：

  `https://3561....dkr.ecr.us-east-1.amazonaws.com/rag-api-gateway/health`

* 浏览器弹出 Basic Auth 登录框。

**原因：**

* ECR 是镜像仓库，不是 HTTP 服务；正确的入口是 ALB 的 DNS。

**纠正：**

* 使用 `terraform output alb_dns_name` 拿到 ALB 域名，并访问：

  `http://rag-api-gateway-alb-xxxx.us-east-1.elb.amazonaws.com/health`

---

### 4.3 ECS Task 一直 `EssentialContainerExited`，ALB 返回 503

**日志：**

* 容器日志中出现：

  ```text
  pymilvus.exceptions.MilvusException: Fail connecting to server on host.docker.internal:19530
  Failed to init Redis for QueryCache, Name or service not known
  ```

**分析：**

* 说明容器里仍然在连 `host.docker.internal`（本地 Docker 场景），而不是 Zilliz Cloud。
* 即使 ECS 控制台里的环境变量已经更新为 Zilliz host，但代码读取到的值还是本地的。

**根因：**

* 镜像里被打进了 `.env`，应用在启动时从 `.env` 里读到了旧配置，**覆盖了 ECS 的环境变量**。
* 一开始 `.dockerignore` 里没有忽略 `.env`，并且 `.env` 就在 build context 里。

**修复：**

1. 在根目录创建 `.dockerignore`，加入：

   ```text
   venv/
   __pycache__/
   *.pyc
   *.db
   logs/
   infra/
   .git/
   .gitignore
   .env
   .env.example
   ```

2. 重新 build **并禁用 cache**：

   ```bash
   docker build -f docker/api_gateway.Dockerfile . \
     --no-cache \
     -t rag-api-gateway:latest
   ```

3. 重新 tag + push + `terraform apply` / Force new deployment。

之后容器日志里的 Milvus/Redis 连接报错消失，改为 Zilliz Cloud 的错误（下面一个坑）。

---

### 4.4 Zilliz Cloud：Invalid token – API Key 被当成字符串字面量

**现象：**

* 容器日志：

  ```text
  status = StatusCode.UNAUTHENTICATED
  details = "Invalid token: Your token is not valid."
  ```

* 本地用同一个 API key 可以连接成功。

**原因排查：**

1. 检查 ECS 控制台 Environment variables：

   * `MILVUS_ZILLIZ_API_KEY` 的值显示为：
     `data.aws_ssm_parameter.milvus_api_key.value`（之前）
2. 说明 Terraform 没有把 SSM 参数展开，而是把整段写成了字符串。

**错误写法：**

```hcl
MILVUS_ZILLIZ_API_KEY = "data.aws_ssm_parameter.milvus_api_key.value"
```

**正确写法：**

```hcl
MILVUS_ZILLIZ_API_KEY = data.aws_ssm_parameter.milvus_api_key.value
```

> Terraform 中，引用表达式不能加引号，加了就变成字面量字符串。

**修复步骤：**

* 修改 `envs/dev/main.tf`，去掉引号。
* `terraform apply -auto-approve`
* ECS Console → Service → Force new deployment，确认新 Task 的 env 中 `MILVUS_ZILLIZ_API_KEY` 已变成真正的 token（长串随机字符）。

---

### 4.5 Terraform apply：No configuration files

**情况：**

* 在项目根目录直接跑：

  ```bash
  terraform apply -auto-approve
  ```

* 报错：

  > Error: No configuration files

**原因：**

* Terraform 要求当前目录存在 `.tf` 文件，项目根目录没有，实际文件在 `infra/terraform/envs/dev`。

**解决：**

* 每次先 `cd infra/terraform/envs/dev` 再 `terraform apply`。

---

### 4.6 ECS Task Definition revision 号疑惑（为什么一直是 2 → 后来变 3）

* Revision 由 AWS 管理，从 1 开始，每次 **Task Definition 内容有变** 才 +1。
* 仅仅重新 push 同一个 `:latest` 镜像不会改变 revision。
* 当修改了 env（比如修 API key）、或者重新生成 Task Definition 后，revision 才从 `2` → `3`。

> 后来看到 `rag-api-gateway:3`，说明这次 env 修复已生效。

---

## 5️⃣ 今日成果小结

* ✅ 基于现有 `VPC / ECS Cluster / ECR / SG` 模块，完成了 **ecs_service 模块**：

  * 创建 **ALB + Target Group + Listener**
  * 创建 **Fargate Task Definition + Service**
  * 正确挂载到 **private subnets + ecs_sg**，并由 ALB 在 public subnets 前置。
* ✅ 修复 VPC 子网 AZ 冲突，ALB 创建成功。
* ✅ Docker 镜像 build 流程整理，`.dockerignore` 忽略 `.env`，避免本地配置污染线上。
* ✅ 成功将 Milvus 切换为 **Zilliz Cloud** 模式：

  * Host / API Key 通过 Terraform + SSM Parameter 注入 ECS 环境变量。
  * 解决 API key 被当成字符串的问题。
* ✅ 现在访问 `http://<ALB_DNS>/health` 能由 ECS 正常返回（容器不再立即退出）。

---

