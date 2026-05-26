# 网关服务详细设计

网关服务是外部调用进入业务微服务的统一入口。它负责路由匹配、反向代理、鉴权接入、限流、访问日志和基础降级，帮助小团队在不引入大型网关平台的情况下获得统一流量入口。

## 服务职责

网关服务负责：

- 管理 HTTP 路由规则。
- 根据服务注册发现查询上游实例。
- 代理外部请求到业务服务。
- 接入鉴权服务校验用户令牌。
- 执行简单限流和基础熔断。
- 记录访问日志和 Trace。
- 提供内嵌 UI 管理路由、监控流量和查看错误。

网关服务不负责：

- 复杂业务编排。
- 长事务处理。
- 替代业务服务鉴权的全部细节。
- 替代完整 API 管理平台。
- 负责服务进程调度。

## 目标用户

- 前端和外部系统：通过网关访问业务 API。
- 后端开发：配置路由、观察请求失败。
- 运维人员：管理上游、限流规则和流量状态。
- 安全管理员：管理需要鉴权的入口策略。

## 核心功能

| 功能 | MVP 要求 | 后续演进 |
| --- | --- | --- |
| 路由管理 | 路径前缀匹配到服务名 | 域名、Header、权重路由 |
| 反向代理 | 转发 HTTP 请求和响应 | 超时重试策略 |
| 鉴权接入 | 校验 Bearer Token | 多认证方式 |
| 服务发现 | 从注册中心读取健康实例 | 本地缓存变更通知 |
| 限流 | 按路由固定窗口限流 | 令牌桶、分布式限流 |
| 熔断 | 短时间屏蔽连续失败实例 | 半开探测 |
| 访问日志 | 记录状态码、耗时、上游实例 | 日志采集集成 |
| UI 管理 | 管理路由和查看监控 | 发布审批 |

## 数据模型

### route

| 字段 | 含义 |
| --- | --- |
| `route_id` | 路由 ID |
| `name` | 路由名称 |
| `env` | 环境 |
| `path_prefix` | 路径前缀 |
| `upstream_service` | 上游服务名 |
| `strip_prefix` | 是否去掉前缀后转发 |
| `auth_required` | 是否需要鉴权 |
| `rate_limit_per_minute` | 每分钟请求上限 |
| `timeout_ms` | 代理超时时间 |
| `status` | `enabled` 或 `disabled` |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

### upstream_cache

| 字段 | 含义 |
| --- | --- |
| `service_name` | 服务名 |
| `env` | 环境 |
| `instances` | 健康实例列表 |
| `refreshed_at` | 最近刷新时间 |
| `expires_at` | 缓存过期时间 |

### access_log

| 字段 | 含义 |
| --- | --- |
| `log_id` | 日志 ID |
| `request_id` | 请求 ID |
| `trace_id` | 链路 ID |
| `route_id` | 命中路由 |
| `method` | 原始请求方法 |
| `path` | 请求路径 |
| `status_code` | 响应状态码 |
| `duration_ms` | 耗时 |
| `upstream` | 上游实例 |
| `client_ip` | 调用方 IP |
| `created_at` | 创建时间 |

说明：网关对业务流量可以代理调用方原始 HTTP 方法；本文的 `GET`/`POST` 限制适用于基础服务自身的管理 API 设计。若团队希望业务 API 也统一为 `GET`/`POST`，可在业务项目规范中继续约束。

## HTTP API

网关管理 API 只使用 `GET` 和 `POST`。路径只表达资源，动作放在 payload 的 `action` 字段中。

### 路由查询

```http
GET /routes?env=prod&keyword=order&page=1&page_size=20
Authorization: Bearer <access_token>
```

返回路由列表。

### 路由变更

```http
POST /routes
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "create",
  "name": "订单服务路由",
  "env": "prod",
  "path_prefix": "/api/order",
  "upstream_service": "order-service",
  "strip_prefix": true,
  "auth_required": true,
  "rate_limit_per_minute": 6000,
  "timeout_ms": 3000,
  "reason": "新增订单服务入口"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建路由 |
| `update` | 修改路由 |
| `delete` | 删除路由 |
| `enable` | 启用路由 |
| `disable` | 停用路由 |
| `publish` | 发布路由配置 |
| `rollback` | 回滚路由配置 |

### 上游查询

```http
GET /upstreams?service_name=order-service&env=prod
Authorization: Bearer <access_token>
```

返回网关当前缓存的上游实例和健康状态。

### 上游操作

```http
POST /upstreams
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "refresh",
  "service_name": "order-service",
  "env": "prod",
  "reason": "手动刷新服务发现缓存"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `refresh` | 手动刷新服务发现缓存 |
