# CozyWeb Status

CozyWeb 的站点监控服务，使用 Uptime Kuma 定期检查站点和服务是否可达，并为配置了通知的监控项发送告警。

[访问站点](https://status.cozyweb.cloud/) · [部署说明](deploy/cozyweb/README.md)

## 功能

- 定期检查 HTTP(S)、TCP、Ping 等监控项，记录可用性与响应时间
- 监控项可配置通知渠道，异常时发送告警
- 可按需创建公开状态页
- 监控配置与历史数据保存在 SQLite，存放在 `state/data`

## 快速开始

准备 Docker 后，可以用固定版本的镜像在本地试用。命令将管理界面绑定到本机，并使用单独的 Docker 卷保存试用数据。

```bash
docker run --rm -p 127.0.0.1:3001:3001 \
  -v cozyweb-status-demo:/app/data \
  louislam/uptime-kuma:2.5.9
```

打开 `http://127.0.0.1:3001`，按初始界面创建账号，再添加一个 HTTP(S) 监控项。

## 部署与维护

站点模板使用 Docker Compose，将服务绑定到宿主机回环地址，并把监控配置和历史数据存入 `state/data`。初始化后由接入 `uptime-kuma_default` 网络的 Caddy 提供 HTTPS。

```sh
cd deploy/cozyweb
mkdir -p state/data
docker compose config --quiet
docker compose up -d
```

需要公开状态页时，可以在 Uptime Kuma 中单独创建。[Compose 和 Caddy 示例](deploy/cozyweb/README.md)

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `COZYWEB_STATE_DIR` | `./state` | 数据目录的宿主机根路径 |
| 宿主机端口 | `127.0.0.1:3001` | 管理界面监听地址 |
| 容器内存上限 | `384m` | Compose 中的 `mem_limit` |

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `deploy/cozyweb/` | Compose、Caddy 示例与部署说明 |
| 其余目录 | Uptime Kuma 2.5.9 上游源码、数据库迁移与前端资源 |

## 上游与许可

监控应用基于 [Uptime Kuma 2.5.9](https://github.com/louislam/uptime-kuma/releases/tag/2.5.9)。监控类型、通知接入和其他安装方式见上游说明。[上游 README](README.upstream.md) · 本项目沿用 MIT 许可证，见 [LICENSE](LICENSE)。
