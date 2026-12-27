# nautilus-compass

- 仓库：https://github.com/chunxiaoxx/nautilus-compass
- 许可证：Modified MIT（商标条款 + hosted-service 限制，原件见 [LICENSE](./LICENSE)）；行为锚点文件 CC0 1.0（[LICENSE-ANCHORS](./LICENSE-ANCHORS)）
- 快照：763★ / 18 fork / 36 open issues · Python · 创建 2026-04-27 · 最近推送 2026-12-27
- 规模：仓库约 493 MB（含论文 / 证据资产）

## 定位

本地优先的「记忆 + prompt 级漂移检测 + 跨 agent 审计」三合一插件。

## 核心机制

- 本地 BGE-m3 daemon + 三个 hook（UserPromptSubmit → recall + drift_check + profile；PostToolUse → 会话中写入；Stop → 会话总结）+ 17 个 MCP 工具。
- 记忆：写入零 LLM 调用、原文本地嵌入；utterance-routed chunk 检索 + 会话级 BM25+dense RRF 混合。
- 漂移：每个 prompt 与锚点集（25 正 + 35 负真实失败转录）做 BGE-m3 余弦，输出漂移分 + 最近负锚点。
- 治理：跨 agent 契约 + Merkle 完整性审计日志。
- 自述指标：LongMemEval-S P@1 0.890（自复现 mem0 为 0.774）；漂移 held-out AUC 0.83、p95 <50 ms。

## 覆盖的漂移

- 跨会话遗忘：直接解决。
- 压缩失真：部分（写入零 LLM 调用，避免写时压缩）。
- 记忆污染/矛盾：部分（Merkle 审计）。
- 主题/目标漂移：部分（prompt 级漂移检测，不做跨步骤目标追踪）。

## 短板

指标全部自述；Modified MIT 有对外托管限制；安装依赖 bash 脚本 + 本地 daemon，模型冷启动首次 recall 可能到 90 秒。
