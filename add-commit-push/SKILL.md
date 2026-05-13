---
name: add-commit-push
description: 自动 add 本轮对话修改的文件，然后 commit 并推送到远程分支
---

执行以下工作流：

1. 运行 `git status` 查看当前所有改动（包括未暂存和未追踪的文件）
2. 识别本轮对话中创建或修改过的文件，将它们用 `git add <文件路径>` 逐一暂存
   - 若无法确定哪些文件属于本轮对话，则列出所有改动文件并询问用户确认后再 add
   - 不要直接使用 `git add -A` 或 `git add .`，避免误提交无关文件
3. 运行 `git diff --staged` 确认暂存内容
4. 根据改动内容自动生成一条简洁的 commit 消息（若用户提供了 $ARGUMENTS，则以它作为 commit 消息）
5. 运行 `git commit -m "<消息>"`，消息末尾附上：`Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>`
6. 运行 `git push`，推送到当前分支的远程
7. 告知用户哪些文件被提交、commit 消息和推送结果
