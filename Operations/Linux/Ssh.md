# SSH 连接缓慢排查

如果 SSH 已建立 TCP 连接，但认证前等待数秒，常见原因是服务器对客户端 IP 做反向 DNS 查询超时。

## 临时验证

在受控环境编辑 `/etc/ssh/sshd_config` 或独立 drop-in：

```text
UseDNS no
GSSAPIAuthentication no
```

检查并重载：

```bash
sudo sshd -t
sudo systemctl reload sshd
```

Ubuntu/Debian 的服务名可能是 `ssh`：

```bash
sudo systemctl reload ssh
```

## 先验证根因

```bash
ssh -vvv user@host
time getent hosts <client-ip>
journalctl -u sshd -n 100 --no-pager
```

`client-ip` 不是你本地 DNS 能否解析，而是服务器反向解析客户端地址的结果。若服务器 DNS 正常，应优先修复 DNS 或控制面名称解析，而不是长期关闭安全功能。

`GSSAPIAuthentication no` 只在不使用 GSSAPI/Kerberos 认证时适用。修改前备份配置，重载后保留一个现有会话用于回滚。
