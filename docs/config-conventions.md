# 配置文件规范

本文定义所有基础服务的配置文件规范。目标是让服务既能保持低部署压力，又能让新成员通过注释理解每个配置项的用途、默认值和风险。

## 配置文件组成

每个服务至少提供两个样例文件：

```text
config.example.toml
.env.example
```

实际部署时推荐复制为：

```text
config.toml
.env
```

职责划分：

| 文件 | 职责 | 是否提交真实值 |
| --- | --- | --- |
| `config.example.toml` | 展示结构化配置、默认值和逐项中文注释 | 是，只提交样例值 |
| `.env.example` | 展示环境变量、敏感项、部署差异项和逐项中文注释 | 是，只提交样例值 |
| `config.toml` | 运行时真实配置 | 不提交 |
| `.env` | 运行时环境变量和敏感覆盖项 | 不提交 |

## 配置加载顺序

服务启动时按以下顺序加载配置：

1. 程序内默认值。
2. `config.toml`。
3. `.env`。
4. 操作系统真实环境变量。
5. 命令行参数。

后加载的配置覆盖先加载的配置。

命令行参数只保留少量启动入口，例如：

```text
-config ./config.toml
-env ./.env
-mode prod
```

不要把大量业务配置设计成命令行参数。

## TOML 命名规范

TOML 使用小写英文和下划线：

```toml
[server]
listen_addr = "0.0.0.0"
listen_port = 18010

[storage]
type = "sqlite"
```

规则：

- 表名使用业务领域名，例如 `[server]`、`[storage]`、`[auth]`。
- 字段名使用小写下划线。
- 时间间隔字段带单位后缀，例如 `read_timeout_seconds`。
- 容量字段带单位后缀，例如 `max_body_bytes`。
- 布尔字段使用肯定语义，例如 `enable_audit`。

## .env 命名规范

`.env` 使用大写英文和下划线，并带服务名前缀：

```dotenv
CONFIG_CENTER_LISTEN_PORT=18010
CONFIG_CENTER_STORAGE_DSN=./data/config-center.db
```

规则：

- 环境变量名必须有服务前缀。
- 敏感配置只允许出现在 `.env` 或真实环境变量中。
- `.env.example` 中只能放示例值，不能放真实密钥。
- `.env` 的值覆盖 TOML 中同名逻辑配置。

## 注释要求

所有配置项都必须有中文注释，注释需要说明：

- 配置项用途。
- 默认值含义。
- 可选值。
- 生产环境建议。
- 修改风险。

推荐格式：

```toml
[server]
# HTTP 监听地址。默认监听所有网卡；生产环境如只允许本机代理访问，可改为 "127.0.0.1"。
listen_addr = "0.0.0.0"

# HTTP 监听端口。需要与 systemd、网关或防火墙配置保持一致。
listen_port = 18010
```

`.env.example` 也必须逐项注释：

```dotenv
# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
CONFIG_CENTER_LISTEN_PORT=

# 数据库连接串。生产环境可填写 PostgreSQL DSN；为空时使用 config.toml 中的 storage.dsn。
CONFIG_CENTER_STORAGE_DSN=
```

## 通用 TOML 模板

所有服务的 `config.example.toml` 至少包含以下配置段：

