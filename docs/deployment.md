# 部署与运维规划

本文定义五个基础服务的推荐部署方式、目录结构、配置加载、systemd 管理、备份恢复和升级流程。目标是让小团队用最低的部署复杂度获得稳定可维护的基础设施。

## 部署原则

- 默认单机多进程部署。
- 每个服务一个 Go 二进制。
- 每个服务独立配置、独立数据目录、独立日志。
- 使用 systemd 管理进程生命周期。
- 配置使用 `TOML + .env`。
- UI 由服务二进制内嵌提供，不单独部署前端。
- 首版不强制 Docker 和 Kubernetes。

## 推荐端口

| 服务 | 默认端口 | UI | 健康检查 |
| --- | --- | --- | --- |
| 配置中心 | `18010` | `http://host:18010/ui` | `GET /health` |
| 服务注册发现 | `18020` | `http://host:18020/ui` | `GET /health` |
| 鉴权服务 | `18030` | `http://host:18030/ui` | `GET /health` |
| 链路追踪服务 | `18040` | `http://host:18040/ui` | `GET /health` |
| 网关服务 | `18080` | `http://host:18080/ui` | `GET /health` |

推荐启动顺序：

1. 链路追踪服务。
2. 鉴权服务。
3. 配置中心。
4. 服务注册发现。
5. 网关服务。
6. 业务服务。

## 目录规划

推荐部署在 `/opt/micro-infra`：

```text
/opt/micro-infra/
├── config-center/
│   ├── config-center
│   ├── config.toml
│   ├── .env
│   ├── data/
│   └── logs/
├── service-registry/
├── auth-service/
├── tracing-service/
└── api-gateway/
```

每个服务目录约定：

| 路径 | 用途 |
| --- | --- |
| 服务二进制 | 主程序 |
| `config.toml` | 结构化配置 |
| `.env` | 环境变量和敏感项 |
| `data/` | SQLite 或本地数据文件 |
| `logs/` | 日志文件，可为空并交给 systemd |
| `backup/` | 手动备份目录，可选 |

## 构建方式

推荐 Go 构建命令：

```bash
go build -trimpath -ldflags "-s -w" -o bin/config-center ./cmd/config-center
```

每个服务建议注入版本信息：

```bash
go build -trimpath \
  -ldflags "-s -w -X main.version=0.1.0 -X main.commit=$(git rev-parse --short HEAD) -X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o bin/config-center ./cmd/config-center
```

Windows 或 CI 环境可用等价命令生成版本信息。

## 配置加载

每个服务按以下顺序加载：

1. 程序默认值。
2. `config.toml`。
3. `.env`。
4. 系统环境变量。
5. 命令行参数。

示例启动：

```bash
./config-center -config ./config.toml -env ./.env -mode prod
```

要求：

- `config.example.toml` 和 `.env.example` 必须逐项中文注释。
- 真实 `config.toml` 和 `.env` 不提交到代码仓库。
- 生产环境不得使用 `change-me`。
- 服务启动时必须校验关键配置。

## systemd 服务

配置中心示例：

