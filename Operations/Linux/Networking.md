# Linux 网络配置

`nmcli` 是 NetworkManager 的命令行工具，适合管理有线、无线、静态地址和连接配置。

## 连接 Wi-Fi

```bash
nmcli radio wifi on
nmcli device status
nmcli device wifi list
nmcli device wifi connect "<SSID>" password "<password>"
```

成功后查看连接：

```bash
nmcli device status
nmcli connection show
nmcli -p connection show "<SSID>"
```

## 设置静态地址

```bash
nmcli connection modify "<SSID>" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "223.5.5.5 1.1.1.1"
nmcli connection up "<SSID>"
```

## 验证

```bash
ip -brief address
ip route
resolvectl status
ping -c 3 192.168.1.1
```

修改远程主机的网络前，应准备带外控制台或定时回滚命令，避免错误地址导致连接中断。
