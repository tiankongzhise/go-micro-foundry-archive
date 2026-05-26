# 链路追踪服务详细设计

链路追踪服务用于接收、存储和查询基础服务及业务服务上报的 Trace/Span，帮助小团队定位跨服务调用问题。它强调够用、轻量、易部署，不替代完整 APM 平台。

## 服务职责

链路追踪服务负责：

- 接收 Trace/Span 写入。
- 按 Trace ID 查询完整调用链。
- 按服务、时间、状态和耗时筛选 Trace。
- 支持采样策略配置。
- 关联请求日志中的 `X-Trace-Id`。
- 提供内嵌 UI 查询链路和查看慢请求。
- 提供写入量、错误量和存储状态监控。

链路追踪服务不负责：

- 采集主机指标。
- 替代日志系统。
- 提供完整 APM 探针生态。
- 做复杂拓扑分析和告警平台。

## 目标用户

- 开发人员：按 Trace ID 排查跨服务调用问题。
- 测试人员：观察接口链路和慢请求。
- 运维人员：查看基础服务错误和存储状态。
- 基础服务和业务服务：上报 Span。

## 核心功能

| 功能 | MVP 要求 | 后续演进 |
| --- | --- | --- |
| Span 写入 | HTTP 写入单个或批量 Span | OpenTelemetry Collector 兼容 |
| Trace 查询 | 按 Trace ID 查询完整链路 | 调用拓扑 |
| 条件筛选 | 按服务、状态、耗时、时间查询 | 多维聚合 |
| 采样 | 服务级采样比例 | 动态采样 |
| 日志关联 | 通过 Trace ID 关联日志 | 日志系统跳转 |
| UI 查询 | 链路列表和详情瀑布图 | 性能分析图 |
| 数据保留 | 按天数清理历史数据 | 冷热分层 |

## 数据模型

### trace

| 字段 | 含义 |
| --- | --- |
| `trace_id` | 链路 ID |
| `root_service` | 根服务 |
| `name` | 根请求名称 |
| `status` | `ok` 或 `error` |
| `duration_ms` | 总耗时 |
| `started_at` | 开始时间 |
| `ended_at` | 结束时间 |
| `created_at` | 写入时间 |

### span

| 字段 | 含义 |
| --- | --- |
| `span_id` | Span ID |
| `trace_id` | 链路 ID |
| `parent_span_id` | 父 Span ID |
| `service_name` | 服务名 |
| `operation` | 操作名称 |
| `kind` | `server`、`client`、`internal` |
| `status` | `ok` 或 `error` |
| `duration_ms` | 耗时 |
| `tags` | 标签 |
| `logs` | Span 内事件 |
| `started_at` | 开始时间 |
| `ended_at` | 结束时间 |

### sampling_rule

| 字段 | 含义 |
| --- | --- |
| `rule_id` | 规则 ID |
| `service_name` | 服务名 |
| `env` | 环境 |
| `sample_rate` | 采样比例 |
| `status` | `enabled` 或 `disabled` |
| `updated_at` | 更新时间 |

## Trace Header

所有基础服务和业务服务统一使用：

| Header | 用途 |
| --- | --- |
| `X-Trace-Id` | 链路 ID，跨服务传递 |
| `X-Request-Id` | 单次请求 ID |
| `X-Parent-Span-Id` | 父 Span ID，可选 |

入口服务未收到 `X-Trace-Id` 时必须生成。下游调用必须透传 `X-Trace-Id`。

## HTTP API

所有接口只使用 `GET` 和 `POST`。路径只表达资源，动作放在 payload 的 `action` 字段中。

### Trace 查询

```http
GET /traces?service_name=api-gateway&status=error&page=1&page_size=20
Authorization: Bearer <access_token>
```

支持 query：

| 参数 | 含义 |
| --- | --- |
| `trace_id` | 精确查询指定 Trace |
| `service_name` | 按服务筛选 |
| `status` | `ok` 或 `error` |
| `min_duration_ms` | 查询慢请求 |
| `start_time` | 开始时间 |
| `end_time` | 结束时间 |

### Span 查询

```http
GET /spans?trace_id=trace_202605260301
Authorization: Bearer <access_token>
```

返回指定 Trace 下的 Span 列表，按开始时间排序。

### Span 写入

