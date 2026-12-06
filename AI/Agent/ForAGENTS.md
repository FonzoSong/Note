# 个人笔记：AGENTS.md 与分层项目指令管理

> 说明：以下以 Codex 的指令查找机制、配置项和命令作为参考实现。核心方法并不限于 Codex；迁移到其他 AI 编码助手时，应替换为对应工具的文件名、配置项和验证命令。

## 一、核心概念

`AGENTS.md` 是 AI 编码助手在开始工作前读取的长期指令文件。基本用法是：

1. 先设置全局指令，作为跨项目复用的默认工作约定。
2. 再在项目根目录设置仓库级规范。
3. 如有需要，在子目录中使用覆盖文件设置局部规则。

代理按路径合并指令，越靠近当前工作目录的文件在合并结果中越靠后，因此其指令会覆盖更宽泛的规则。这样无论打开哪个代码仓库，代理都能按约定开始任务。

## 二、指令查找与合并机制

### 1. 全局范围

- 代理通常有主目录。以 Codex 为例，默认为 `~/.codex`，也可通过 `CODEX_HOME` 指定。
- 如果该目录存在 `AGENTS.override.md`，则读取该文件；否则读取 `AGENTS.md`。
- 在这一层，只使用找到的第一个非空文件。

### 2. 项目范围

- 从项目根目录（通常是 Git 根目录）开始，沿路径逐级查找到当前工作目录。
- 如果找不到项目根目录，则只检查当前目录。
- 对于沿途每个目录，查找顺序为：
  1. `AGENTS.override.md`
  2. `AGENTS.md`
  3. `project_doc_fallback_filenames` 中列出的备用文件名
- 每个目录最多选用一个文件。

### 3. 合并顺序与上限

- 从根目录开始，逐级拼接文件内容，并用空行分隔。
- 越靠近当前目录的文件，在合并后的提示词中位置越靠后，因此其中的指令会覆盖之前的指令。
- 空文件会被跳过。
- 当合并后的内容大小达到 `project_doc_max_bytes` 设置的上限时，停止添加文件。默认上限为 32 KiB。
- 达到上限时，可以提高上限，或将指令拆分到不同层级的子目录中。

### 4. 构建时机

- 指令链在每次运行时构建一次。
- 在 TUI 中，通常每次启动会话时构建一次。
- 如果指令看起来仍是旧版本，在目标目录中重启代理即可。一般无需手动清除缓存。

## 三、创建全局指令

目的：在代理主目录中设置长期生效的默认指令，使每个代码仓库都能继承工作约定。

### 操作步骤（Codex 示例）

1. 确保目录存在：

```bash
mkdir -p ~/.codex
```

2. 创建 `~/.codex/AGENTS.md`，写入希望跨项目复用的约定：

```md
# ~/.codex/AGENTS.md

## Working agreements

- Always run `npm test` after modifying JavaScript files.
- Prefer `pnpm` when installing dependencies.
- Ask for confirmation before adding new production dependencies.
```

3. 在任意目录运行代理，确认已加载该文件：

```bash
codex --ask-for-approval never "Summarize the current instructions."
```

预期结果：代理先引用 `~/.codex/AGENTS.md` 中的约定，再提出工作建议。

### 临时覆盖全局指令

如需临时覆盖全局指令，同时保留原文件，可使用 `~/.codex/AGENTS.override.md`。移除该覆盖文件即可恢复通用指令。

## 四、分层设置项目指令

目的：通过仓库级指令文件，使代理在继承全局默认指令的同时遵循项目规范。

### 1. 仓库根目录

在代码仓库根目录中添加 `AGENTS.md`，写入项目基本要求：

```md
# AGENTS.md

## Repository expectations

- Run `npm run lint` before opening a pull request.
- Document public utilities in `docs/` when you change behavior.
```

### 2. 子目录覆盖

如果某个团队或服务需要不同规则，可在相应子目录中添加覆盖文件。例如在 `services/payments/` 中创建 `AGENTS.override.md`：

```md
# services/payments/AGENTS.override.md

## Payments service rules

- Use `make test-payments` instead of `npm test`.
- Never rotate API keys without notifying the security channel.
```

### 3. 验证加载来源

以支付服务目录为工作目录启动代理：

```bash
codex --cd services/payments --ask-for-approval never "List the instruction sources you loaded."
```

预期结果：代理先列出全局文件，然后列出代码仓库根目录中的 `AGENTS.md`，最后列出支付服务的覆盖文件。

### 4. 文件树示例

