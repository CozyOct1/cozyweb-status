# CozyWeb Status

CozyWeb 的站点监控服务，使用 Uptime Kuma 定期检查站点和服务是否可达，并为配置了通知的监控项发送告警。

[![上游 Uptime Kuma 2.5.9](https://img.shields.io/badge/Uptime_Kuma-2.5.9-216869)](https://github.com/louislam/uptime-kuma/releases/tag/2.5.9) · [打开监控站](https://status.cozyweb.cloud/)

## 本地试用

准备 Docker 后，运行固定版本的镜像。命令将 Web 界面绑定到本机，并使用单独的 Docker 卷保存试用数据。

```bash
docker run --rm -p 127.0.0.1:3001:3001 \
  -v cozyweb-status-demo:/app/data \
  louislam/uptime-kuma:2.5.9
```

打开 `http://127.0.0.1:3001`，按初始界面创建账号，再添加一个 HTTP(S) 监控项。

## 站点部署

CozyWeb 部署使用持久化目录和 Docker Compose，通过 Caddy 提供 HTTPS。站点的 Compose 模板和反代片段在部署目录。[CozyWeb 部署说明](deploy/cozyweb/)

## 上游与许可证

监控应用来自 [Uptime Kuma](https://github.com/louislam/uptime-kuma)。监控类型、通知接入和更多安装方式见上游说明。[上游 README](README.upstream.md) · [MIT 许可证](LICENSE)
