# GoToSocial for TerraMaster TOS


## 应用信息

- 上游项目：https://docs.gotosocial.org/en/latest/
- Docker 镜像：`superseriousbusiness/gotosocial:snapshot`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

The compose file follows the [official container guide](https://docs.gotosocial.org/en/latest/getting_started/installation/container/): host port 10040 maps to the container's 8080 web port, while `./data` persists the SQLite database and media under `/gotosocial/storage`. Set `GTS_HOST` to the hostname used by the instance before production deployment.

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

