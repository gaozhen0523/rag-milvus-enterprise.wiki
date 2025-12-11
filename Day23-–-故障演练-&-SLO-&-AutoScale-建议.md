
### `Wiki: Day23 – 故障演练 & SLO & AutoScale 建议`

我给你一段可以直接放的 Markdown：

````markdown
# Day23 — 故障演练 & SLO & AutoScale 建议

## 1. RAG 服务 SLO 草案

**目标环境：dev / 演示环境（非生产）**

- **Availability**
  - 查询接口 `/query`：
    - 目标：在 Milvus / Redis 短暂故障下仍然保持 **接口可用**（返回 `200`，带 `degraded` 标记）
    - Milvus 故障时：
      - `milvus_ok = false`
      - `degraded = true`
      - `degraded_mode = "bm25_only"`
- **Latency**
  - 在 1 shard, 1 replica 的前提下：
    - P50：`< 200ms`
    - P95：`< 800ms`
    - P99：`< 1500ms`
  - 故障降级时（BM25-only）：
    - P95 可能上升，但优先保证 **可用性**。
- **Correctness**
  - 降级模式下不做向量检索，仅依赖 BM25 或返回空结果；
  - 响应体中必须显式给出降级原因：

    ```json
    {
      "degraded": true,
      "degraded_mode": "bm25_only",
      "degraded_reason": "vector_search_failed: ...",
      "milvus_ok": false,
      "redis_ok": true
    }
    ```

## 2. 故障演练脚本

### 2.1 Milvus 故障演练

1. 正常情况下访问：

   ```bash
   curl "$RAG_API/query?q=test&hybrid=true"
````

预期结果：

* `degraded = false`
* `milvus_ok = true`
* `results` 为 hybrid（vector+bm25）结果。

2. 手动停止 Milvus 容器或 Zilliz Cloud 实例（模拟故障）。

3. 再次访问同一个 query：

   ```bash
   curl "$RAG_API/query?q=test&hybrid=true"
   ```

   预期结果：

   * HTTP 仍然是 `200`
   * `degraded = true`
   * `degraded_mode = "bm25_only"`
   * `milvus_ok = false`
   * `redis_ok` 视实际情况为 true/false
   * `results` 只包含 `"sources": ["bm25"]` 的结果或为空。

4. 恢复 Milvus，再次请求：

   * `degraded = false`
   * `milvus_ok = true`

### 2.2 Redis 故障演练（Query Cache）

1. 关闭 Redis 服务。
2. 访问 `/query`：

   * 接口仍然可用；
   * `redis_ok = false`；
   * 不再使用 Redis 缓存（避免多副本不一致）。
3. 恢复 Redis 服务：

   * `redis_ok = true`；
   * `/query` 再次启用短期缓存（TTL 30s）。

## 3. Dist AutoScale 建议接口

### 3.1 API 说明

* 路径：`GET /autoscale/suggest`
* 参数：

  * `cpu` (可选，float)：当前 worker 平均 CPU 利用率（0–100）

示例：

```bash
# 只看 backlog：
curl "http://dist-api.../autoscale/suggest"

# backlog + CPU 同时考虑：
curl "http://dist-api.../autoscale/suggest?cpu=72.5"
```

### 3.2 返回示例

```json
{
  "queues": {
    "HIGH": 120,
    "MEDIUM": 30,
    "LOW": 5
  },
  "total_backlog": 155,
  "cpu_percent": 72.5,
  "backlog_based_replicas": 4,
  "cpu_based_replicas": 3,
  "desired_replicas": 4,
  "reason": "combined backlog & cpu: backlog_based=4, cpu_based=3, chosen=4",
  "rules": {
    "backlog": "total<=20→1, <=100→2, <=500→3, <=2000→4, else→6",
    "cpu": "cpu<40→1, 40-60→2, 60-75→3, >=75→4"
  },
  "recommended_aws_metric": {
    "QueueBacklog": 155,
    "CpuPercent": 72.5
  }
}
```

### 3.3 与 AWS Auto Scaling 的集成思路（非必做）

* Dist 服务负责：

  * 暴露 `/autoscale/suggest` 供运维 / Dashboard 使用。
  * 定期将队列深度写入 CloudWatch 自定义 Metric（例如 `QueueBacklog`）。
* AWS 负责：

  * 使用 CloudWatch Alarm + Application Auto Scaling 绑定 ECS Service：

    * 当 `QueueBacklog` 连续 N 分钟 > 阈值 → 自动扩容。
    * 当连续 M 分钟恢复正常 → 自动缩容。

AutoScaler 的逻辑可以直接搬进 scaling policy 的人类可读版本，用于面试讲解“如何设计一个队列驱动的自动扩缩容方案”。

````

---