```toml
[server]
# HTTP 监听地址。默认监听所有网卡；如只允许本机访问，可改为 "127.0.0.1"。
listen_addr = "0.0.0.0"

# HTTP 监听端口。每个基础服务应使用独立端口，避免冲突。
listen_port = 18000

# 单个请求读取超时时间，单位秒。过小可能导致大请求失败，过大可能拖慢连接释放。
read_timeout_seconds = 10

# 单个请求写入超时时间，单位秒。过小可能导致慢客户端失败。
write_timeout_seconds = 10

# 请求体最大字节数。用于限制异常大请求，避免内存被打满。
max_body_bytes = 1048576

[ui]
# 是否启用内嵌管理 UI。生产环境建议启用，但必须配合鉴权。
enabled = true

# UI 访问路径。默认 "/ui"，路径只用于页面入口，不承载业务动作。
path = "/ui"

[auth]
# 是否要求访问管理 API 和 UI 时进行鉴权。生产环境必须为 true。
required = true

# 鉴权服务地址。用于校验用户令牌和服务间凭证。
auth_service_url = "http://127.0.0.1:18030"

[storage]
# 存储类型。MVP 可使用 "sqlite"，后续可切换为 "postgres"。
type = "sqlite"

# 存储连接串。SQLite 填写本地文件路径，PostgreSQL 填写 DSN。
dsn = "./data/service.db"

# 数据库连接最大空闲数。SQLite 通常保持较小值，PostgreSQL 可按并发调整。
max_idle_conns = 2

# 数据库连接最大打开数。过大可能压垮数据库，过小可能限制吞吐。
max_open_conns = 10

[log]
# 日志级别。可选值为 "debug"、"info"、"warn"、"error"。
level = "info"

# 日志文件路径。为空时输出到标准输出，适合 systemd 接管。
file = ""

# 是否启用 JSON 日志。生产环境建议为 true，方便采集和检索。
json = true

[trace]
# 是否启用链路追踪上报。关闭后仍应在日志中保留 trace_id。
enabled = true

# 链路追踪服务地址。
tracing_service_url = "http://127.0.0.1:18040"

# 采样比例，范围 0 到 1。1 表示全部采样，0.1 表示约 10% 采样。
sample_rate = 1.0
```

## 通用 .env 模板

所有服务的 `.env.example` 至少包含以下类别：

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
SERVICE_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
SERVICE_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
SERVICE_LISTEN_PORT=

# 管理员初始密码或初始化令牌。只在首次初始化时使用，生产环境必须修改。
SERVICE_BOOTSTRAP_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
SERVICE_STORAGE_DSN=

# JWT 或服务间调用密钥。必须使用高强度随机值，不能提交真实值。
SERVICE_TOKEN_SECRET=change-me

# 鉴权服务地址。为空时使用 config.toml 中的 auth.auth_service_url。
SERVICE_AUTH_SERVICE_URL=

# 链路追踪服务地址。为空时使用 config.toml 中的 trace.tracing_service_url。
SERVICE_TRACING_SERVICE_URL=
```

具体服务应将 `SERVICE_` 替换为自己的前缀，例如 `CONFIG_CENTER_`、`API_GATEWAY_`。

## 敏感配置处理

敏感配置包括：

- 管理员初始化密钥。
- JWT 签名密钥。
- 服务间调用密钥。
- 数据库密码。
- 第三方系统凭证。

要求：

- 不写入 `config.example.toml`。
- 不提交真实 `.env`。
- `.env.example` 使用 `change-me` 或空值。
- UI 展示时必须脱敏。
- 日志中禁止输出完整值。

## 配置热更新

MVP 不要求所有配置都支持热更新。每个配置项需要标注生效方式：

| 生效方式 | 含义 |
| --- | --- |
| 启动时生效 | 修改后必须重启服务 |
| 动态生效 | 修改后服务自动加载 |
| 手动刷新 | 修改后通过 UI 或 API 触发刷新 |

服务文档必须说明哪些配置可以热更新，哪些必须重启。

## 配置校验

服务启动时必须校验关键配置：

- 端口范围是否合法。
- 存储类型是否支持。
- 存储路径或 DSN 是否可访问。
- 鉴权和追踪地址格式是否正确。
- 生产环境是否仍使用 `change-me`。
- 必填敏感项是否为空。

校验失败时服务应清晰报错并退出，避免带着错误配置运行。

## 版本和兼容

TOML 中建议增加配置版本：

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要迁移或提示缺失配置项。
version = 1
```

升级服务时：

- 新增配置项必须提供默认值。
- 删除配置项要在文档中说明替代方式。
- 不兼容变更必须写入版本路线图。

## 服务文档中的配置要求

每个服务文档必须提供：

- `config.example.toml` 完整样例。
- `.env.example` 完整样例。
- 每个配置项的中文注释。
- 配置加载顺序。
- 必填项说明。
- 生产环境建议。
- 常见配置错误和排查方式。
