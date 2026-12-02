# Docker 与系统代理配置

Docker 拉取镜像、构建和运行容器可能分别读取 Shell、systemd 或容器内代理变量。排查时应先确认是哪一条路径需要代理。

## Shell 代理

在 `~/.bashrc` 中设置：

```bash
export http_proxy="http://your_proxy_address:port"
export https_proxy="http://your_proxy_address:port"
export no_proxy="localhost,127.0.0.1"
```

重新加载：

```bash
source ~/.bashrc
env | grep -i proxy
```

## 系统环境变量

图形应用或不读取 Shell 配置的进程可能读取 `/etc/environment`：

```bash
sudoedit /etc/environment
```

```ini
HTTP_PROXY=http://your_proxy_address:port
HTTPS_PROXY=http://your_proxy_address:port
NO_PROXY=localhost,127.0.0.1
```

修改后重新登录或重启相关服务。

## Docker 守护进程代理

创建 systemd drop-in：

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudoedit /etc/systemd/system/docker.service.d/proxy.conf
```

```ini
[Service]
Environment="HTTP_PROXY=http://your_proxy_address:port"
Environment="HTTPS_PROXY=http://your_proxy_address:port"
Environment="NO_PROXY=localhost,127.0.0.1,.internal.example.com"
```

应用配置：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
sudo systemctl show --property=Environment docker
```

## 验证

```bash
docker pull alpine:3.20
docker run --rm alpine:3.20 env | grep -i proxy
```

如果 `docker pull` 失败但浏览器正常，优先检查 Docker 守护进程的 systemd 环境；如果只有容器内访问失败，则检查容器运行时环境变量和网络。

## 安全提醒

- 优先使用公司受管代理，不要把代理账号密码写入共享配置文件。
- 配置文件中可能明文保存凭据，应限制权限并避免提交到 Git。
- `NO_PROXY` 应覆盖本地、集群内和私网域名，防止内部请求被错误转发。
