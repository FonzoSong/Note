# Git 常见错误

## 非快进推送被拒绝

多人编辑同一分支时，如果远程已经包含本地没有的提交，执行 `git push` 可能得到：

```text
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

这说明推送会把远程历史直接覆盖，Git 因此拒绝操作。

![非快进推送错误](https://raw.githubusercontent.com/FonzoSong/NoteImages/master/img/gitPullError1.svg)

## 先同步再推送

推荐先确认工作区状态，再同步远程：

```bash
git status
git pull --rebase
git push
```

`--rebase` 将本地提交放到最新远程提交之后，形成更线性的历史：

```text
远程 A-B-C
本地     D
结果 A-B-C-D
```

若没有冲突，rebase 通常会产生更整洁的提交图；若发生冲突，需要逐个解决后执行 `git rebase --continue`。

## 安全回退

如果 rebase 过程中不确定如何继续：

```bash
git rebase --abort
```

不要在不了解影响时使用 `git reset --hard`、`git push --force` 或 `--force-with-lease`。强制推送前必须确认目标分支是否被他人共享，以及远程当前提交是否仍是预期基线。

## 默认配置

可以按个人习惯为 pull 设置 rebase：

```bash
git config --global pull.rebase true
```

团队更应在仓库贡献规范中明确 merge、rebase 和 squash 策略，而不是仅依赖个人全局配置。
