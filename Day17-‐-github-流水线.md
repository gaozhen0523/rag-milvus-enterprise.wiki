
---

## 1. Day17 目标 & 最终结构

**目标：**

* 用 **GitHub Actions + Terraform** 自动完成：

  * 构建 `rag-api-gateway` 镜像
  * 推到 ECR
  * 注册新的 ECS Task Definition
  * 更新 ECS Service 做滚动发布
* 同时保证：

  * GitHub 权限最小化（只管部署，不建基础设施）
  * Infra（VPC/ECS/ALB/SG）继续由本地 `dev` 层 Terraform 管

**最终目录结构：**

```bash
infra/
  terraform/
    envs/
      dev/                 # 本地跑：VPC/ECS/ECR/ALB/SG/SSM/GitHub Role 全部基础设施
        main.tf
        ecs.tf
        outputs.tf
        github-oidc.tf
    app/
      rag-api-gateway/     # GitHub Actions 跑：只管 Task Definition + 读 remote_state
        main.tf
        variables.tf
.github/
  workflows/
    deploy-rag-api-gateway.yml   # Day17 CI/CD 流水线
```

---

## 2. dev 层（envs/dev）：基础设施 & remote state

### 2.1 S3 + DynamoDB remote backend

`envs/dev/main.tf` 顶部：

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "rag-milvus-tfstate"
    key            = "envs/dev/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "rag-milvus-tfstate-lock"
    encrypt        = true
  }
}
```

DynamoDB 表通过命令创建（只需一次）：

```bash
aws dynamodb create-table \
  --table-name rag-milvus-tfstate-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

> 作用：dev 层 state 存 S3，锁在 DynamoDB；后面 app 层通过 `terraform_remote_state` 读取这些输出。

---

### 2.2 ECS Service 模块：含 Task、ALB、IAM、日志

`modules/ecs_service/main.tf` 里负责：

* CloudWatch LogGroup：`/ecs/rag-api-gateway`
* IAM Task Execution Role：`rag-api-gateway-execution-role`
* IAM Task Role：`rag-api-gateway-task-role`
* ECS Task Definition：family=`rag-api-gateway`
* ALB + Target Group + Listener
* ECS Service（Fargate，挂 private subnet，挂 ALB）

关键：**环境变量在模块里就已经配置好了**，通过 `var.environment_variables` 注入。

---

### 2.3 dev 层 rag-api-gateway service 调用

`envs/dev/ecs.tf`：

```hcl
module "rag_api_gateway_service" {
  source = "../../modules/ecs_service"

  service_name = "rag-api-gateway"

  cluster_arn = module.ecs_cluster.cluster_arn
  vpc_id      = module.vpc.vpc_id

  private_subnet_ids = module.vpc.private_subnet_ids
  public_subnet_ids  = module.vpc.public_subnet_ids

  security_group_ids    = [module.sg.ecs_service_sg_id]
  alb_security_group_id = module.sg.alb_sg_id

  container_image = "${module.ecr.repository_urls["rag-api-gateway"]}:latest"
  container_port  = 8000

  task_cpu    = 512
  task_memory = 1024

  desired_count     = 1
  health_check_path = "/health"

  environment_variables = {
    # Milvus / Zilliz / Redis / ENVIRONMENT 全部在这里配置
    ...
  }

  tags = local.tags
}
```

---

### 2.4 dev 层输出：给 app 层 / GitHub 用

`modules/ecs_service/outputs.tf` 新增：

```hcl
output "task_role_arn" {
  value = aws_iam_role.task.arn
}

output "task_execution_role_arn" {
  value = aws_iam_role.execution.arn
}

output "environment_variables" {
  value = var.environment_variables   # map(string)
}
```

`envs/dev/outputs.tf` 新增：

