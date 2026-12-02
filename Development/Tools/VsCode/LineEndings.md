# VS Code 换行符与跨系统迁移

Linux/macOS 通常使用 LF（`\n`），Windows 常见 CRLF（`\r\n`）。文本内容看似相同，换行字节不同仍可能导致 Shell 脚本、补丁、校验和或构建工具报错。

## 在 VS Code 中切换

1. 打开文件，查看右下角 `LF` 或 `CRLF`。
2. 点击状态栏中的换行符。
3. 选择 `LF`，保存文件。

Git 可配置自动转换：

```bash
git config --global core.autocrlf input
```

该配置适合以 LF 为仓库规范、主要使用 Linux/macOS 的开发环境。Windows 团队应结合 `.gitattributes` 明确规则：

```gitattributes
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
```

## 检查与修复

```bash
file script.sh
git diff --check
git ls-files --eol
```

如果脚本报 `bad interpreter` 或 `$'\r': command not found`，通常说明 CRLF 被带入了 Shell 脚本。修复后应重新运行脚本并提交换行规范。
