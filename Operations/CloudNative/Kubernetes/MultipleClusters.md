# 管理多个 Kubernetes 集群

`kubeconfig` 包含集群、用户和 context。多集群操作的关键是明确当前 context，避免在错误集群执行变更。

## 临时加载多个文件

不同系统的路径分隔符不同。Linux/macOS 使用冒号：

   ```bash
   export KUBECONFIG=/path/to/admin1.conf:/path/to/admin2.conf:/path/to/admin3.conf
   ```

`kubectl` 会按顺序加载多个文件并按规则合并同名项。

## 合并为单一配置

先备份，再合并：

```bash
cp ~/.kube/config ~/.kube/config.bak
KUBECONFIG=/path/to/admin1.conf:/path/to/admin2.conf \
  kubectl config view --merge --flatten > ~/.kube/config.merged
mv ~/.kube/config.merged ~/.kube/config
chmod 600 ~/.kube/config
```

## 查看与切换 context

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
```

切换后再次确认：

```bash
kubectl cluster-info
kubectl get nodes
```

## 使用独立 kubeconfig

不改全局配置时，可直接指定文件：

```bash
kubectl --kubeconfig=/path/to/admin1.conf get nodes
kubectl --kubeconfig=/path/to/admin2.conf get pods -A
```

kubeconfig 可能包含客户端证书或 Token，应限制权限并避免提交到仓库。执行删除、升级和集群级配置前，务必核对 `current-context` 与目标环境。
