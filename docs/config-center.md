# 配置中心详细设计

配置中心用于统一管理业务服务和基础服务的运行配置，支持环境隔离、版本管理、发布、回滚和客户端拉取。它面向小团队，强调简单可靠，不追求复杂规则引擎。

## 服务职责

配置中心负责：

- 管理应用、环境、配置项和配置版本。
- 支持配置草稿、发布和回滚。
- 为业务服务提供配置拉取接口。
- 为管理员提供内嵌 UI。
- 记录配置变更审计。
- 提供配置读取、发布和存储状态监控。

配置中心不负责：

- 理解业务配置的语义。
- 替代业务后台。
- 做复杂灰度编排和动态脚本执行。
- 保存大体积文件或二进制配置。

## 目标用户

- 开发人员：创建和调整开发、测试环境配置。
- 测试人员：查看环境配置和发布记录。
- 运维人员：管理生产配置、回滚错误发布、排查配置拉取问题。
- 业务服务：启动或运行时拉取配置。

## 核心功能

| 功能 | MVP 要求 | 后续演进 |
| --- | --- | --- |
| 应用管理 | 创建应用，维护应用编码和说明 | 应用分组、负责人 |
| 环境管理 | 支持 `dev`、`test`、`prod` | 自定义环境和环境模板 |
| 配置项管理 | key-value 文本配置 | JSON 校验、类型约束 |
| 版本管理 | 每次发布生成版本 | 版本差异对比 |
| 发布 | 将草稿发布为指定环境版本 | 灰度发布 |
| 回滚 | 回滚到历史版本 | 回滚审批 |
| 客户端拉取 | 按应用和环境拉取已发布配置 | 长轮询和本地缓存 SDK |
| 审计 | 记录变更人、原因和结果 | 审批流 |

## 数据模型

### app

| 字段 | 含义 |
| --- | --- |
| `app_id` | 应用 ID |
| `code` | 应用编码，例如 `order` |
| `name` | 应用名称 |
| `description` | 应用说明 |
| `owner` | 负责人 |
| `status` | `enabled` 或 `disabled` |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

### config_item

| 字段 | 含义 |
| --- | --- |
| `config_id` | 配置项 ID |
| `app_id` | 所属应用 |
| `env` | 环境 |
| `key` | 配置键 |
| `value` | 配置值 |
| `description` | 配置说明 |
| `status` | `draft`、`published`、`deleted` |
| `updated_by` | 最近修改人 |
| `updated_at` | 最近修改时间 |

### config_version

| 字段 | 含义 |
| --- | --- |
| `version_id` | 版本 ID |
| `app_id` | 应用 ID |
| `env` | 环境 |
| `version` | 递增版本号 |
| `snapshot` | 配置快照 |
| `reason` | 发布或回滚原因 |
| `created_by` | 操作者 |
| `created_at` | 创建时间 |

## HTTP API

所有接口只使用 `GET` 和 `POST`。路径只表达资源，动作放在 payload 的 `action` 字段中。

### 应用查询

```http
GET /apps?keyword=order&page=1&page_size=20
Authorization: Bearer <access_token>
```

返回应用列表。

### 应用变更

```http
POST /apps
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "create",
  "code": "order",
  "name": "订单服务",
  "description": "订单业务服务配置",
  "owner": "order-team"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建应用 |
| `update` | 修改应用名称、说明或负责人 |
| `disable` | 停用应用 |
| `enable` | 启用应用 |

### 配置查询

```http
GET /configs?app=order&env=prod&page=1&page_size=50
Authorization: Bearer <access_token>
```

返回指定应用和环境的配置项列表。

### 配置变更

```http
POST /configs
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "update",
  "app": "order",
  "env": "prod",
  "key": "server.timeout_ms",
  "value": "5000",
  "description": "订单服务请求超时时间",
  "reason": "生产环境临时调整"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 新增配置项 |
| `update` | 修改配置项 |
| `delete` | 标记删除配置项 |
| `publish` | 发布当前草稿 |
| `rollback` | 回滚到指定版本 |