| `disable` | 临时屏蔽某个上游实例 |
| `enable` | 恢复某个上游实例 |

### 访问日志查询

```http
GET /access-logs?route_id=route_001&status_code=500&page=1&page_size=50
Authorization: Bearer <access_token>
```

返回访问日志摘要。

### 健康检查和指标

```http
GET /health
GET /metrics
```

`GET /metrics` 至少返回：

- 请求总数。
- 2xx、4xx、5xx 数量。
- 路由命中次数。
- 路由未命中次数。
- 鉴权失败次数。
- 限流拒绝次数。
- 上游失败次数。
- P95 代理耗时。

## 代理流程

1. 网关接收外部请求，生成或透传 `X-Request-Id` 和 `X-Trace-Id`。
2. 根据请求路径匹配启用状态的路由。
3. 如果路由要求鉴权，调用鉴权服务校验令牌，或使用本地短缓存校验结果。
4. 检查路由限流规则。
5. 从服务发现缓存选择健康上游实例。
6. 转发请求到上游，并附加 `X-Request-Id`、`X-Trace-Id`、`X-Forwarded-For`。
7. 记录访问日志和 Span。
8. 将响应返回给调用方。

## 内嵌 UI

默认访问路径为 `/ui`。

### 页面规划

| 页面 | 能力 |
| --- | --- |
| 概览 | 展示请求量、错误率、P95、路由数量、异常上游 |
| 路由管理 | 创建、编辑、启用、停用、删除和发布路由 |
| 上游服务 | 查看服务发现缓存、健康实例和屏蔽实例 |
| 限流规则 | 查看和调整路由限流参数 |
| 访问日志 | 按路由、状态码、Trace ID 查询日志 |
| 监控 | 查看流量曲线、错误趋势、上游失败 |
| 审计日志 | 查看路由变更、发布和回滚记录 |
| 使用说明 | 说明如何配置路由和接入鉴权 |

### 危险操作确认

以下操作必须确认并填写原因：

- 停用路由。
- 删除路由。
- 发布路由配置。
- 回滚路由配置。
- 屏蔽上游实例。
- 调整生产限流阈值。

## 使用说明

### 管理员部署

1. 创建服务目录，例如 `/opt/micro-infra/api-gateway`。
2. 放入二进制文件 `api-gateway`。
3. 复制 `config.example.toml` 为 `config.toml`。
4. 复制 `.env.example` 为 `.env`。
5. 修改监听端口、注册中心地址、鉴权服务地址和追踪服务地址。
6. 使用 systemd 启动服务。
7. 打开 `http://服务器地址:18080/ui` 创建第一条路由。

### 配置路由

1. 进入路由管理页面。
2. 创建路由，填写路径前缀和上游服务名。
3. 根据需要开启鉴权。
4. 设置代理超时和限流阈值。
5. 保存草稿并发布。
6. 访问外部入口验证转发结果。

### 排查请求失败

1. 在访问日志中按 `X-Request-Id` 或 `X-Trace-Id` 查询。
2. 查看命中路由、上游实例和状态码。
3. 如果是鉴权失败，检查鉴权服务和令牌状态。
4. 如果是上游失败，检查服务注册发现中的实例状态。
5. 在链路追踪服务中打开对应 Trace。

## 权限要求

| 权限 | 能力 |
| --- | --- |
| `gateway:read` | 查看路由、上游和访问日志 |
| `gateway:write` | 创建和修改路由 |
| `gateway:publish` | 发布和回滚路由 |
| `gateway:operate` | 手动刷新或屏蔽上游 |
| `gateway:audit` | 查看审计日志 |

## 限流和熔断

MVP 限流策略：

- 按路由固定窗口计数。
- 超过阈值返回 `COMMON_TOO_MANY_REQUESTS`。
- 计数保存在内存中，单机部署够用。

MVP 熔断策略：

- 上游实例连续失败超过阈值后，短时间跳过该实例。
- 跳过状态只保存在网关内存中。
- UI 上游页面展示被临时跳过的实例。

## 监控和排障

### 关键指标

- `gateway_requests_total`：请求总数。
- `gateway_4xx_total`：客户端错误数。
- `gateway_5xx_total`：服务端错误数。
- `gateway_route_miss_total`：路由未命中次数。
- `gateway_auth_failed_total`：鉴权失败次数。
- `gateway_rate_limited_total`：限流拒绝次数。
- `gateway_upstream_failed_total`：上游失败次数。
- `gateway_p95_latency_ms`：P95 响应耗时。

### 常见问题