代理查找到当前目录就会停止，因此覆盖文件应放在尽可能靠近相关代码的目录中。示例结构如下：

```text
AGENTS.md                         # 代码仓库规范
services/
  payments/
    AGENTS.md                     # 同一目录存在覆盖文件，因此此文件被忽略
    AGENTS.override.md            # 支付服务规则
    README.md
  search/
    AGENTS.md
    ...
```

## 五、添加代码审查规则

如需自定义代码审查规则，可将 `## Code Review Rules` 一节添加到离这些规则所适用代码最近的 `AGENTS.md` 文件中：

- 适用于整个代码仓库的检查规则，写在根目录文件中。
- 特定服务的检查规则，写在相应子目录文件中。

示例：

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

规则应简明扼要，说明哪些行为需要标记，以及有哪些安全做法或例外情况。格式和 lint 检查交由 CI 执行。设置和编写规则的说明参见：自定义代码审查内容。

## 六、自定义备用文件名

如果代码仓库已经使用其他文件名，例如 `TEAM_GUIDE.md`，可将其加入备用文件名列表，使代理将其识别为指令文件。

### 1. 编辑配置文件（Codex 示例）

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
project_doc_max_bytes = 65536
```

### 2. 重启或开启新命令

重启代理或运行一条新命令，以加载更新后的配置。

此后，代理会在每个目录中依次查找：

1. `AGENTS.override.md`
2. `AGENTS.md`
3. `TEAM_GUIDE.md`
4. `.agents.md`

查找指令时，列表以外的文件名会被忽略。提高字节数上限后，代理可以在截断前合并更多指令。

### 3. 文件树示例

```text
TEAM_GUIDE.md                     # 通过备用文件名列表找到的指令文件
.agents.md                        # 根目录中的备用文件
support/
  AGENTS.override.md              # 覆盖备用文件中的指令
  playbooks/
    ...
```

### 4. 使用另一套配置

如需为特定项目或自动化用户指定专用配置，可设置 `CODEX_HOME` 环境变量：

```bash
CODEX_HOME=$(pwd)/.codex codex exec "List active instruction sources"
```

预期结果：输出会列出文件，路径以自定义的 `.codex` 目录为基准。

## 七、验证配置

- 在代码仓库根目录运行：

```bash
codex --ask-for-approval never "Summarize the current instructions."
```

代理应按优先顺序复述全局文件和项目文件中的指令。

- 在子目录运行：

```bash
codex --cd subdir --ask-for-approval never "Show which instruction files are active."
```

确认子目录中的覆盖指令已取代适用范围更广的规则。

- 如需核查代理加载了哪些指令文件，可启用纯文本 TUI 日志：

```bash
codex -c log_dir=./.codex-log
```

然后查看 `./.codex-log/codex-tui.log`。如果已启用会话日志，也可查看最新的 `session-*.jsonl` 文件。

- 如果指令仍为旧版本，在目标目录中重启代理。每次运行都会重新构建指令链；在 TUI 中则会在每次会话开始时重新构建，因此无需手动清除缓存。

## 八、排查指令查找问题

| 现象 | 排查与处理 |
|---|---|
| 未加载任何指令 | 确认位于目标代码仓库中；检查 `codex status` 显示的工作空间根目录是否符合预期；确保指令文件包含内容，空文件会被忽略。 |
| 加载了错误的指令 | 检查上级目录或代理主目录中是否存在 `AGENTS.override.md`。重命名或移除该覆盖文件，即可恢复使用常规指令文件。 |
| 备用文件名被忽略 | 确认已在 `project_doc_fallback_filenames` 中列出这些文件名，且拼写无误；重启代理使配置生效。 |
| 指令被截断 | 提高 `project_doc_max_bytes` 的值，或拆分较大的文件并放在不同层级的子目录中，以保留完整的关键指令。 |
| 使用了错误的配置 | 启动代理前运行 `echo $CODEX_HOME`。如果编辑的是默认主目录中的文件，而该变量指向其他目录，代理会从该变量指向的目录读取全局指令。 |

## 九、后续参考

- 访问 [AGENTS.md](https://agents.md) 官方网站了解更多信息。
- 阅读“为 Codex 编写提示词”文档，了解如何在对话中配合使用长期生效的指令。
- 迁移到其他工具时，重点保留以下通用原则：
  - 全局约定与项目规范分层管理；
  - 子目录覆盖靠近相关代码；
  - 每层规则简短、可执行；
  - 格式与 lint 检查交给 CI；
  - 配置变更后重启代理并验证实际加载来源。