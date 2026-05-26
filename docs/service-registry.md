# 服务注册发现详细设计

服务注册发现用于记录微服务实例的运行状态，并向网关和业务服务提供可用实例查询。它不负责进程调度，只负责轻量的注册、心跳、健康状态和发现。

## 服务职责

服务注册发现负责：

- 接收服务实例注册。
- 接收实例心跳并维护健康状态。
- 提供服务和实例查询。
- 向网关提供可用上游实例。
- 支持实例手动下线和保护。
- 提供内嵌 UI 查看实例状态。
- 记录注册、心跳异常和人工操作审计。

服务注册发现不负责：

- 启动或停止业务进程。
- 替代 Kubernetes、Consul 或 Nacos。
- 做复杂流量治理。
- 直接探测业务接口之外的系统健康。

## 目标用户

- 业务服务：启动时注册实例，运行时上报心跳。
- 网关服务：查询健康实例并代理请求。
- 运维人员：查看实例状态，手动下线异常实例。
- 开发人员：排查服务发现和调用问题。

## 核心功能

| 功能 | MVP 要求 | 后续演进 |
| --- | --- | --- |
| 服务管理 | 自动记录服务名和分组 | 服务元数据模板 |
| 实例注册 | 支持服务启动注册 | SDK 自动注册 |
| 心跳 | 支持定时心跳和过期判断 | 主动健康探测 |
| 服务发现 | 按服务名、环境查询健康实例 | 权重、标签路由 |
| 手动下线 | UI 标记实例不可用 | 自动摘除策略 |
| 下线保护 | 健康实例过少时阻止批量下线 | 多机房保护 |
| 审计 | 记录人工操作 | 告警联动 |

## 数据模型

### service

| 字段 | 含义 |
| --- | --- |
| `service_id` | 服务 ID |
| `name` | 服务名，例如 `order-service` |
| `env` | 环境 |
| `description` | 服务说明 |
| `owner` | 负责人 |
| `status` | `enabled` 或 `disabled` |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

### service_instance

| 字段 | 含义 |
| --- | --- |
| `instance_id` | 实例 ID |
| `service_name` | 服务名 |
| `env` | 环境 |
| `host` | 主机名或 IP |
| `port` | 服务端口 |
| `scheme` | `http` 或 `https` |
| `metadata` | 实例元数据 |
| `status` | `healthy`、`unhealthy`、`offline` |
| `last_heartbeat_at` | 最近心跳时间 |
| `registered_at` | 注册时间 |
| `updated_at` | 更新时间 |

### heartbeat_record

| 字段 | 含义 |
| --- | --- |
| `record_id` | 心跳记录 ID |
| `instance_id` | 实例 ID |
| `status` | 上报状态 |
| `latency_ms` | 客户端观测延迟 |
| `message` | 状态说明 |
| `created_at` | 上报时间 |

## HTTP API

所有接口只使用 `GET` 和 `POST`。路径只表达资源，动作放在 payload 的 `action` 字段中。

### 服务查询

```http
GET /services?env=prod&keyword=order&page=1&page_size=20
Authorization: Bearer <access_token>
```

返回服务列表和实例统计。

### 服务变更

```http
POST /services
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "update",
  "service_name": "order-service",
  "env": "prod",
  "description": "订单服务",
  "owner": "order-team",
  "reason": "补充负责人信息"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建服务档案 |
| `update` | 更新服务说明和负责人 |
| `enable` | 启用服务 |
| `disable` | 停用服务 |

### 实例查询

```http
GET /instances?service_name=order-service&env=prod&status=healthy&page=1&page_size=50
Authorization: Bearer <access_token>
```

返回实例列表。

### 实例注册

```http
POST /instances
Content-Type: application/json
X-Service-Name: order-service
X-Trace-Id: trace_202605260201

{
  "action": "register",
  "service_name": "order-service",
  "env": "prod",
  "host": "10.0.1.21",
  "port": 8080,
  "scheme": "http",
  "metadata": {
    "version": "1.2.0",
    "zone": "default"
  }
}
```

注册成功后返回 `instance_id` 和建议心跳间隔。

### 实例心跳

```http
POST /instances
Content-Type: application/json
X-Service-Name: order-service
X-Trace-Id: trace_202605260202