| 问题 | 排查方式 |
| --- | --- |
| 路由未命中 | 检查路径前缀、路由是否启用、路由是否已发布 |
| 鉴权失败 | 检查令牌是否过期、鉴权服务是否可用、路由是否要求鉴权 |
| 上游不可用 | 检查服务注册发现中是否存在健康实例 |
| 请求被限流 | 检查路由限流阈值和当前请求量 |
| 响应超时 | 检查代理超时、业务服务耗时和链路追踪 |

## config.example.toml

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要提示新增配置项。
version = 1

[server]
# HTTP 监听地址。网关通常需要被外部访问，可监听所有网卡。
listen_addr = "0.0.0.0"

# HTTP 监听端口。网关推荐使用 18080。
listen_port = 18080

# 请求读取超时时间，单位秒。
read_timeout_seconds = 15

# 请求写入超时时间，单位秒。
write_timeout_seconds = 30

# 请求体最大字节数。需要按业务上传需求调整。
max_body_bytes = 10485760

[ui]
# 是否启用内嵌管理 UI。生产环境必须配合鉴权。
enabled = true

# UI 访问路径。
path = "/ui"

[auth]
# 是否要求管理 API 和 UI 鉴权。生产环境必须为 true。
required = true

# 鉴权服务地址。用于校验用户令牌。
auth_service_url = "http://127.0.0.1:18030"

# 鉴权校验结果缓存秒数。过长会导致权限变更生效慢。
token_cache_seconds = 30

[registry]
# 服务注册发现地址。网关通过它查询上游实例。
service_registry_url = "http://127.0.0.1:18020"

# 服务发现缓存秒数。过短会增加注册中心压力，过长会导致实例变化生效慢。
discovery_cache_seconds = 10

[storage]
# 存储类型。MVP 使用 "sqlite"，后续可切换为 "postgres"。
type = "sqlite"

# 存储连接串。保存路由、访问日志和审计记录。
dsn = "./data/api-gateway.db"

# 最大空闲连接数。访问日志写入较多时可适当调大。
max_idle_conns = 5

# 最大打开连接数。网关并发较高时可适当调大。
max_open_conns = 30

[gateway]
# 默认代理超时时间，单位毫秒。单条路由可覆盖该值。
default_timeout_ms = 3000

# 默认每分钟限流值。0 表示不限制。
default_rate_limit_per_minute = 0

# 上游连续失败多少次后临时跳过该实例。
upstream_fail_threshold = 5

# 上游失败后跳过时长，单位秒。
upstream_cooldown_seconds = 30

# 是否记录完整访问日志。关闭后仅记录错误日志。
enable_access_log = true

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

# 采样比例，范围 0 到 1。网关流量大时可适当降低。
sample_rate = 0.2
```

## .env.example

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
API_GATEWAY_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
API_GATEWAY_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
API_GATEWAY_LISTEN_PORT=

# 初始化管理员密钥。只在首次初始化时使用，生产环境必须修改。
API_GATEWAY_BOOTSTRAP_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
API_GATEWAY_STORAGE_DSN=

# 鉴权服务地址。为空时使用 config.toml 中的 auth.auth_service_url。
API_GATEWAY_AUTH_SERVICE_URL=

# 服务注册发现地址。为空时使用 config.toml 中的 registry.service_registry_url。
API_GATEWAY_SERVICE_REGISTRY_URL=

# 链路追踪服务地址。为空时使用 config.toml 中的 trace.tracing_service_url。
API_GATEWAY_TRACING_SERVICE_URL=

# 服务间调用密钥。用于网关调用鉴权、注册发现和追踪服务。
API_GATEWAY_SERVICE_SECRET=change-me
```

## 失败场景

- 路由不存在：返回路由未命中错误。
- 鉴权服务不可用：需要鉴权的路由返回未认证或服务暂不可用。
- 注册中心不可用：短时间使用本地缓存，缓存过期后返回上游不可用。
- 上游服务超时：返回网关错误，并记录访问日志和 Span。
- 限流触发：返回请求过多错误。
- 路由发布冲突：要求刷新路由版本后重新发布。

## MVP 范围

- 路由管理。
- 反向代理。
- 鉴权接入。
- 服务发现缓存。
- 固定窗口限流。
- 简单上游失败跳过。
- 访问日志。
- 内嵌 UI。
- 健康检查和基础指标。

## 后续演进

- 路由版本差异对比。
- 令牌桶限流。
- Header 和域名路由。
- 权重路由和灰度发布。
- 更完整的熔断半开策略。
- 访问日志归档。
- Docker Compose 和多实例部署。
