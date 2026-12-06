# Git 基础

Git 是分布式版本控制系统。它通过对象数据库和引用管理工作区、暂存区、本地提交与远程分支。

## 初始化配置

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list --show-origin
```

身份信息会写入提交记录。工作项目和开源贡献应使用希望公开的姓名与邮箱。

## 创建与克隆

```bash
git init
git clone <repository-url>
git clone --depth 1 <repository-url>
```

浅克隆只获取有限历史，适合构建和临时查看；需要完整历史、rebase 或追溯源码时应使用完整克隆。

## 工作区、暂存区与提交

```text
Working Tree --git add--> Index --git commit--> Local Repository --git push--> Remote
```

```bash
git status
git diff
git add <file>
git diff --staged
git commit -m "Describe the change"
git log --oneline --graph --decorate -20
```

提交前先检查 `git diff --staged`，确保没有意外加入凭据、生成文件或无关修改。

## 分支

```bash
git switch main
git switch -c feature/login
git branch -a
git merge feature/login
git branch -d feature/login
```

`switch` 专门用于切换分支，`restore` 用于恢复工作区文件，比多用途的 `checkout` 更清晰。

## 远程仓库

```bash
git remote -v
git remote add origin <repository-url>
git fetch origin
git switch -c feature/login
git push -u origin feature/login
```

已有本地分支关联远程分支：

```bash
git branch --set-upstream-to=origin/<branch> <branch>
```

已有远程分支但本地没有：

```bash
git fetch origin
git switch --track origin/<branch>
```

本机已有同名本地分支时，`switch --track` 可能冲突，应先检查 `git status` 与 `git branch -vv`。

## 拉取与同步

```bash
git fetch --all --prune
git pull --rebase
git push
```

- `fetch` 只更新远程引用，不改当前分支；
- `pull` 等价于 fetch 后再 merge 或 rebase；
- rebase 会重写本地提交哈希，不应改写已被他人基于其开发的公共历史。

## 撤销与恢复

### 丢弃尚未暂存的工作区修改

```bash
git restore <file>
```

该操作不可通过普通 `git status` 恢复，执行前先查看 `git diff`。

### 取消暂存但保留修改

```bash
git restore --staged <file>
```

### 修正最近一次尚未推送的提交

```bash
git commit --amend
```

amend 会生成新提交。已被其他协作者拉取的提交不应随意 amend 或强制推送。

### 安全撤销已推送提交

共享分支优先创建反向提交：

```bash
git revert <commit>
git push
```

`git reset --hard` 会移动当前分支并丢弃工作区修改，只能用于确认安全的本地场景；执行前先查看 `git log -5 --oneline` 和目标提交。

## 冲突处理

```bash
git status
# 编辑冲突文件，保留正确内容并删除冲突标记
git add <resolved-file>
git commit
```

rebase 冲突：

```bash
git add <resolved-file>
git rebase --continue
# 放弃 rebase
git rebase --abort
```

冲突文件中会出现 `<<<<<<<`、`=======` 和 `>>>>>>>` 边界。解决后必须运行测试或配置校验，不能只确认边界标记被删除。

## 忽略文件

```gitignore
.env
*.log
node_modules/
.venv/
```

已经被跟踪的文件不会因新增 `.gitignore` 自动停止跟踪；需要时使用 `git rm --cached`，操作前确认文件是否仍应由 Git 管理。

## 安全与排障

```bash
git status
git diff --check
git fsck
git reflog
git show <commit>:<path>
```

- 提交前检查空白错误和二进制文件。
- 不把密码、Token、私钥和 kubeconfig 提交到仓库。
- 不把 `push --force` 作为常规同步手段。
- 若凭据曾进入远程历史，应立即轮换凭据，再评估历史清理。