发布示例：

```json
{
  "action": "publish",
  "app": "order",
  "env": "prod",
  "reason": "发布订单服务生产配置"
}
```

回滚示例：

```json
{
  "action": "rollback",
  "app": "order",
  "env": "prod",
  "target_version": 8,
  "reason": "新版本配置导致超时增多"
}
```

### 版本查询

```http
GET /config-versions?app=order&env=prod&page=1&page_size=20
Authorization: Bearer <access_token>
```

返回发布和回滚历史。

### 客户端配置拉取

```http
GET /client-configs?app=order&env=prod&version=12
X-Service-Name: order-service
X-Trace-Id: trace_202605260101
```

返回指定应用和环境的已发布配置。`version` 可选，客户端可用它判断是否需要更新。

### 健康检查和指标

```http
GET /health
GET /metrics
```

`GET /metrics` 至少返回：

- 配置项总数。
- 应用数量。
- 发布次数。
- 回滚次数。
- 客户端拉取次数。
- 配置拉取错误数。
- 存储读写错误数。

## 内嵌 UI

默认访问路径为 `/ui`。

### 页面规划

| 页面 | 能力 |
| --- | --- |
| 概览 | 展示应用数量、配置项数量、今日发布次数、拉取量、最近错误 |
| 应用管理 | 创建、编辑、启用、停用应用 |
| 配置管理 | 按应用和环境查看配置，创建、编辑、删除配置项 |
| 发布管理 | 查看草稿差异，发布配置，填写发布原因 |
| 版本历史 | 查看历史版本，执行回滚 |
| 监控 | 查看拉取量、错误数、存储状态和接口耗时 |
| 审计日志 | 查看配置变更、发布和回滚记录 |
| 使用说明 | 说明如何接入配置中心和常见排障 |

### 操作确认

以下操作必须弹窗确认并填写原因：

- 删除配置项。
- 发布配置。
- 回滚版本。
- 停用应用。

## 使用说明

### 管理员部署

1. 创建服务目录，例如 `/opt/micro-infra/config-center`。
2. 放入二进制文件 `config-center`。
3. 复制 `config.example.toml` 为 `config.toml`。
4. 复制 `.env.example` 为 `.env`。
5. 修改监听端口、存储路径、鉴权服务地址和追踪服务地址。
6. 使用 systemd 启动服务。
7. 打开 `http://服务器地址:18010/ui` 完成初始化检查。

### 管理员日常操作

1. 在应用管理中创建应用。
2. 在配置管理中选择应用和环境。
3. 新增或修改配置项。
4. 在发布管理中查看变更摘要。
5. 填写发布原因并发布。
6. 出现问题时在版本历史中选择目标版本回滚。

### 业务服务接入

1. 启动时请求 `GET /client-configs?app=应用编码&env=环境`。
2. 将返回配置加载到本地内存。
3. 定时重新拉取配置，MVP 建议 30 秒到 60 秒一次。
4. 拉取失败时继续使用本地缓存，并记录错误日志。
5. 每次拉取都携带 `X-Service-Name` 和 `X-Trace-Id`。

## 权限要求

| 权限 | 能力 |
| --- | --- |
| `config:read` | 查看应用、配置和版本 |
| `config:write` | 创建和修改配置 |
| `config:publish` | 发布和回滚配置 |
| `config:admin` | 管理应用和高级设置 |
| `config:audit` | 查看审计日志 |

客户端拉取配置可使用服务间凭证，不需要普通用户登录态。

## 监控和排障

### 关键指标

- `config_items_total`：配置项数量。
- `config_publish_total`：发布次数。
- `config_rollback_total`：回滚次数。
- `client_pull_total`：客户端拉取次数。
- `client_pull_error_total`：客户端拉取失败次数。
- `storage_error_total`：存储错误次数。

### 常见问题

