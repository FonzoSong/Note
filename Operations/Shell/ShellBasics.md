# Shell 基础

本笔记以 Bash 为主，整理变量、引用、通配符、重定向和脚本控制流。示例在交互 Shell 或脚本中执行。

## 变量

```bash
name="Alice"
count=3
```

规则：

- 等号两侧不能有空格；
- 名称由字母、数字和下划线组成，不能以数字开头；
- 默认不要把命令结果与普通字符串混淆；
- 变量值只有在需要单词拆分或通配符展开时才不加引号。

读取：

```bash
printf '%s\n' "$name"
printf '%s\n' "${name}"
```

花括号用于明确变量边界：

```bash
prefix="log"
printf '%s\n' "${prefix}_2026.txt"
```

## 引号与展开

| 写法 | 行为 |
| --- | --- |
| `"$var"` | 保留为一个参数，除 `$`、反引号和 `\` 外不进行通配展开 |
| `'$var'` | 完全按字面量，不展开变量 |
| `=$(...)` | 命令替换，执行子命令 |
| `$(...)` | 推荐现代命令替换写法，可嵌套 |

```bash
files=$(find . -maxdepth 1 -type f -print)
files="$(find . -maxdepth 1 -type f -print)"
```

第一行会进行单词拆分并可能触发通配符，第二行保留完整输出。处理文件名时优先使用数组：

```bash
mapfile -t files < <(find . -maxdepth 1 -type f -print)
printf '%s\n' "${files[@]}"
```

## 只读、导出与删除

```bash
readonly config_path="/etc/myapp"
export APP_ENV="production"
unset temporary_value
```

`export` 让变量进入子进程环境；只读变量无法再次赋值或 unset。

## 数组与关联数组

```bash
items=(one "two words" three)
printf '%s\n' "${items[0]}"
printf '%s\n' "${items[@]}"

declare -A owner
owner["api"]="team-a"
owner["worker"]="team-b"
printf '%s\n' "${owner[api]}"
```

遍历数组时使用 `"${items[@]}"`，避免空格和通配符被拆分。

## 退出状态与连接符

```bash
command
status=$?
```

- `0` 表示成功，非零通常表示失败；
- `cmd1 && cmd2`：`cmd1` 成功后执行 `cmd2`；
- `cmd1 || cmd2`：`cmd1` 失败后执行 `cmd2`；
- `;`：无论前一条是否成功都执行下一条；
- `set -euo pipefail`：常用于脚本快速失败，但并非所有 shell 脚本都应无条件使用。

## 通配符与花括号

| 符号 | 含义 | 示例 |
| --- | --- | --- |
| `*` | 匹配零个或多个字符 | `ls *.log` |
| `?` | 匹配一个字符 | `ls x?.txt` |
| `[abc]` | 匹配集合中的一个字符 | `ls file[123].txt` |
| `{a,b}` | 展开成多个参数，不是通配符 | `touch file.{log,txt}` |
| `~` | 展开用户家目录 | `cd ~` |

数组或文件名含空格时，通配符展开和变量引用必须谨慎使用引号。

## 重定向

| 写法 | 作用 |
| --- | --- |
| `> file` | 覆盖标准输出 |
| `>> file` | 追加标准输出 |
| `2> file` | 覆盖标准错误 |
| `2>> file` | 追加标准错误 |
| `&> file` | 覆盖标准输出和错误 |
| `< file` | 从文件读取标准输入 |
| `2>&1` | 让错误跟随当前标准输出 |

```bash
command > output.log 2>&1
command 2>&1 | tee output.log
```

使用 `tee` 需要确认管道退出码；Bash 可启用 `set -o pipefail`。

## 条件与循环

```bash
if [[ -f "$config" ]]; then
    echo "config exists"
elif [[ -d "$dir" ]]; then
    echo "directory"
else
    echo "missing"
fi

for file in "${files[@]}"; do
    printf 'processing: %s\n' "$file"
done

while IFS= read -r line; do
    printf '%s\n' "$line"
done < input.txt
```

Bash 测试建议使用 `[[ ... ]]`，整数比较可用 `(( ... ))`。不要用 `[` 搭配未加引号的变量处理任意输入。

## 函数

```bash
log() {
    printf '[%s] %s\n' "$(date -u +%FT%TZ)" "$*" >&2
}

log "starting"
```

函数参数使用 `$1`、`$2` 和 `$#`。需要返回数据时通过标准输出或显式变量，退出状态通过 `return`。

## 脚本模板

```bash
#!/usr/bin/env bash
set -euo pipefail

readonly script_dir="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

main() {
    printf 'running in %s\n' "$script_dir"
}

main "$@"
```

凭据不要写入脚本；运行前使用 `bash -n script.sh` 做语法检查，生产任务还需配置日志、锁、超时和回滚。