```http
POST /spans
Content-Type: application/json
X-Service-Name: api-gateway
X-Trace-Id: trace_202605260301

{
  "action": "create",
  "spans": [
    {
      "trace_id": "trace_202605260301",
      "span_id": "span_001",
      "parent_span_id": "",
      "service_name": "api-gateway",
      "operation": "proxy /api/order",
      "kind": "server",
      "status": "ok",
      "duration_ms": 42,
      "tags": {
        "route_id": "route_001",
        "http.status_code": "200"
      },
      "started_at": "2026-05-26T12:00:00+08:00",
      "ended_at": "2026-05-26T12:00:00.042+08:00"
    }
  ]
}
```

写入接口支持批量 Span，减少请求次数。

### 采样规则查询

```http
GET /sampling-rules?service_name=api-gateway&env=prod&page=1&page_size=20
Authorization: Bearer <access_token>
```

### 采样规则变更

```http
POST /sampling-rules
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "update",
  "service_name": "api-gateway",
  "env": "prod",
  "sample_rate": 0.2,
  "reason": "网关流量较大，降低采样比例"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建采样规则 |
| `update` | 修改采样比例 |
| `enable` | 启用规则 |
| `disable` | 停用规则 |
| `delete` | 删除规则 |

### 数据维护

```http
POST /trace-storage
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "cleanup",
  "before_days": 7,
  "reason": "清理超过 7 天的链路数据"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `cleanup` | 清理历史 Trace/Span |
| `compact` | 压缩或整理本地存储 |

### 健康检查和指标

```http
GET /health
GET /metrics
```

`GET /metrics` 至少返回：

- Trace 总数。
- Span 总数。
- Span 写入次数。
- Span 写入失败次数。
- 查询次数。
- 慢 Trace 数量。
- 存储占用大小。
- 清理任务执行次数。

## 内嵌 UI

默认访问路径为 `/ui`。

### 页面规划

| 页面 | 能力 |
| --- | --- |
| 概览 | 展示 Trace 数、Span 写入量、错误 Trace、慢请求 |
| Trace 查询 | 按 Trace ID、服务、状态、耗时和时间范围筛选 |
| Trace 详情 | 展示 Span 树、耗时瀑布、标签和日志事件 |
| 慢请求 | 展示超过阈值的 Trace |
| 错误链路 | 展示包含错误 Span 的 Trace |
| 采样规则 | 管理服务级采样比例 |
| 存储管理 | 查看存储占用，手动清理历史数据 |
| 监控 | 查看写入量、失败量、查询耗时 |
| 使用说明 | 说明如何传递 Trace Header 和上报 Span |

### Trace 详情展示

Trace 详情页至少展示：

- Trace 基本信息。
- Span 父子关系。
- 每个 Span 的服务名、操作名、状态和耗时。
- 错误 Span 高亮。
- 标签和日志事件展开查看。
- `request_id` 和相关日志检索提示。

MVP 可以用表格和缩进树展示，不要求复杂图形库。

## 使用说明

### 管理员部署

1. 创建服务目录，例如 `/opt/micro-infra/tracing-service`。
2. 放入二进制文件 `tracing-service`。
3. 复制 `config.example.toml` 为 `config.toml`。
4. 复制 `.env.example` 为 `.env`。
5. 修改监听端口、存储路径、鉴权服务地址和数据保留天数。
6. 使用 systemd 启动服务。
7. 打开 `http://服务器地址:18040/ui` 查看写入状态。

### 服务接入

1. 服务收到请求时读取 `X-Trace-Id`，没有则生成。
2. 为当前处理过程生成 `span_id`。
3. 调用下游服务时透传 `X-Trace-Id` 和当前 `span_id`。
4. 请求结束后将 Span 写入 `POST /spans`。
5. 写入失败不能影响业务请求，只记录本地错误日志。

### 排查链路

1. 从网关访问日志或错误提示中复制 `trace_id`。
2. 在链路追踪 UI 的 Trace 查询页输入 Trace ID。
3. 查看错误 Span 或耗时最长 Span。
4. 根据服务名和 `request_id` 到对应服务日志中继续排查。

## 权限要求

| 权限 | 能力 |
| --- | --- |
| `trace:read` | 查询 Trace 和 Span |
| `trace:write` | 写入 Span |
| `trace:rule` | 管理采样规则 |
| `trace:operate` | 清理和整理存储 |
| `trace:audit` | 查看审计日志 |

Span 写入使用服务间凭证，不要求普通用户登录态。

## 采样策略

MVP 采用服务级采样：

- 每个服务可配置 `sample_rate`。
- `0` 表示不采样，`1` 表示全部采样。
- 错误请求建议强制采样。
- 管理操作建议强制采样。