```ini
[Unit]
Description=Micro Infra Config Center
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/micro-infra/config-center
ExecStart=/opt/micro-infra/config-center/config-center -config /opt/micro-infra/config-center/config.toml -env /opt/micro-infra/config-center/.env -mode prod
Restart=always
RestartSec=5
User=microinfra
Group=microinfra
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

其他服务替换路径和二进制名称即可。

常用命令：

```bash
systemctl daemon-reload
systemctl enable config-center
systemctl start config-center
systemctl status config-center
journalctl -u config-center -f
```

## 首次初始化流程

1. 创建运行用户：

```bash
useradd --system --create-home --shell /usr/sbin/nologin microinfra
```

2. 创建目录：

```bash
mkdir -p /opt/micro-infra/{config-center,service-registry,auth-service,tracing-service,api-gateway}
```

3. 放入二进制、`config.toml` 和 `.env`。
4. 修改目录权限：

```bash
chown -R microinfra:microinfra /opt/micro-infra
```

5. 启动链路追踪和鉴权服务。
6. 使用鉴权 UI 初始化管理员和服务应用凭证。
7. 将服务凭证写入其他服务 `.env`。
8. 启动配置中心、注册发现和网关。
9. 打开每个服务 `/ui` 检查健康状态。

## 服务间地址

推荐在单机部署时使用本机地址：

```text
http://127.0.0.1:18020
http://127.0.0.1:18030
http://127.0.0.1:18040
```

如果基础服务分布在多台机器，需要：

- 配置防火墙只允许可信机器访问管理端口。
- 确保时间同步。
- 使用强服务间凭证。
- 后续可增加 HTTPS 或内网反向代理。

## 日志策略

MVP 推荐输出到标准输出，由 systemd 接管：

```bash
journalctl -u api-gateway -f
```

如需文件日志：

- 在 TOML 中设置日志文件路径。
- 配置 logrotate。
- 避免日志文件无限增长。
- 日志中必须包含 `request_id` 和 `trace_id`。

## 备份策略

需要备份：

- 每个服务的 `config.toml`。
- 每个服务的 `.env`，需加密保存。
- 每个服务的 `data/`。
- systemd unit 文件。

SQLite 示例备份：

```bash
systemctl stop config-center
cp /opt/micro-infra/config-center/data/config-center.db /backup/config-center/config-center-$(date +%F).db
systemctl start config-center
```

如果使用 PostgreSQL：

```bash
pg_dump "$CONFIG_CENTER_STORAGE_DSN" > /backup/config-center/config-center-$(date +%F).sql
```

建议：

- 生产环境每天至少备份一次。
- `.env` 备份必须加密。
- 定期演练恢复。
- 重要发布前手动备份配置中心和网关数据。

## 恢复流程

1. 停止目标服务。
2. 备份当前故障数据，避免二次破坏。
3. 恢复目标时间点的 `config.toml`、`.env` 和数据文件。
4. 检查文件权限。
5. 启动服务。
6. 访问 `GET /health`。
7. 打开 `/ui` 检查资源数量和最近审计记录。
8. 对外服务恢复后记录恢复过程。

## 升级流程

单服务升级：

1. 阅读版本路线图和变更说明。
2. 备份服务二进制、配置和数据。
3. 上传新二进制到临时路径。
4. 执行新版本配置检查命令，后续实现中应提供类似 `-check-config`。
5. 停止服务。
6. 替换二进制。
7. 启动服务。
8. 检查 `GET /health`、`GET /metrics` 和 UI。
9. 如失败，回滚旧二进制和数据备份。

推荐升级顺序：

1. 链路追踪服务。
2. 鉴权服务。
3. 配置中心。
4. 服务注册发现。
5. 网关服务。

## 健康检查

每个服务都必须提供：

```http
GET /health
```

健康检查至少包含：

- 服务状态。
- 版本。
- 运行时长。
- 存储状态。
- 依赖服务状态摘要。

systemd 可结合外部脚本做简单探活。MVP 不强制自动重启健康失败的服务，只依赖进程退出自动重启。

## 监控检查清单

每日或发布后检查：

- 五个服务进程是否运行。
- `/health` 是否为 `up`。
- `/metrics` 错误数是否异常增长。
- 网关 5xx 是否升高。
- 注册发现异常实例是否增加。
- 配置中心是否有异常发布或回滚。
- 鉴权服务登录失败是否异常。
- 链路追踪存储是否接近阈值。

## 安全建议

- UI 必须开启鉴权。
- `.env` 权限限制为运行用户可读。
- 生产环境禁止默认密钥。
- 管理端口不直接暴露公网。
- 定期轮换服务间凭证。
- 删除、回滚、停用等危险操作必须填写原因并记录审计。
- 备份中的 `.env` 必须加密保存。

## 故障处理

### 鉴权服务故障

- 已登录 UI 可能无法刷新令牌。
- 网关令牌校验可能失败。
- 可短时间使用网关缓存的校验结果。
- 优先恢复鉴权服务。

### 注册发现故障

- 网关短时间使用本地服务发现缓存。
- 新实例注册和实例状态变化不可用。
- 优先检查存储和进程状态。

### 配置中心故障

- 业务服务继续使用本地缓存配置。
- 新配置发布不可用。
- 优先恢复数据文件和服务进程。

### 链路追踪故障

- 不应影响业务主流程。
- 服务本地记录 Span 写入失败日志。
- 恢复后继续接收新 Span，MVP 不要求补偿历史 Span。

### 网关故障

- 外部流量受影响最大。
- 优先查看进程状态、端口监听、路由配置和上游状态。
- 必要时回滚最近路由发布。

## 后续部署演进

- 提供 Docker Compose 模板。
- 支持 PostgreSQL 统一存储。
- 增加 HTTPS 配置。
- 支持多实例部署。
- 增加轻量命令行工具。
- 支持自动配置检查和迁移命令。
