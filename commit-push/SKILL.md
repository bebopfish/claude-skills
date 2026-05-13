---
name: commit-push
description: 提交暂存的改动并推送到远程分支
---

执行以下工作流：

1. 运行 `git status` 查看当前改动
2. 运行 `git diff --staged` 查看已暂存的内容
3. 根据改动内容自动生成一条简洁的 commit 消息（若用户提供了 $ARGUMENTS，则以它作为 commit 消息）
4. 运行 `git commit -m "<消息>"`，消息末尾附上：`Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>`
5. 运行 `git push`，推送到当前分支的远程
6. 告知用户 commit 消息和推送结果
