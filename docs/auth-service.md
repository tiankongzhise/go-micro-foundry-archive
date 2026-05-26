# 鉴权服务详细设计

鉴权服务用于统一管理基础服务和业务系统的登录、用户、角色权限、应用凭证和令牌校验。它为网关和各基础服务提供简单可靠的认证授权能力。

## 服务职责

鉴权服务负责：

- 管理管理员用户。
- 管理角色和权限。
- 管理服务应用和服务间凭证。
- 签发和校验 JWT access token。
- 签发和刷新 refresh token。
- 为网关提供令牌校验接口。
- 记录登录、权限变更和凭证操作审计。
- 提供内嵌 UI 管理用户、角色、权限和应用凭证。

鉴权服务不负责：

- 存储业务用户画像。
- 处理复杂组织架构和审批流。
- 替代业务系统的细粒度授权。
- 管理第三方 OAuth 全流程，MVP 只支持本地账号。

## 目标用户

- 管理员：创建用户、分配角色、管理应用凭证。
- 网关服务：校验外部请求令牌。
- 基础服务：校验 UI 和管理 API 的访问权限。
- 业务服务：校验服务间凭证或读取用户身份摘要。

## 核心功能

| 功能 | MVP 要求 | 后续演进 |
| --- | --- | --- |
| 用户管理 | 本地管理员账号 | LDAP/OIDC 接入 |
| 密码登录 | 用户名和密码登录 | MFA |
| 角色权限 | RBAC 权限模型 | 资源级权限 |
| JWT | access token 签发和校验 | 密钥轮换 |
| refresh token | 刷新登录态 | 设备管理 |
| 应用凭证 | 服务间 client_id 和 secret | 凭证过期和自动轮换 |
| 审计 | 登录和权限操作审计 | 风险告警 |

## 数据模型

### user

| 字段 | 含义 |
| --- | --- |
| `user_id` | 用户 ID |
| `username` | 登录名 |
| `display_name` | 展示名 |
| `password_hash` | 密码哈希 |
| `status` | `enabled` 或 `disabled` |
| `last_login_at` | 最近登录时间 |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

### role

| 字段 | 含义 |
| --- | --- |
| `role_id` | 角色 ID |
| `code` | 角色编码 |
| `name` | 角色名称 |
| `description` | 角色说明 |
| `permissions` | 权限编码列表 |
| `status` | `enabled` 或 `disabled` |

### service_app

| 字段 | 含义 |
| --- | --- |
| `app_id` | 应用 ID |
| `client_id` | 服务应用 ID |
| `client_secret_hash` | 服务密钥哈希 |
| `name` | 应用名称 |
| `permissions` | 服务权限 |
| `status` | `enabled` 或 `disabled` |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |

### token_record

| 字段 | 含义 |
| --- | --- |
| `token_id` | 令牌记录 ID |
| `subject_type` | `user` 或 `service` |
| `subject_id` | 用户 ID 或应用 ID |
| `token_type` | `access` 或 `refresh` |
| `expires_at` | 过期时间 |
| `revoked_at` | 吊销时间 |
| `created_at` | 创建时间 |

## 权限编码

权限编码采用 `服务:资源:动作` 或简化的 `服务:能力`：

```text
config:read
config:write
config:publish
registry:read
registry:operate
gateway:read
gateway:publish
auth:admin
trace:read
```

MVP 不做复杂资源实例级权限，先按服务能力授权。

## HTTP API

所有接口只使用 `GET` 和 `POST`。路径只表达资源，动作放在 payload 的 `action` 字段中。

### 登录和令牌

```http
POST /tokens
Content-Type: application/json

{
  "action": "login",
  "username": "admin",
  "password": "******"
}
```

刷新令牌：

```http
POST /tokens
Content-Type: application/json

{
  "action": "refresh",
  "refresh_token": "<refresh_token>"
}
```

校验令牌：

```http
POST /tokens
Content-Type: application/json
X-Service-Name: api-gateway

{
  "action": "verify",
  "access_token": "<access_token>",
  "required_permissions": ["gateway:read"]
}
```

登出或吊销：

```http
POST /tokens
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "logout",
  "refresh_token": "<refresh_token>"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `login` | 用户登录 |
| `refresh` | 刷新 access token |
| `verify` | 校验令牌 |
| `logout` | 登出 |
| `revoke` | 吊销指定令牌 |

### 用户查询

```http
GET /users?keyword=admin&status=enabled&page=1&page_size=20
Authorization: Bearer <access_token>
```

### 用户变更

```http
POST /users
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "create",
  "username": "ops",
  "display_name": "运维管理员",
  "password": "******",
  "role_codes": ["ops_admin"],
  "reason": "新增运维管理员"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建用户 |
