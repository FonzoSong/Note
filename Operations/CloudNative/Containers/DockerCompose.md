# Docker Compose

Docker Compose 使用 YAML 描述多容器应用的服务、网络、数据卷和启动依赖，适合本地开发、测试和小型部署。

## 示例

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - api

  api:
    build:
      context: ./api
    environment:
      DATABASE_URL: postgresql://app:${DB_PASSWORD}@db:5432/app
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  db_data:
```

## 文件结构

| 字段 | 作用 |
| --- | --- |
| `services` | 定义容器服务、镜像、构建和运行参数 |
| `ports` | 将宿主机端口映射到容器端口 |
| `volumes` | 持久化数据或挂载配置与代码 |
| `networks` | 自定义服务网络 |
| `environment` / `env_file` | 注入运行时配置 |
| `depends_on` | 控制启动顺序；健康检查条件可等待依赖就绪 |

现代 Compose 不要求顶层 `version` 字段，项目名和兼容性由 Compose 版本决定。

## 常用命令

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose stop
docker compose down
```

`down` 默认删除容器和网络，但保留命名卷；`down -v` 会删除卷，属于可能造成数据丢失的操作，执行前必须确认。

## 最佳实践

- 使用 `.env` 或外部 Secret 管理密码，不把凭据写入镜像或提交到仓库。
- 为生产镜像固定版本或 digest，避免不受控的 `latest`。
- 配置健康检查，应用自身仍需处理依赖重试。
- 将开发、测试和生产差异拆到多个 Compose 文件。
- 生产环境应评估编排、滚动升级、资源配额和可观测性，Compose 并不是完整 Kubernetes 替代品。