| 问题 | 排查方式 |
| --- | --- |
| 业务服务没有拿到新配置 | 检查是否已发布、应用编码和环境是否正确、客户端是否缓存旧版本 |
| 发布失败 | 检查权限、配置项格式、存储状态和审计日志 |
| 回滚后仍异常 | 检查业务服务是否重新拉取、是否存在本地覆盖配置 |
| UI 无法登录 | 检查鉴权服务地址、令牌是否过期、系统时间是否正确 |

## config.example.toml

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要提示新增配置项。
version = 1

[server]
# HTTP 监听地址。默认监听所有网卡；生产环境如只允许反向代理访问，可改为 "127.0.0.1"。
listen_addr = "0.0.0.0"

# HTTP 监听端口。配置中心推荐使用 18010。
listen_port = 18010

# 请求读取超时时间，单位秒。配置项内容较大时可适当调大。
read_timeout_seconds = 10

# 请求写入超时时间，单位秒。网络较慢时可适当调大。
write_timeout_seconds = 10

# 请求体最大字节数。用于限制单次配置提交大小。
max_body_bytes = 1048576

[ui]
# 是否启用内嵌管理 UI。生产环境建议启用并配合鉴权。
enabled = true

# UI 访问路径。只作为页面入口，不表达业务动作。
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
dsn = "./data/config-center.db"

# 最大空闲连接数。SQLite 建议保持较小值。
max_idle_conns = 2

# 最大打开连接数。配置中心并发不高时无需设置过大。
max_open_conns = 10

[config_center]
# 默认环境列表。用于 UI 初始化环境筛选项。
environments = ["dev", "test", "prod"]

# 客户端拉取建议间隔，单位秒。业务服务可参考该值设置轮询。
client_pull_interval_seconds = 30

# 是否允许客户端拉取未发布草稿。生产环境必须为 false。
allow_pull_draft = false

# 单个应用单个环境保留的历史版本数量。超过后可归档或清理。
max_versions_per_env = 100

[log]
# 日志级别。可选值为 "debug"、"info"、"warn"、"error"。
level = "info"

# 日志文件路径。为空时输出到标准输出。
file = ""

# 是否启用 JSON 日志。生产环境建议为 true。
json = true

[trace]
# 是否启用链路追踪上报。
enabled = true

# 链路追踪服务地址。
tracing_service_url = "http://127.0.0.1:18040"

# 采样比例，范围 0 到 1。配置中心管理操作建议全部采样。
sample_rate = 1.0
```

## .env.example

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
CONFIG_CENTER_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
CONFIG_CENTER_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
CONFIG_CENTER_LISTEN_PORT=

# 初始化管理员密钥。只在首次初始化时使用，生产环境必须修改。
CONFIG_CENTER_BOOTSTRAP_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
CONFIG_CENTER_STORAGE_DSN=

# 鉴权服务地址。为空时使用 config.toml 中的 auth.auth_service_url。
CONFIG_CENTER_AUTH_SERVICE_URL=

# 链路追踪服务地址。为空时使用 config.toml 中的 trace.tracing_service_url。
CONFIG_CENTER_TRACING_SERVICE_URL=

# 服务间调用密钥。用于配置中心向其他基础服务发起内部请求。
CONFIG_CENTER_SERVICE_SECRET=change-me
```

## 失败场景

- 存储不可写：服务启动失败或进入只读保护，UI 显示存储异常。
- 发布冲突：同一应用环境被多人同时修改时，要求刷新后重新发布。
- 客户端拉取失败：客户端继续使用本地缓存，配置中心记录错误指标。
- 回滚目标不存在：返回资源不存在错误，并记录审计日志。
- 鉴权服务不可用：管理操作失败，客户端配置拉取可按服务间凭证策略继续。

## MVP 范围

- 应用、环境、配置项管理。
- 发布和回滚。
- 客户端拉取已发布配置。
- 内嵌 UI。
- 审计日志。
- 健康检查和基础指标。
- SQLite 存储，预留 PostgreSQL 接口。

## 后续演进

- 长轮询配置变更通知。
- Go 客户端 SDK。
- JSON Schema 校验。
- 配置差异高亮。
- 发布审批。
- 灰度发布。
- 多实例部署和 PostgreSQL 正式支持。