| `update` | 修改展示名或角色 |
| `disable` | 停用用户 |
| `enable` | 启用用户 |
| `reset_password` | 重置密码 |
| `delete` | 删除或标记删除用户 |

### 角色查询

```http
GET /roles?keyword=admin&page=1&page_size=20
Authorization: Bearer <access_token>
```

### 角色变更

```http
POST /roles
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "update",
  "role_code": "ops_admin",
  "name": "运维管理员",
  "permissions": ["config:read", "registry:read", "gateway:read"],
  "reason": "补充网关只读权限"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建角色 |
| `update` | 修改角色和权限 |
| `disable` | 停用角色 |
| `enable` | 启用角色 |
| `delete` | 删除角色 |

### 服务应用查询

```http
GET /service-apps?keyword=gateway&page=1&page_size=20
Authorization: Bearer <access_token>
```

### 服务应用变更

```http
POST /service-apps
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "action": "create",
  "name": "网关服务",
  "client_id": "api-gateway",
  "permissions": ["auth:verify", "registry:read", "trace:write"],
  "reason": "创建网关服务凭证"
}
```

支持 action：

| action | 含义 |
| --- | --- |
| `create` | 创建服务应用并生成密钥 |
| `update` | 修改权限或说明 |
| `rotate_secret` | 轮换服务密钥 |
| `disable` | 停用服务应用 |
| `enable` | 启用服务应用 |
| `delete` | 删除服务应用 |

### 健康检查和指标

```http
GET /health
GET /metrics
```

`GET /metrics` 至少返回：

- 用户数量。
- 角色数量。
- 服务应用数量。
- 登录成功次数。
- 登录失败次数。
- token 校验次数。
- token 校验失败次数。
- 密码重置次数。

## JWT 设计

access token 使用 JWT，payload 建议包含：

| 字段 | 含义 |
| --- | --- |
| `sub` | 用户 ID 或服务应用 ID |
| `typ` | `user` 或 `service` |
| `name` | 用户名或服务名 |
| `permissions` | 权限列表 |
| `iat` | 签发时间 |
| `exp` | 过期时间 |
| `jti` | 令牌 ID |

MVP 使用 HMAC 签名，密钥来自 `.env`。生产环境必须使用高强度随机值。

## 内嵌 UI

默认访问路径为 `/ui`。

### 页面规划

| 页面 | 能力 |
| --- | --- |
| 登录页 | 用户名密码登录 |
| 概览 | 展示用户数、角色数、登录失败数、令牌校验量 |
| 用户管理 | 创建、编辑、启用、停用、重置密码 |
| 角色权限 | 创建角色、分配权限、查看权限清单 |
| 服务应用 | 创建服务凭证、轮换密钥、停用应用 |
| 令牌管理 | 查看活跃 refresh token，吊销异常令牌 |
| 监控 | 查看登录、校验、失败趋势 |
| 审计日志 | 查看登录、权限变更和凭证操作 |
| 使用说明 | 说明如何登录、接入网关和管理凭证 |

### 安全提示

UI 不展示完整密钥。服务应用密钥只在创建或轮换后展示一次，管理员需要当场保存到目标服务 `.env`。

## 使用说明

### 管理员部署

1. 创建服务目录，例如 `/opt/micro-infra/auth-service`。
2. 放入二进制文件 `auth-service`。
3. 复制 `config.example.toml` 为 `config.toml`。
4. 复制 `.env.example` 为 `.env`。
5. 修改 JWT 密钥、初始化管理员密钥、存储路径和追踪服务地址。
6. 使用 systemd 启动服务。
7. 打开 `http://服务器地址:18030/ui` 创建或确认初始管理员。

### 创建服务凭证

1. 使用管理员账号登录 UI。
2. 进入服务应用页面。
3. 创建服务应用，例如 `api-gateway`。
4. 分配最小必要权限。
5. 保存生成的密钥到网关服务 `.env`。
6. 在审计日志中确认创建记录。

### 网关校验令牌

1. 网关收到外部请求后提取 `Authorization`。
2. 网关调用 `POST /tokens`，payload 中使用 `action: "verify"`。
3. 鉴权服务返回用户身份和权限摘要。
4. 网关判断是否满足路由权限要求。
5. 网关将身份摘要传给后端业务服务。

## 权限要求

| 权限 | 能力 |
| --- | --- |
| `auth:read` | 查看用户、角色、应用和令牌 |
| `auth:user` | 管理用户 |
| `auth:role` | 管理角色和权限 |
| `auth:app` | 管理服务应用 |
| `auth:token` | 吊销令牌 |
| `auth:admin` | 鉴权服务最高管理权限 |

## 监控和排障

### 关键指标

