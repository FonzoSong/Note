# Python

记录 Python 开发环境、依赖管理和常用框架。示例默认使用 Python 3.11 及以上版本。

## 文档

| 文档 | 内容 |
| --- | --- |
| [虚拟环境与 `uv`](VirtualEnvironments.md) | 环境创建、依赖安装、锁文件与同步 |
| [Scrapy 引擎内部机制](Scrapy/EngineInternals.md) | Spider、Scheduler、Downloader 与 Pipeline |

## 推荐工作流

```bash
uv init
uv add requests
uv run python main.py
```

- 项目依赖写入 `pyproject.toml`，具体版本由锁文件固定。
- 本地开发使用独立虚拟环境，避免污染系统 Python。
- 脚本入口通过 `uv run` 或已激活的虚拟环境执行。
- 提交代码时同时提交依赖声明与锁文件，但不要提交 `.venv/`。

## 学习资料

- [Automate the Boring Stuff](https://automatetheboringstuff.com/)
- [Learn Python the Hard Way](https://learnpythonthehardway.org/python3/)
- [How to Think Like a Computer Scientist](https://openbookproject.net/thinkcs/python/english3e/)
