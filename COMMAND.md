# 指挥闭环

目标：小柒指挥 Antigravity 干活，用户只在发布、投稿、付款、合并 main 时拍板。

## 角色

- **指挥（小柒）**：拆解目标、派任务（写清验收标准）、查结果、验收或打回、汇总汇报用户。
- **执行（Antigravity）**：定时自动检查 `tasks/inbox/`，认领 `to: antigravity` 的任务，本地执行，写回结果。
- **用户**：批准不可逆动作；其余环节不当中转。

## 状态机

`todo → doing → review → accepted`
`review → revision → doing`（小柒打回，附具体差项；最多 3 轮）
`doing → blocked → escalated`（缺素材/权限/信息，或 3 轮仍不合格，升级给用户）

## 节奏

- Antigravity 侧：在 Antigravity App 建一个本地 Automation，每小时运行一次
  `AUTOMATION-PROMPT.md` 里的提示词；无任务时只更新心跳文件 `heartbeat.md` 后退出，
  不消耗额外额度干别的。首次先用 Run Now 测试并确认它记录的权限范围
  （只允许：本仓库读写、git pull/push 自己的分支、任务声明的本地目录）。
- 小柒侧：定时检查仓库结果，`review` 状态逐项对验收标准核对；
  合格改 `accepted` 并汇报用户，不合格写 `revision` 差项清单重新派回。
- 任务超时：`doing` 超过任务里写的 `timeout_hours` 无新提交，小柒标记 `blocked`
  并汇报用户，不无限等。

## 派活质量要求（小柒）

每个任务必须自包含：目标、背景、素材路径、参考标杆、逐项验收标准、边界、超时。
Antigravity 每次运行是新会话，不依赖聊天上下文；写不清的任务不许派。