```hcl
output "ecr_repository_urls" {
  value = module.ecr.repository_urls
}

output "ecs_cluster_name" {
  value = module.ecs_cluster.cluster_name
}

output "rag_api_gateway_service_name" {
  value = module.rag_api_gateway_service.service_name
}

output "rag_api_gateway_task_role_arn" {
  value = module.rag_api_gateway_service.task_role_arn
}

output "rag_api_gateway_task_execution_role_arn" {
  value = module.rag_api_gateway_service.task_execution_role_arn
}

output "rag_api_gateway_environment_variables" {
  value = module.rag_api_gateway_service.environment_variables
}

output "github_actions_role_arn" {
  value = aws_iam_role.github_actions.arn
}
```

> **坑 1：一开始没输出 env / role ARN，导致 app 层/Actions 拿不到信息。
> 解决：统一在 dev 输出所有“别人要用”的东西。**

---

## 3. GitHub OIDC + IAM Role（github-oidc.tf）

### 3.1 OIDC Provider

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}
```

### 3.2 AssumeRole Policy（只允许当前仓库）

```hcl
data "aws_iam_policy_document" "github_actions_assume_role" {
  statement {
    effect = "Allow"

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    actions = ["sts:AssumeRoleWithWebIdentity"]

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:gaozhen0523/rag-milvus-enterprise:*"
      ]
    }
  }
}
```

> **安全讨论点：**
>
> * ARN 本身不是密钥，公开也没关系；
> * 真正的安全来自 `sub` 条件，只允许当前仓库的 Runner Assume 这个 role；
> * 别人拿到这个 ARN 也没法从自己的仓库 Assume。

### 3.3 GitHub Actions Role + 最小权限

```hcl
resource "aws_iam_role" "github_actions" {
  name               = "rag-milvus-github-actions"
  assume_role_policy = data.aws_iam_policy_document.github_actions_assume_role.json
}

data "aws_iam_policy_document" "github_actions_policy" {
  # ECR push/pull
  statement {
    actions = [
      "ecr:GetAuthorizationToken",
      "ecr:BatchCheckLayerAvailability",
      "ecr:CompleteLayerUpload",
      "ecr:GetDownloadUrlForLayer",
      "ecr:BatchGetImage",
      "ecr:InitiateLayerUpload",
      "ecr:UploadLayerPart",
      "ecr:PutImage"
    ]
    effect    = "Allow"
    resources = ["*"]
  }

  # ECS TaskDefinition + Service 更新
  statement {
    actions = [
      "ecs:RegisterTaskDefinition",
      "ecs:DeregisterTaskDefinition",  # ✅ 后面补上的
      "ecs:DescribeTaskDefinition",
      "ecs:DescribeServices",
      "ecs:UpdateService"
    ]
    effect    = "Allow"
    resources = ["*"]
  }

  # 允许传递 dev 里创建的 task roles
  statement {
    actions   = ["iam:PassRole"]
    effect    = "Allow"
    resources = [
      "arn:aws:iam::*:role/rag-api-gateway-task-role",
      "arn:aws:iam::*:role/rag-api-gateway-execution-role"
    ]
  }

  # 日志（Terraform 本身）
  statement {
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:DescribeLogGroups",
      "logs:PutLogEvents"
    ]
    effect    = "Allow"
    resources = ["*"]
  }

  # S3 tfstate
  statement {
    actions = [
      "s3:GetObject",
      "s3:PutObject",
      "s3:DeleteObject",
      "s3:ListBucket"
    ]
    effect    = "Allow"
    resources = [
      "arn:aws:s3:::rag-milvus-tfstate",
      "arn:aws:s3:::rag-milvus-tfstate/*"
    ]
  }

  # DynamoDB lock table
  statement {
    actions = [
      "dynamodb:DescribeTable",
      "dynamodb:GetItem",
      "dynamodb:PutItem",
      "dynamodb:DeleteItem"
    ]
    effect    = "Allow"
    resources = [
      "arn:aws:dynamodb:us-east-1:*:table/rag-milvus-tfstate-lock"
    ]
  }
}

