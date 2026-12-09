# CozyWeb Status

CozyWeb 的站点监控服务，使用 Uptime Kuma 定期检查站点和服务是否可达，并为配置了通知的监控项发送告警。

[访问站点](https://status.cozyweb.cloud/) · [部署说明](deploy/cozyweb/README.md)

## 快速开始

准备 Docker 后，可以用固定版本的镜像在本地试用。命令将管理界面绑定到本机，并使用单独的 Docker 卷保存试用数据。

```bash
docker run --rm -p 127.0.0.1:3001:3001 \
  -v cozyweb-status-demo:/app/data \
  louislam/uptime-kuma:2.5.9
```

打开 `http://127.0.0.1:3001`，按初始界面创建账号，再添加一个 HTTP(S) 监控项。

## 部署与维护

站点模板使用 Docker Compose，将服务绑定到宿主机回环地址，并把监控配置和历史数据存入 `state/data`。初始化后由接入容器网络的 Caddy 提供 HTTPS。需要公开状态页时，可以在 Uptime Kuma 中单独创建。[Compose 和 Caddy 示例](deploy/cozyweb/README.md)

## 上游与许可

监控应用基于 [Uptime Kuma 2.5.9](https://github.com/louislam/uptime-kuma/releases/tag/2.5.9)。监控类型、通知接入和其他安装方式见上游说明。[上游 README](README.upstream.md) · [MIT 许可证](LICENSE)