{
  "action": "heartbeat",
  "instance_id": "ins_001",
  "status": "healthy",
  "latency_ms": 2,
  "message": "ok"
}
```

实例连续超过 `heartbeat_timeout_seconds` 未上报心跳时，状态变为 `unhealthy`。

### 实例人工操作

```http
POST /instances
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "disable",
  "instance_id": "ins_001",
  "reason": "该实例所在机器需要维护"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `register` | 注册实例 |
| `heartbeat` | 上报心跳 |
| `update` | 更新实例元数据 |
| `disable` | 人工下线实例 |
| `enable` | 恢复实例 |
| `delete` | 清理历史实例记录 |

### 服务发现

```http
GET /discoveries?service_name=order-service&env=prod&only_healthy=true
X-Service-Name: api-gateway
X-Trace-Id: trace_202605260203
```

返回可用实例列表。网关只应使用 `healthy` 且未被人工下线的实例。

### 健康检查和指标

```http
GET /health
GET /metrics
```

`GET /metrics` 至少返回：

- 服务数量。
- 实例总数。
- 健康实例数。
- 异常实例数。
- 心跳总数。
- 心跳超时次数。
- 服务发现查询次数。
- 存储错误数。

## 内嵌 UI

默认访问路径为 `/ui`。

### 页面规划

| 页面 | 能力 |
| --- | --- |
| 概览 | 展示服务数量、健康实例、异常实例、今日心跳量 |
| 服务列表 | 查看服务、环境、负责人和实例统计 |
| 实例列表 | 按服务、环境、状态筛选实例 |
| 实例详情 | 查看地址、元数据、心跳记录和状态变化 |
| 下线管理 | 手动下线、恢复、清理历史实例 |
| 监控 | 查看心跳延迟、超时次数、发现查询量 |
| 审计日志 | 查看人工下线、恢复和清理记录 |
| 使用说明 | 说明业务服务如何注册和心跳上报 |

### 状态展示

UI 使用清晰状态：

| 状态 | 展示含义 |
| --- | --- |
| `healthy` | 心跳正常，可被发现 |
| `unhealthy` | 心跳超时或实例自报异常，不应被网关使用 |
| `offline` | 人工下线，不应被网关使用 |
| `unknown` | 刚注册或状态暂未确认 |

## 使用说明

### 管理员部署

1. 创建服务目录，例如 `/opt/micro-infra/service-registry`。
2. 放入二进制文件 `service-registry`。
3. 复制 `config.example.toml` 为 `config.toml`。
4. 复制 `.env.example` 为 `.env`。
5. 修改监听端口、存储路径、鉴权服务地址和追踪服务地址。
6. 使用 systemd 启动服务。
7. 打开 `http://服务器地址:18020/ui` 查看服务状态。

### 业务服务接入

1. 服务启动后调用 `POST /instances`，payload 中使用 `action: "register"`。
2. 保存返回的 `instance_id`。
3. 按服务端返回的建议间隔调用 `POST /instances`，payload 中使用 `action: "heartbeat"`。
4. 服务准备停止时，可调用 `POST /instances`，payload 中使用 `action: "disable"` 并说明原因。
5. 所有请求携带 `X-Service-Name` 和 `X-Trace-Id`。

### 网关接入

1. 网关启动时读取路由配置中的服务名。
2. 转发请求前调用或缓存 `GET /discoveries` 返回的健康实例。
3. 后端请求失败时短时间降低该实例权重或跳过。
4. 定时刷新发现结果，避免每个请求都访问注册中心。

## 权限要求

| 权限 | 能力 |
| --- | --- |
| `registry:read` | 查看服务、实例和心跳 |
| `registry:write` | 修改服务元数据 |
| `registry:operate` | 下线、恢复、清理实例 |
| `registry:audit` | 查看审计日志 |

实例注册和心跳使用服务间凭证，不使用普通用户登录态。

## 下线保护

为了避免误操作导致服务完全不可用，人工下线时需要检查：

- 同一服务同一环境至少保留 `min_healthy_instances` 个健康实例。
- 批量下线数量不得超过配置的比例。
- 生产环境下线必须填写原因。

如果保护规则不满足，接口返回冲突错误，并在 UI 中展示原因。

## 监控和排障

### 关键指标

- `services_total`：服务数量。
- `instances_total`：实例数量。
- `instances_healthy_total`：健康实例数量。
- `instances_unhealthy_total`：异常实例数量。
- `heartbeat_total`：心跳总数。
- `heartbeat_timeout_total`：心跳超时次数。
- `discovery_query_total`：发现查询次数。

### 常见问题

