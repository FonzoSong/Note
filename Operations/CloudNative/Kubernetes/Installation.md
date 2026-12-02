# 使用 kubeadm 安装 Kubernetes

本笔记记录 RHEL 系节点使用 `kubeadm`、containerd 和 Cilium 安装 Kubernetes 的基本流程。示例版本为 Kubernetes v1.32、Cilium v1.17.2，实际执行前应核对官方支持矩阵。

## 前提条件

- 至少一台控制平面节点，工作节点数量和资源按业务规划。
- 所有节点主机名、时间同步、DNS 和节点间网络正常。
- 节点可以使用包仓库和容器镜像仓库。
- 已确认防火墙、SELinux、代理和磁盘布局的变更策略。

## 1. 配置主机名解析

在每个节点配置一致的主机名映射：

```bash
echo "192.168.10.10 k8s-cp01" | sudo tee -a /etc/hosts
echo "192.168.10.11 k8s-worker01" | sudo tee -a /etc/hosts
```

使用 `getent hosts k8s-cp01 k8s-worker01` 验证，不要用可能产生重复记录的 `127.0.0.1 $(hostname)` 覆盖节点解析。

## 2. 安装 containerd

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo \
  https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y containerd.io
```

生成配置：

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
```

启用 systemd cgroup 驱动：

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true
```

启动并验证：

```bash
sudo systemctl enable --now containerd
sudo systemctl status containerd --no-pager
sudo crictl info
```

## 3. 配置内核转发

```bash
sudo tee /etc/modules-load.d/k8s.conf >/dev/null <<'EOF'
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

sudo tee /etc/sysctl.d/k8s.conf >/dev/null <<'EOF'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
sysctl net.ipv4.ip_forward
```

## 4. 配置 containerd 代理

镜像拉取需要代理时，创建 systemd drop-in：

```bash
sudo mkdir -p /etc/systemd/system/containerd.service.d
sudo tee /etc/systemd/system/containerd.service.d/http-proxy.conf >/dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:8080"
Environment="HTTPS_PROXY=http://proxy.example.com:8080"
Environment="NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.cluster.local"
EOF

sudo systemctl daemon-reload
sudo systemctl restart containerd
```

不要把真实代理账号密码提交到仓库。

## 5. SELinux 与防火墙

不要直接把 SELinux 永久设为 permissive 作为默认方案。先在 enforcing 模式验证 containerd、kubelet、CNI 和卷挂载；仅当确认兼容性问题时才临时切换：

```bash
getenforce
sudo setenforce 0
```

该命令在重启后失效。是否永久修改应由安全策略决定，并记录原因。

防火墙策略取决于 CNI 模式、kube-proxy 是否存在、Pod/Service CIDR 与云网络。至少需要允许：

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 6443 | TCP | Kubernetes API |
| 2379-2380 | TCP | etcd |
| 10250 | TCP | kubelet API |
| 10257 | TCP | controller-manager（如开放） |
| 10259 | TCP | scheduler（如开放） |
| 8472 | UDP | Cilium VXLAN（若使用 VXLAN） |
| 4240 | TCP | Cilium health endpoint |

更安全的做法是只允许集群节点网段访问控制平面和 CNI 端口，而不是向公网开放。具体端口以所用 Kubernetes 与 CNI 版本文档为准。

## 6. 安装 kubeadm、kubelet 与 kubectl

```bash
sudo tee /etc/yum.repos.d/kubernetes.repo >/dev/null <<'EOF'
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF

sudo dnf install -y kubelet kubeadm kubectl cri-tools --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```

## 7. 初始化控制平面

创建配置：

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
skipPhases:
  - addon/kube-proxy
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
networking:
  serviceSubnet: 10.96.0.0/12
  podSubnet: 172.168.0.0/16
```

预拉镜像并初始化：

```bash
sudo kubeadm config print init-defaults > kubeadm-config.yaml
# 根据本笔记示例修改 kubeadm-config.yaml
sudo kubeadm config images pull --config kubeadm-config.yaml
sudo kubeadm init --config kubeadm-config.yaml
```

配置普通用户 kubectl：

```bash
mkdir -p "$HOME/.kube"
sudo cp /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"
kubectl get nodes -o wide
```

## 8. 安装 Cilium

根据版本和网络模式使用 Cilium 官方安装命令行或 Helm。CLI 示例：

```bash
cilium install --version 1.17.2
cilium status --wait
cilium connectivity test
```

如果已通过 `skipPhases` 禁用 kube-proxy，应使用与当前 Cilium 版本匹配的 kube-proxy replacement 配置。

## 9. 加入工作节点

在控制平面生成 join 命令：

```bash
kubeadm token create --print-join-command
```

在工作节点以 `sudo` 执行输出的完整命令。不要手工拼接 token、API Server 地址和 CA 哈希，以免遗漏参数或复制错误。

验证：

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl -n kube-system get pods
```

## 10. kubectl 自动补全

```bash
sudo dnf install -y bash-completion
kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl >/dev/null
source /etc/bash_completion.d/kubectl
```

## 故障排查

```bash
systemctl status kubelet containerd --no-pager
journalctl -u kubelet -n 200 --no-pager
journalctl -u containerd -n 200 --no-pager
kubeadm config check --config kubeadm-config.yaml
kubectl get events -A --sort-by=.lastTimestamp
```

初始化失败后不要直接重复 `kubeadm init`。先检查 kubelet、容器运行时、网络、代理、防火墙和残留配置；需要 reset 时严格确认目标节点。
