# Context Guard

- 仓库：https://github.com/dividehex/context-guard
- 许可证：MIT（原件见 [LICENSE](./LICENSE)）
- 快照：v0.4.0 · 3★ / 0 fork / 0 open issues · Rust · 创建 2026-09-12 · 最近推送 2026-10-15
- 规模：40 个 `.rs` 文件 + fixtures 测试

## 定位

带外（out-of-band）的 LLM 会话健康监控，不向模型上下文注入任何 token。

## 核心机制

- 读取 LiteLLM 代理、Claude Code transcript、Codex rollout、opencode TUI 的会话流 → SQLite。
- 每条回复打 0–100 健康分，9 个信号及默认扣分：context_70 −5、context_80 −10、context_90 −20、repeated_tool_call −5、response_loop −5、known_value_drift −15、tool_result_without_call −20、tool_call_id_reference_unknown −25、suspicious_identifier −5。
- 纯确定性、可解释、可复现；带解释页、Prometheus 指标、HTTP API（axum）。
- 对 Claude Code 的 compaction 摘要做了特殊处理，不当成已知事实。

## 覆盖的漂移

- 上下文压力/遗忘：部分（告警）。
- 记忆污染：部分（known_value_drift 检测已声明事实被说错）。
- 主题/目标漂移：部分（事实漂移 + 循环/重复调用，不是目标级）。
- 跨会话：不涉及。

## 短板

极早期（3★、0 fork、最后推送 2026-10-15）；Claude Code transcript 格式官方可能变。