| 问题 | 排查方式 |
| --- | --- |
| 网关找不到实例 | 检查服务名和环境是否一致，实例是否 healthy |
| 实例频繁异常 | 检查心跳间隔、网络、服务自身健康检查 |
| 下线失败 | 检查下线保护规则和剩余健康实例数 |
| 心跳成功但发现不到 | 检查实例是否被人工下线，服务是否被停用 |

## config.example.toml

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要提示新增配置项。
version = 1

[server]
# HTTP 监听地址。默认监听所有网卡。
listen_addr = "0.0.0.0"

# HTTP 监听端口。服务注册发现推荐使用 18020。
listen_port = 18020

# 请求读取超时时间，单位秒。
read_timeout_seconds = 10

# 请求写入超时时间，单位秒。
write_timeout_seconds = 10

# 请求体最大字节数。注册和心跳请求通常较小。
max_body_bytes = 1048576

[ui]
# 是否启用内嵌管理 UI。
enabled = true

# UI 访问路径。
path = "/ui"

[auth]
# 是否要求管理 API 和 UI 鉴权。生产环境必须为 true。
required = true

# 鉴权服务地址。用于校验管理员令牌。
auth_service_url = "http://127.0.0.1:18030"

[storage]
# 存储类型。MVP 使用 "sqlite"，后续可切换为 "postgres"。
type = "sqlite"

# 存储连接串。SQLite 填本地文件路径，PostgreSQL 填 DSN。
dsn = "./data/service-registry.db"

# 最大空闲连接数。SQLite 建议保持较小值。
max_idle_conns = 2

# 最大打开连接数。实例心跳较多时可适当调大。
max_open_conns = 20

[registry]
# 实例建议心跳间隔，单位秒。业务服务应按该间隔上报心跳。
heartbeat_interval_seconds = 10

# 心跳超时时间，单位秒。超过该时间未心跳则标记为 unhealthy。
heartbeat_timeout_seconds = 30

# 每个服务每个环境至少保留的健康实例数量，用于下线保护。
min_healthy_instances = 1

# 是否允许自动清理长时间离线实例。
enable_auto_cleanup = true

# 离线实例保留天数。超过后可被自动清理。
offline_retention_days = 7

[log]
# 日志级别。可选值为 "debug"、"info"、"warn"、"error"。
level = "info"

# 日志文件路径。为空时输出到标准输出。
file = ""

# 是否启用 JSON 日志。
json = true

[trace]
# 是否启用链路追踪上报。
enabled = true

# 链路追踪服务地址。
tracing_service_url = "http://127.0.0.1:18040"

# 采样比例，范围 0 到 1。注册和下线操作建议全部采样。
sample_rate = 1.0
```

## .env.example

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
SERVICE_REGISTRY_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
SERVICE_REGISTRY_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
SERVICE_REGISTRY_LISTEN_PORT=

# 初始化管理员密钥。只在首次初始化时使用，生产环境必须修改。
SERVICE_REGISTRY_BOOTSTRAP_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
SERVICE_REGISTRY_STORAGE_DSN=

# 鉴权服务地址。为空时使用 config.toml 中的 auth.auth_service_url。
SERVICE_REGISTRY_AUTH_SERVICE_URL=

# 链路追踪服务地址。为空时使用 config.toml 中的 trace.tracing_service_url。
SERVICE_REGISTRY_TRACING_SERVICE_URL=

# 服务间调用密钥。用于业务服务注册、心跳和网关发现调用。
SERVICE_REGISTRY_SERVICE_SECRET=change-me
```

## 失败场景

- 注册请求缺少服务名或地址：返回请求格式错误。
- 心跳实例不存在：返回资源不存在，客户端应重新注册。
- 心跳超时：实例状态变为 `unhealthy`，不再返回给发现接口。
- 存储不可用：服务进入异常状态，发现接口可短时间返回内存缓存。
- 下线保护触发：拒绝操作并提示剩余健康实例不足。

## MVP 范围

- 服务和实例记录。
- 实例注册和心跳。
- 健康状态维护。
- 发现查询。
- 人工下线和恢复。
- 下线保护。
- 内嵌 UI。
- 健康检查和基础指标。

## 后续演进

- Go 客户端 SDK 自动注册和心跳。
- 主动探测业务服务健康接口。
- 权重和标签路由。
- 多注册中心节点同步。
- PostgreSQL 正式支持。
- 与网关的本地缓存和变更通知。