resource "aws_iam_role_policy" "github_actions_inline" {
  role   = aws_iam_role.github_actions.id
  policy = data.aws_iam_policy_document.github_actions_policy.json
}
```

> **坑 2：一开始没给 `ecs:DeregisterTaskDefinition`**
>
> * 结果 Terraform 在替换 TaskDefinition 时，删除旧 revision 失败 → `AccessDeniedException`。
> * 补上这个 action 后，流水线才完全跑通。

---

## 4. app 层（infra/terraform/app/rag-api-gateway）：只管 Task Definition

### 4.1 backend + remote_state

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "rag-milvus-tfstate"
    key            = "app/rag-api-gateway.tfstate"
    region         = "us-east-1"
    dynamodb_table = "rag-milvus-tfstate-lock"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}

data "terraform_remote_state" "dev" {
  backend = "s3"
  config = {
    bucket = "rag-milvus-tfstate"
    key    = "envs/dev/terraform.tfstate"
    region = "us-east-1"
  }
}

locals {
  dev_outputs = data.terraform_remote_state.dev.outputs

  environment = [
    for k, v in local.dev_outputs.rag_api_gateway_environment_variables : {
      name  = k
      value = v
    }
  ]
}
```

### 4.2 Task Definition（复用 dev 的 env / role / ECR）

```hcl
resource "aws_ecs_task_definition" "rag_api_gateway" {
  family                   = "rag-api-gateway"
  cpu                      = var.task_cpu
  memory                   = var.task_memory
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]

  execution_role_arn = local.dev_outputs.rag_api_gateway_task_execution_role_arn
  task_role_arn      = local.dev_outputs.rag_api_gateway_task_role_arn

  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "X86_64"
  }

  container_definitions = jsonencode([
    {
      name      = "rag-api-gateway"
      image     = "${local.dev_outputs.ecr_repository_urls["rag-api-gateway"]}:${var.image_tag}"
      essential = true

      portMappings = [
        {
          containerPort = var.container_port
          protocol      = "tcp"
        }
      ]

      environment = local.environment   # ✅ 从 dev 读到的 env 全量带入

      logConfiguration = {
        logDriver = "awslogs"
        options = {
          awslogs-group         = "/ecs/rag-api-gateway"
          awslogs-region        = var.aws_region
          awslogs-stream-prefix = "ecs"
        }
      }
    }
  ])
}

output "task_definition_arn" {
  value = aws_ecs_task_definition.rag_api_gateway.arn
}

output "ecs_cluster_name" {
  value = local.dev_outputs.ecs_cluster_name
}

output "rag_api_gateway_service_name" {
  value = local.dev_outputs.rag_api_gateway_service_name
}
```

`variables.tf` 里定义：

```hcl
variable "aws_region" { default = "us-east-1" }
variable "image_tag"  { type = string }

variable "task_cpu"    { default = 512 }
variable "task_memory" { default = 1024 }
variable "container_port" { default = 8000 }
```

> **坑 3：一开始 app 层没带 environment，结果新 TaskDefinition（v6）完全没有 env**
>
> * ECS Service 里老的 task 还在跑 v4，所以你本地访问一度“感觉是好的”；
> * 真正新创建的 v6 容器 env 是空的。
> * 最终方案：**env 永远由 dev 层维护，app 层通过 remote_state 把它转成 ECS 需要的结构。**

---

## 5. GitHub Actions：完整 CI/CD 流水线

`.github/workflows/deploy-rag-api-gateway.yml`（简版结构）：

