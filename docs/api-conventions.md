# 接口与协议约定

本文定义所有基础服务必须遵守的 HTTP API 规范。目标是让小团队在不引入复杂协议栈的情况下，获得一致、易调试、易接入的服务接口。

## 基本原则

- 只使用 HTTP `GET` 和 `POST` 方法。
- `GET` 只用于读取数据，不产生业务状态变更。
- `POST` 用于所有状态变更，包括创建、修改、删除、发布、回滚、启用、停用、登录、刷新令牌和校验令牌。
- URL 路径只表达资源，不表达动作。
- 动作统一放在 JSON payload 的 `action` 字段中。
- 对外响应格式统一，方便 UI、SDK 和脚本调用。

## 方法约束

| 方法 | 用途 | 是否允许状态变更 | 示例 |
| --- | --- | --- | --- |
| `GET` | 查询、列表、详情、健康检查、指标读取 | 否 | `GET /configs?app=order&env=prod` |
| `POST` | 创建、修改、删除、发布、回滚、启停、登录 | 是 | `POST /configs` |

除 `GET` 和 `POST` 之外的其他 HTTP 方法不进入业务 API 设计。如需兼容浏览器预检请求，由服务框架内部处理，不作为业务 API 设计的一部分。

## 路径命名

路径应当只表示资源集合或资源视图：

```text
/configs
/services
/routes
/users
/tokens
/traces
/spans
/health
/metrics
```

不要在路径中追加删除、更新、启用、停用、发布、回滚、刷新、校验、登录、注册、心跳、清理等动作词。

对应设计应改为：

```text
POST /configs
POST /routes
POST /tokens
```

并在 payload 中表达动作。

## 查询接口

查询接口使用 `GET`，筛选、分页和排序放在 query 中。

示例：

```http
GET /configs?app=order&env=prod&page=1&page_size=20
Authorization: Bearer <access_token>
X-Request-Id: req_202605260001
X-Trace-Id: trace_202605260001
```

查询参数约定：

| 参数 | 用途 | 示例 |
| --- | --- | --- |
| `page` | 页码，从 1 开始 | `page=1` |
| `page_size` | 每页数量，默认 20，最大 200 | `page_size=20` |
| `keyword` | 模糊搜索关键字 | `keyword=order` |
| `sort` | 排序字段 | `sort=created_at` |
| `order` | 排序方向 | `order=desc` |

复杂查询如果 query 难以表达，可以使用 `POST`，并将 `action` 设置为 `query`。此类接口必须在文档中说明原因。

## 变更接口

变更接口使用 `POST`。payload 必须包含 `action`，资源标识、变更内容和操作原因都放在 JSON body 中。

创建示例：

```http
POST /configs
Content-Type: application/json
Authorization: Bearer <access_token>
X-Request-Id: req_202605260002
X-Trace-Id: trace_202605260002

{
  "action": "create",
  "app": "order",
  "env": "prod",
  "key": "server.timeout_ms",
  "value": "3000",
  "description": "订单服务请求超时时间"
}
```

更新示例：

```http
POST /configs
Content-Type: application/json

{
  "action": "update",
  "config_id": "cfg_001",
  "value": "5000",
  "reason": "支付渠道响应变慢，临时增加超时时间"
}
```

删除示例：

```http
POST /configs
Content-Type: application/json

{
  "action": "delete",
  "config_id": "cfg_001",
  "reason": "配置项已经迁移到新命名"
}
```

发布示例：

```http
POST /configs
Content-Type: application/json

{
  "action": "publish",
  "app": "order",
  "env": "prod",
  "version": 12,
  "reason": "发布订单服务生产配置"
}
```

## Action 命名

`action` 使用小写英文动词，多个单词使用下划线。

常用动作：

| action | 含义 |
| --- | --- |
| `create` | 创建资源 |
| `update` | 更新资源 |
| `delete` | 删除或标记删除资源 |
| `publish` | 发布版本或规则 |
| `rollback` | 回滚到历史版本 |
| `enable` | 启用资源 |
| `disable` | 停用资源 |
| `login` | 登录 |
| `logout` | 登出 |
| `refresh` | 刷新令牌 |
| `verify` | 校验令牌或凭证 |
| `heartbeat` | 上报心跳 |
| `register` | 注册实例 |
| `query` | 复杂查询 |
| `ack` | 确认事件或告警 |

同一资源下的 action 必须在该服务文档中列出，不允许前端或调用方自行发明。

## 请求头

