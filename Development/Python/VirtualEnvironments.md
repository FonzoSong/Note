# Python 虚拟环境与 uv

`uv` 是 Rust 实现的 Python 包与项目管理工具，可创建虚拟环境、解析依赖、维护锁文件并运行命令。

## 安装

推荐独立安装，避免把 `uv` 混入项目依赖：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
```

也可以使用 `pipx install uv`，或参考官方文档安装。脚本安装前应确认来源、校验方式和目标用户。

## 新项目工作流

```bash
uv init demo-project
cd demo-project
uv add requests
uv run python main.py
```

常用命令：

| 命令 | 作用 |
| --- | --- |
| `uv init` | 初始化项目 |
| `uv add <pkg>` | 添加依赖并更新 `pyproject.toml` 与锁文件 |
| `uv add --dev <pkg>` | 添加开发依赖 |
| `uv remove <pkg>` | 移除依赖 |
| `uv lock` | 解析并写入 `uv.lock` |
| `uv sync` | 按锁文件创建或同步 `.venv` |
| `uv run <cmd>` | 在项目环境中运行命令 |
| `uv export` | 导出兼容工具链使用的依赖文件 |

## 兼容 requirements.txt 的工作流

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip freeze
```

有 `pyproject.toml` 的新项目优先使用 `uv add`、`uv lock` 和 `uv sync`，不要手工把 `pip freeze` 的结果当作唯一依赖源。

## 指定 Python 版本

```bash
uv python install 3.12
uv venv --python 3.12
uv sync --python 3.12
```

项目长期使用的 Python 版本应写入项目配置或版本管理文件。升级 Python 后重新创建环境、更新锁文件并运行完整测试。

## 锁文件与跨平台

`uv.lock` 记录完整解析结果。它应随项目提交，确保不同机器安装一致的依赖集合。

当项目依赖平台特定包时，锁文件可能包含多个平台的条件依赖。不要手工编辑锁文件；应修改 `pyproject.toml`，再执行 `uv lock`。

生成兼容性文件：

```bash
uv export --format requirements-txt --output-file requirements.txt
uv pip compile requirements.in --python-version 3.12 -o requirements.txt
```

## 缓存与环境管理

```bash
uv cache dir
uv cache size
uv cache clean
```

清理缓存可能迫使后续安装重新下载，但不会删除已提交的锁文件。排查依赖问题时可以删除并重建 `.venv`：

```bash
rm -rf .venv
uv sync
```

`rm -rf .venv` 只应指向当前项目的虚拟环境目录，执行前先用 `pwd` 确认位置。

## 国内镜像

镜像配置应通过 `UV_DEFAULT_INDEX` 或 `pip.index-url` 明确设置，并结合组织安全策略校验。不要提交带私服凭据的 URL。

## 常见问题

| 问题 | 处理 |
| --- | --- |
| 命令找不到 Python | 执行 `uv python install <version>` |
| 依赖已安装但解释器不存在 | 执行 `uv sync` 重建环境 |
| 锁文件冲突 | 修改依赖声明后重新 `uv lock` |
| 网络或证书错误 | 检查代理、CA、index URL 和镜像状态 |
| 虚拟环境未激活 | 优先使用 `uv run`，或重新 source 激活脚本 |
