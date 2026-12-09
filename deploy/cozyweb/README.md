# CozyWeb 状态监控部署

模板使用 Uptime Kuma 2.5.9。Compose 将服务绑定到宿主机的回环地址，监控配置和历史数据保存在 `state/data`。

需要 Docker 和 Docker Compose。

```sh
cd deploy/cozyweb
mkdir -p state/data
docker compose config --quiet
docker compose up -d
```

在 `http://127.0.0.1:3001` 创建管理员和监控项。初始化完成后，将 Caddy 接入 `uptime-kuma_default` 再导入 [站点示例](Caddyfile.example)。如需发布状态页，在 Uptime Kuma 中单独创建。