- `auth_login_success_total`：登录成功次数。
- `auth_login_failed_total`：登录失败次数。
- `auth_token_verify_total`：令牌校验次数。
- `auth_token_verify_failed_total`：令牌校验失败次数。
- `auth_users_total`：用户数量。
- `auth_service_apps_total`：服务应用数量。
- `auth_password_reset_total`：密码重置次数。

### 常见问题

| 问题 | 排查方式 |
| --- | --- |
| 用户无法登录 | 检查用户状态、密码、系统时间和登录失败日志 |
| 网关校验失败 | 检查 JWT 密钥、鉴权服务地址、服务凭证权限 |
| 权限变更不生效 | 检查网关 token 校验缓存时间 |
| 服务密钥泄露 | 立即轮换密钥，并检查审计日志 |
| token 频繁过期 | 检查 access token 有效期和客户端刷新逻辑 |

## config.example.toml

```toml
[config]
# 配置文件版本。服务升级时用于判断是否需要提示新增配置项。
version = 1

[server]
# HTTP 监听地址。默认监听所有网卡。
listen_addr = "0.0.0.0"

# HTTP 监听端口。鉴权服务推荐使用 18030。
listen_port = 18030

# 请求读取超时时间，单位秒。
read_timeout_seconds = 10

# 请求写入超时时间，单位秒。
write_timeout_seconds = 10

# 请求体最大字节数。登录和管理请求通常较小。
max_body_bytes = 1048576

[ui]
# 是否启用内嵌管理 UI。鉴权服务通常需要启用。
enabled = true

# UI 访问路径。
path = "/ui"

[storage]
# 存储类型。MVP 使用 "sqlite"，后续可切换为 "postgres"。
type = "sqlite"

# 存储连接串。保存用户、角色、应用、令牌和审计记录。
dsn = "./data/auth-service.db"

# 最大空闲连接数。SQLite 建议保持较小值。
max_idle_conns = 2

# 最大打开连接数。登录和校验量较大时可适当调大。
max_open_conns = 20

[auth]
# access token 有效期，单位分钟。过短会频繁刷新，过长会增加泄露风险。
access_token_ttl_minutes = 30

# refresh token 有效期，单位小时。用于维持 UI 登录态。
refresh_token_ttl_hours = 168

# 密码哈希成本。数值越大越安全，但登录耗时越高。
password_hash_cost = 12

# 连续登录失败锁定阈值。达到后临时锁定账号。
login_failed_lock_threshold = 5

# 登录失败锁定分钟数。
login_failed_lock_minutes = 15

[security]
# 是否允许使用初始化管理员密钥创建首个管理员。初始化后建议关闭。
enable_bootstrap_admin = true

# 是否要求生产环境拒绝默认密钥。生产环境必须为 true。
reject_default_secret = true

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

# 采样比例，范围 0 到 1。鉴权失败和管理操作建议全部采样。
sample_rate = 1.0
```

## .env.example

```dotenv
# 运行模式。可选值为 dev、test、prod；生产环境填写 prod。
AUTH_SERVICE_MODE=prod

# 服务监听地址。为空时使用 config.toml 中的 server.listen_addr。
AUTH_SERVICE_LISTEN_ADDR=

# 服务监听端口。为空时使用 config.toml 中的 server.listen_port。
AUTH_SERVICE_LISTEN_PORT=

# 初始化管理员密钥。只在首次初始化时使用，生产环境必须修改。
AUTH_SERVICE_BOOTSTRAP_SECRET=change-me

# JWT 签名密钥。必须使用高强度随机值，不能使用示例值。
AUTH_SERVICE_JWT_SECRET=change-me

# 服务间调用密钥。用于基础服务调用鉴权服务。
AUTH_SERVICE_SERVICE_SECRET=change-me

# 存储连接串。为空时使用 config.toml 中的 storage.dsn。
AUTH_SERVICE_STORAGE_DSN=

# 链路追踪服务地址。为空时使用 config.toml 中的 trace.tracing_service_url。
AUTH_SERVICE_TRACING_SERVICE_URL=
```

## 失败场景

- 密码错误：记录失败次数，超过阈值临时锁定。
- 用户停用：拒绝登录和刷新令牌。
- 角色停用：令牌校验时不再授予该角色权限。
- JWT 密钥错误：网关校验失败，需要同步配置。
- refresh token 被吊销：要求重新登录。
- 服务凭证泄露：轮换密钥并停用旧凭证。

## MVP 范围

- 本地用户和密码登录。
- RBAC 角色权限。
- JWT access token。
- refresh token。
- 服务应用凭证。
- token 校验接口。
- 内嵌 UI。
- 审计日志和基础指标。

## 后续演进

- OIDC 或 LDAP 接入。
- 密钥轮换和多签名密钥。
- MFA。
- 资源级权限。
- 登录风险告警。
- 多实例共享会话。
- PostgreSQL 正式支持。