| Header | 是否必需 | 用途 |
| --- | --- | --- |
| `Authorization` | 管理接口必需 | Bearer Token 或服务间凭证 |
| `X-Request-Id` | 推荐 | 单次请求标识，用于日志排查 |
| `X-Trace-Id` | 推荐 | 链路追踪标识，跨服务传递 |
| `Content-Type` | POST 必需 | 固定为 `application/json` |
| `X-Service-Name` | 服务间调用推荐 | 调用方服务名 |

如果请求未携带 `X-Request-Id` 或 `X-Trace-Id`，入口服务应自动生成并在响应头中返回。

## 响应格式

成功响应：

```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "id": "cfg_001"
  },
  "request_id": "req_202605260002",
  "trace_id": "trace_202605260002"
}
```

分页响应：

```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "items": [],
    "page": 1,
    "page_size": 20,
    "total": 0
  },
  "request_id": "req_202605260003",
  "trace_id": "trace_202605260003"
}
```

错误响应：

```json
{
  "code": "AUTH_TOKEN_EXPIRED",
  "message": "登录已过期，请重新登录",
  "data": null,
  "request_id": "req_202605260004",
  "trace_id": "trace_202605260004"
}
```

## 错误码规范

错误码使用大写英文和下划线，按领域前缀分组：

| 前缀 | 领域 |
| --- | --- |
| `COMMON_` | 通用错误 |
| `AUTH_` | 鉴权服务错误 |
| `CONFIG_` | 配置中心错误 |
| `REGISTRY_` | 注册发现错误 |
| `GATEWAY_` | 网关错误 |
| `TRACE_` | 链路追踪错误 |

通用错误码：

| code | 含义 |
| --- | --- |
| `OK` | 成功 |
| `COMMON_BAD_REQUEST` | 请求格式错误 |
| `COMMON_UNAUTHORIZED` | 未认证 |
| `COMMON_FORBIDDEN` | 无权限 |
| `COMMON_NOT_FOUND` | 资源不存在 |
| `COMMON_CONFLICT` | 资源状态冲突 |
| `COMMON_TOO_MANY_REQUESTS` | 请求过多 |
| `COMMON_INTERNAL_ERROR` | 服务内部错误 |

## 幂等性

变更接口应尽量支持幂等：

- 创建资源时可由客户端传入业务唯一键。
- 删除资源多次执行时，已经删除可以返回成功并标记当前状态。
- 发布和回滚必须基于明确版本号，避免重复操作造成不一致。
- 重要操作建议传入 `request_id` 或业务幂等键。

## 权限与审计

所有管理类 `POST` 接口都要记录审计日志：

| 字段 | 含义 |
| --- | --- |
| `audit_id` | 审计记录 ID |
| `operator_id` | 操作者 ID |
| `operator_name` | 操作者名称 |
| `resource_type` | 资源类型 |
| `resource_id` | 资源 ID |
| `action` | 操作动作 |
| `before` | 操作前摘要 |
| `after` | 操作后摘要 |
| `reason` | 操作原因 |
| `result` | 成功或失败 |
| `created_at` | 操作时间 |

## 健康检查和指标

所有服务必须提供：

```http
GET /health
GET /metrics
```

`GET /health` 返回服务整体状态：

```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "status": "up",
    "service": "config-center",
    "version": "0.1.0",
    "uptime_seconds": 3600,
    "storage": "up"
  },
  "request_id": "req_202605260005",
  "trace_id": "trace_202605260005"
}
```

`GET /metrics` MVP 可以返回 JSON，后续可兼容 Prometheus 文本格式：

```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "requests_total": 1024,
    "requests_error_total": 12,
    "p95_latency_ms": 38,
    "storage_errors_total": 0
  },
  "request_id": "req_202605260006",
  "trace_id": "trace_202605260006"
}
```

## UI 调用 API 约定

内嵌 UI 只调用当前服务自己的 API。跨服务展示数据时，由后端服务端完成内部调用，再向 UI 返回聚合结果。

这样可以避免浏览器暴露内部服务地址，也能统一处理鉴权、审计和 Trace。

## 文档检查要求

编写或审查服务文档时必须检查：

- 是否只出现 `GET` 和 `POST` 业务接口。
- 路径是否只表达资源，没有动作型路径。
- 所有状态变更是否通过 payload 的 `action` 表达。
- 是否说明请求头、响应格式、错误码和审计要求。
- 是否给出 UI 会调用的关键 API。