```yaml
name: Deploy rag-api-gateway

on:
  push:
    branches: [ main ]
    paths:
      - "services/api_gateway/**"
      - "docker/api_gateway.Dockerfile"
      - "infra/terraform/app/rag-api-gateway/**"
      - ".github/workflows/deploy-rag-api-gateway.yml"

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      AWS_REGION: us-east-1
      ECR_REPOSITORY: rag-api-gateway
      TF_APP_DIR: infra/terraform/app/rag-api-gateway

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_GITHUB_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push image
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          IMAGE_TAG=${GITHUB_SHA::7}
          IMAGE_URI="${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}"
          docker build -f docker/api_gateway.Dockerfile -t "${IMAGE_URI}" .
          docker push "${IMAGE_URI}"
          echo "image_tag=${IMAGE_TAG}" >> $GITHUB_OUTPUT

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.0

      - name: Terraform init
        working-directory: ${{ env.TF_APP_DIR }}
        run: terraform init -input=false

      - name: Terraform apply (register task definition)
        working-directory: ${{ env.TF_APP_DIR }}
        env:
          TF_VAR_image_tag: ${{ steps.build-image.outputs.image_tag }}
          TF_VAR_aws_region: ${{ env.AWS_REGION }}
        run: terraform apply -auto-approve -input=false

      - name: Read Terraform outputs
        id: tf-output
        working-directory: ${{ env.TF_APP_DIR }}
        run: |
          TASK_DEF_ARN=$(terraform output -raw task_definition_arn)
          CLUSTER_NAME=$(terraform output -raw ecs_cluster_name)
          SERVICE_NAME=$(terraform output -raw rag_api_gateway_service_name)
          echo "task_definition_arn=${TASK_DEF_ARN}" >> $GITHUB_OUTPUT
          echo "cluster_name=${CLUSTER_NAME}" >> $GITHUB_OUTPUT
          echo "service_name=${SERVICE_NAME}" >> $GITHUB_OUTPUT

      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster "${{ steps.tf-output.outputs.cluster_name }}" \
            --service "${{ steps.tf-output.outputs.service_name }}" \
            --task-definition "${{ steps.tf-output.outputs.task_definition_arn }}" \
            --force-new-deployment
```

**Secrets：**

* 唯一需要的：`AWS_GITHUB_ROLE_ARN`（值 = dev 输出的 `github_actions_role_arn`）

> **坑 4：刚开始你看到 dev 输出的 ARN 是“明文”，以为不安全**
>
> * 实际上 ARN 只是资源 ID，不是密钥；
> * 真正安全依赖 OIDC token + role 的 assume policy；
> * 别人拿到 ARN 也无法从自己仓库 assume 这个 role。

---

## 6. 踩坑汇总 & 心得

1. **EntityAlreadyExists（OIDC / LogGroup / Role）**

   * 原因：AWS 上资源已经存在，但 Terraform state 里没有记录。
   * 方案：

     * 正式环境应该用 `terraform import` 接管；
     * 开发环境你选择了删除旧资源 + 重新 apply。

2. **GitHub Role 权限不足（ecs:DeregisterTaskDefinition）**

   * 现象：`AccessDeniedException: ecs:DeregisterTaskDefinition`
   * 解决：在 IAM policy 里加上该 action。

3. **TaskDefinition env 丢失**

   * 一开始 app 层重新定义 TaskDefinition，只写了 image/ports/log，没有带 environment；
   * 新 revision（v6）完全没 env，运气好老的 v4 还在跑所以没立刻炸；
   * 最终通过 `terraform_remote_state` 把 dev 层的 env map 转成 ECS 的 environment list，写进 app 的 `container_definitions`。

4. **“别人拿到 ARN 会不会改我 AWS？”**

   * 答案：不会。
   * 只有满足 `sub = repo:gaozhen0523/rag-milvus-enterprise:*` 的 OIDC token 才能 AssumeRole；
   * 这个 token 只能由 GitHub 针对你的 repo 生成，别人仓库永远拿不到。

5. **控制台观察 Task vs TaskDefinition**

   * Service 的任务列表里，可能同时存在旧 revision 和新 revision；
   * 要确认环境变量，优先看：

     * Task → Container → Environment（实际运行时）
     * TaskDefinition 最新 revision 的 JSON 页面。

---


