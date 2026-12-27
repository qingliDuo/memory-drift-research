# claude-mem

- 仓库：https://github.com/thedotmack/claude-mem
- 许可证：Apache-2.0（原件见 [LICENSE](./LICENSE)）
- 快照：v17.21.0 · 124,301★ / 10,998 fork / 132 open issues · TypeScript (Bun) · 创建 2025-08-31 · 最近推送 2026-12-27
- 规模：1,303 个 TS 源文件、2,259 个测试文件

## 定位

编码 Agent 的跨会话持久记忆，适配 Claude Code、Codex、Cursor、OpenCode 等。

## 核心机制

- hooks（SessionStart / UserPromptSubmit / PreToolUse / PostToolUse / Stop / SessionEnd 等）把工具活动交给本地 Bun worker。
- 第二个「观察者」模型把活动写成 observations，会话结束写 summary。
- SQLite（`~/.claude-mem/claude-mem.db`）存 sessions / observations / summaries，并带语义 + 关键词索引。
- 下次会话 SessionStart 注入紧凑索引；详情用 MCP 三步取：`search` → `timeline` → `get_observations`。

## 覆盖的漂移

- 跨会话遗忘：直接解决（索引注入）。
- 压缩失真：部分（LLM 观察压缩，无评测兜底）。
- 记忆污染/矛盾：不涉及冲突解决。
- 主题/目标漂移：不涉及。

## 短板

依赖第二个模型（token 成本）；迭代极快（v17）、仓库约 1.28 GB；记忆注入从第二个会话才开始；132 个开放 issue。
