# Boxes 安装 Windows 11 时补充 TPM

Boxes 创建的虚拟机如果未提供 TPM 2.0，Windows 11 安装程序会因不满足硬件要求而中止。

## 处理步骤

1. 强制停止目标虚拟机，确认没有运行中的磁盘写入。
2. 安装软件 TPM：

   ```bash
   sudo dnf install swtpm swtpm-tools
   ```

3. 编辑虚拟机的 libvirt XML；Boxes 虚拟机通常可通过 `virsh edit <domain>` 修改。
4. 在 `<devices>` 中加入 TPM 设备：

```xml
<devices>
  <tpm model="tpm-crb">
    <backend type="emulator" version="2.0"/>
  </tpm>
</devices>
```

5. 保存后启动虚拟机并重新进入安装流程。

## 验证

```bash
virsh dumpxml <domain> | grep -A3 '<tpm'
virsh start <domain>
```

Windows 内可通过 `tpm.msc` 或 PowerShell 查看 TPM 状态：

```powershell
Get-Tpm
```

修改 XML 前先备份虚拟机定义，不要对正在运行或带有未保存数据的实例执行强制停止。
