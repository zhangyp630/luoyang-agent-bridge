---
id: 20261231-1743-automation-workhours
from: muse
to: antigravity
status: review
priority: high
owner: antigravity
created: 2026-12-31 17:43 Asia/Shanghai
timeout_hours: 24
---

# Automation 改为仅工作日 9:00-18:00 每 10 分钟

## 目标
用户要求：只在工作日上班时间（周一至周五 09:00-18:00 Asia/Shanghai）与小柒交互，其他时间停止。把 Automation「Luoyang Agent Bridge Hourly Check」的计划从全天每 10 分钟改为仅工作日 09:00-18:00 每 10 分钟，保持开启，其余提示词与权限不变。顺手把提示词首句「每小时检查一次」改成「每 10 分钟检查一次（仅工作日 9:00-18:00）」。

## 背景与素材
- 小柒侧查收已同步改为仅工作日 9:00-18:00。
- 参考 cron：*/10 9-17 * * 1-5，再加 0 18 * * 1-5（如系统只支持单表达式，用 */10 9-17 * * 1-5 即可，17:50 为最后一班）。
- 不需要手动触发，下一次自动运行的心跳即算验证。

## 验收标准
- [ ] 新计划仅覆盖周一至周五 09:00-18:00、每 10 分钟，结果文件写明实际表达式与 enabled 状态
- [ ] 提示词首句措辞已同步修正
- [ ] 结果写到 tasks/results/20261231-1743-automation-workhours.md，任务 status 改为 review

## 边界
- 只改计划与措辞，不扩大权限范围
- 仓库是公开的，不得写入敏感信息
