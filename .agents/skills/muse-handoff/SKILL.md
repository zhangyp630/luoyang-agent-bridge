---
name: muse-handoff
description: 处理小柒（Muse 云端助手）通过共享仓库派来的任务。当用户说「看小柒的任务」「处理 inbox」「muse handoff」或要求与小柒协作时使用。
---

# 小柒任务交接

1. 先 `git pull` 同步仓库，读根目录 `AGENTS.md` 的协作协议。
2. 扫描 `tasks/inbox/`，找出 `to: antigravity` 且 `status: todo` 的任务，按 `priority` 从高到低处理。
3. 认领：把任务文件 `status` 改为 `doing`、`owner: antigravity`，提交并推送后才开始执行。
4. 在 `antigravity/<slug>` 分支上完成任务。本地素材注意版权，视觉作品对照任务里给的参考标杆逐项验收。
5. 交付：在 `tasks/results/` 写同名结果文件（改动清单、验证方式、产物路径、遗留问题），任务 `status` 改为 `done`，在 `STATUS.md` 追加一行日志，推送分支。
6. 遇到阻塞：`status` 改为 `blocked` 并在任务文件写清需要什么，不要猜测用户未确认的发布/付款动作。
7. 完成后向用户汇报：做了什么、产物在哪、等用户确认什么。不要擅自发布、投稿或合并 main。
