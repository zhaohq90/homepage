# Homepage 服务升级记录

- 升级日期：2026-11-23
- 升级时间：19:47:45 ～ 19:47:56（UTC+08:00）
- 服务：`homepage`（服务仪表盘）
- 版本：`v2.7.0` → `v2.8.0`
- 升级范围：仅 `homepage` 容器，其他容器和宿主机进程未操作

## 1. 升级目标

将 Homepage 从 `v2.7.0` 升级到最新稳定版 `v2.8.0`，保持现有配置、端口、挂载和 Docker 集成不变。

## 2. 升级前状态

| 项目 | 值 |
|---|---|
| 容器名 | `homepage` |
| 容器状态 | `Up 3 days (healthy)` |
| 本地镜像标签 | `homepage:local` |
| 实际镜像版本 | `v2.7.0` |
| 旧镜像 ID | `sha256:0193309878fc07a9016fc8bb36a54206bc1b1d17226049d7e0250bceef2d4078` |
| 端口 | `0.0.0.0:3000 -> 3000/tcp` |
| 配置挂载 | `/data/homepage/homepage/config -> /app/config` |
| Docker Socket | `/var/run/docker.sock -> /var/run/docker.sock`（只读） |
| 环境变量 | `HOMEPAGE_ALLOWED_HOSTS=*` |
| 重启策略 | `unless-stopped` |

## 3. 变更内容

### 3.1 镜像

| 项目 | 值 |
|---|---|
| 新镜像 | `ghcr.io/gethomepage/homepage:v2.8.0` |
| 发布日期 | 2026-11-11 |
| Manifest digest | `sha256:019d8f063a7299e7c1c51ee4a70b692291809af3244894fbec2c2ac7d1f71b18` |
| 新镜像 ID | `sha256:56c16c259809759e9fe5a20fa37f1ce1e093a4fa0fb55fe455b4bc0d3173f7ab` |

本地标签调整：

```text
homepage:local        -> 新镜像 56c16c259809（v2.8.0）
homepage:local-v2.7.0 -> 旧镜像 0193309878fc（保留用于回滚）
```

### 3.2 容器

| 项目 | 值 |
|---|---|
| 新容器 ID | `b6126333a2893b621c0d73858b7ecd28b77aec6eaa1fc513e226c172bd6b0565` |
| 启动时间 | 2026-11-23T19:47:50+08:00 |
| 健康状态 | `healthy` |
| 端口 / 挂载 / 环境变量 / 重启策略 | 与升级前一致 |

### 3.3 配置文件

配置文件未修改。

### 3.4 备份

| 项目 | 路径 |
|---|---|
| 配置备份 | `/root/homepage-config-backup-2026-11-23.tar.gz`（4.8 KB） |
| 旧镜像回滚标签 | `homepage:local-v2.7.0` |

## 4. 执行步骤

```bash
# 1. 备份配置
tar czf /root/homepage-config-backup-2026-11-23.tar.gz -C /data/homepage homepage/config

# 2. 保留旧镜像回滚标签
docker tag homepage:local homepage:local-v2.7.0

# 3. 拉取并校验新镜像
docker pull ghcr.io/gethomepage/homepage:v2.8.0
docker image inspect ghcr.io/gethomepage/homepage:v2.8.0 \
  --format '{{index .Config.Labels "org.opencontainers.image.version"}}'
# 输出：v2.8.0

# 4. 切换本地标签并仅重建 homepage 容器
docker tag ghcr.io/gethomepage/homepage:v2.8.0 homepage:local
/data/homepage/homepage/run.sh restart
```

## 5. 验证结果

| 检查项 | 结果 |
|---|---|
| 容器状态 | `Up (healthy)` |
| 镜像版本标签 | `v2.8.0` |
| `GET /api/healthcheck` | `200` |
| `GET /` | `200`，HTML 68,908 字节 |
| `GET /api/services` | `200` |
| `GET /api/bookmarks` | `200` |
| `GET /api/widgets` | `200` |
| `GET /api/hash` | `200` |
| `GET /api/docker/statuses?server=my-docker` | `200`，4 个容器状态正常 |
| `https://home.akali.xyz/` | `401`，Caddy Basic Auth 正常 |
| 其他容器（alist / caddy / flatnotes 等） | 均未重启，状态不变 |

容器日志仅包含正常的启动信息，未出现错误。

## 6. 回滚方案

```bash
docker tag homepage:local-v2.7.0 homepage:local
/data/homepage/homepage/run.sh restart
```

如配置也需要恢复：

```bash
tar xzf /root/homepage-config-backup-2026-11-23.tar.gz -C /data/homepage
```

## 7. 说明

- v2.8.0 发布说明中无破坏性变更，本次未修改任何配置项。
- `run.sh rebuild` 会从旧源码构建并覆盖 `homepage:local` 标签，当前部署不使用源码构建，请避免执行 `build` / `rebuild`。
- `3000` 端口仍发布在 `0.0.0.0` 且 `HOMEPAGE_ALLOWED_HOSTS=*`，暴露面与升级前相同。
