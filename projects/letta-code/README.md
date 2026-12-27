# Letta Code

- 当前源码仓库：https://github.com/letta-ai/letta-code
- 旧主仓：https://github.com/letta-ai/letta（main 分支仅剩说明文件，V1 API server 在 `archive` 分支）
- 许可证：Apache-2.0（原件见 [LICENSE](./LICENSE)）
- 快照：letta-code v0.34.125 · 4,084★ / 508 fork / 39 open issues · TypeScript (Bun) · 创建 2025-10-25 · 最近推送 2026-12-27；letta 老仓 25,838★
- 规模：letta-code 1,479 个 TS 源文件、557 个测试文件

## 定位

带记忆的状态化 Agent 运行时（CLI / App Server / 渠道集成），强调身份、经验累积与自我改进。

## 核心机制

- memory blocks：agent 自己改写系统提示里的记忆块。
- MemFS：所有上下文（含记忆块）用 git 追踪，可同步到自定义 GitHub 仓库。
- `/sleeptime` 周期性 dreaming 整理；`/search` 跨消息、跨 agent 检索。
- skills、subagents、channels（Slack/Telegram/Discord）、crons、remote computers。

## 覆盖的漂移

- 跨会话遗忘：直接解决（记忆块 + 检索 + MemFS 跨机同步）。
- 压缩失真：部分（自总结 / dreaming）。
- 记忆污染/矛盾：部分（git 历史可回滚 + 约束审计）。
- 主题/目标漂移：不涉及。

## 短板

架构观点强、接入成本高；agent 自改记忆有污染风险；Windows 自动 dreaming 默认关闭。
