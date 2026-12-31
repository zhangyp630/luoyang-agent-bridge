# 小柒 × Antigravity 集成包

把本目录内容放进一个 GitHub 仓库根目录即可启用：

- `AGENTS.md`：Antigravity 自动读取的协作协议（分工、任务流转、分支纪律）。
- `.agents/skills/muse-handoff/SKILL.md`：Antigravity 的交接技能，用户说「看小柒的任务」即触发。
- `tasks/`：任务收件箱与结果目录，`TEMPLATE.md` 为派任务模板。
- `STATUS.md`：双方共享状态日志。

启用步骤：
1. GitHub 新建仓库（如 `luoyang-agent-bridge`），把本包推上去。
2. Muse 这边连接 GitHub 并授权该仓库，小柒即可读写任务、评审分支。
3. 用户 Windows 上把仓库 clone 到 Antigravity 工作区；之后小柒派任务进 `tasks/inbox/`，Antigravity 认领执行、写回结果。
4. 大文件（视频/原图）走共享云盘，仓库里只放链接与校验值。

> 注意：本仓库当前为公开仓库，任务与结果中禁止写入账号、密钥、个人隐私与未公开的运营细节。