采样决策应尽量在请求入口确定，并通过 Trace 上下文传递，避免同一条链路部分服务采样、部分服务不采样。

## 数据保留

默认保留 7 天链路数据。清理策略：

- 定时清理超过保留天数的数据。
- UI 可手动触发清理。
- 清理操作必须记录审计日志。
- 存储占用超过阈值时在 UI 概览页提示。

## 监控和排障

### 关键指标

- `trace_total`：Trace 数量。
- `span_total`：Span 数量。
- `span_write_total`：Span 写入次数。
- `span_write_failed_total`：Span 写入失败次数。
- `trace_query_total`：查询次数。
- `slow_trace_total`：慢 Trace 数量。
- `trace_storage_bytes`：存储占用。

### 常见问题

| 问题 | 排查方式 |
| --- | --- |
| 查不到 Trace | 检查服务是否上报、采样比例、Trace ID 是否一致 |
| Span 断裂 | 检查下游调用是否透传 `X-Trace-Id` 和父 Span |
| 写入失败 | 检查服务间凭证、请求体大小、存储状态 |
| 存储增长过快 | 降低采样比例或缩短保留天数 |
| UI 查询慢 | 检查时间范围是否过大、索引和存储状态 |

## config.example.toml

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要提示新增配置项。
version = 1

[server]
# HTTP 监听地址。默认监听所有网卡。
listen_addr = "0.0.0.0"

# HTTP 监听端口。链路追踪服务推荐使用 18040。
listen_port = 18040

# 请求读取超时时间，单位秒。批量 Span 写入时可适当调大。
read_timeout_seconds = 15

# 请求写入超时时间，单位秒。
write_timeout_seconds = 15

# 请求体最大字节数。批量 Span 写入可能较大。
max_body_bytes = 5242880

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

# 存储连接串。保存 Trace、Span、采样规则和审计记录。
dsn = "./data/tracing-service.db"

# 最大空闲连接数。查询和写入都较频繁时可适当调大。
max_idle_conns = 5

# 最大打开连接数。Span 写入量较大时可适当调大。
max_open_conns = 30

[tracing]
# 默认采样比例，范围 0 到 1。服务级规则不存在时使用该值。
default_sample_rate = 1.0

# 错误请求是否强制采样。建议开启。
force_sample_error = true

# 慢请求阈值，单位毫秒。超过后在 UI 慢请求页展示。
slow_trace_threshold_ms = 1000

# 链路数据保留天数。小团队默认 7 天通常足够。
retention_days = 7

# 是否启用定时清理任务。
enable_auto_cleanup = true

# 自动清理任务执行间隔，单位小时。
cleanup_interval_hours = 24

[log]
# 日志级别。可选值为 "debug"、"info"、"warn"、"error"。
level = "info"

# 日志文件路径。为空时输出到标准输出。
file = ""

# 是否启用 JSON 日志。
json = true
```

## .env.example

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
TRACING_SERVICE_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
TRACING_SERVICE_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
TRACING_SERVICE_LISTEN_PORT=

# 初始化管理员密钥。只在首次初始化时使用，生产环境必须修改。
TRACING_SERVICE_BOOTSTRAP_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
TRACING_SERVICE_STORAGE_DSN=

# 鉴权服务地址。为空时使用 config.toml 中的 auth.auth_service_url。
TRACING_SERVICE_AUTH_SERVICE_URL=

# 服务间调用密钥。用于基础服务和业务服务写入 Span。
TRACING_SERVICE_SERVICE_SECRET=change-me
```

## 失败场景

- Span 写入缺少 Trace ID：返回请求格式错误。
- 批量写入过大：返回请求体过大错误，调用方应拆分。
- 存储不可用：写入失败并记录指标，业务服务不能因此阻塞主流程。
- 采样规则冲突：要求刷新后重新提交。
- 清理任务失败：UI 概览提示存储清理异常。

## MVP 范围

- Span 批量写入。
- Trace 和 Span 查询。
- 服务级采样规则。
- 慢请求和错误链路筛选。
- 内嵌 UI。
- 数据保留和手动清理。
- 健康检查和基础指标。

## 后续演进

- OpenTelemetry 协议兼容。
- 更丰富的瀑布图展示。
- 服务调用拓扑。
- 日志系统跳转。
- 动态采样。
- PostgreSQL 正式支持。
- 分区表和冷热数据归档。
