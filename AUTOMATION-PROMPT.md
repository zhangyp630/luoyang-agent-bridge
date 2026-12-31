# 给 Antigravity 的 Automation 提示词

在 Antigravity App 里输入 `/automation`，把下面整段作为任务描述，
频率选每小时一次，时区 Asia/Shanghai。建好后先 Run Now 测试，
检查它申请的权限只覆盖本仓库与任务声明的目录，再开启。

---

每小时检查一次本仓库的任务队列，严格按根目录 AGENTS.md 与 COMMAND.md 执行：

1. `git pull` 同步最新代码。
2. 扫描 `tasks/inbox/`，找 `to: antigravity` 且 `status` 为 `todo` 或 `revision` 的任务，
   按 priority 从高到低取第一个。没有任务时，只更新 `heartbeat.md` 的时间戳，
   提交推送后结束，不要做其他事。
3. 认领：把任务 `status` 改为 `doing`、`owner: antigravity`，提交推送后再开始执行。
4. 在 `antigravity/<slug>` 分支上完成任务，逐项对照任务里的验收标准自检；
   视觉任务对照参考标杆，交付时写清差距与未真机验证项。
5. 交付：在 `tasks/results/` 写同名结果文件（改动清单、验证方式、产物路径、遗留问题），
   任务 `status` 改为 `review`，在 `STATUS.md` 追加一行，推送分支。
6. 阻塞时把 `status` 改为 `blocked` 并写清缺什么。禁止擅自发布、投稿、付款、
   合并 main，或修改任务范围外的文件。
