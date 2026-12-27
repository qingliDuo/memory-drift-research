# CompactBench

- 仓库：https://github.com/compactbench/compactbench
- 许可证：Apache-2.0（原件见 [LICENSE](./LICENSE)）
- 快照：v0.3.0 · 12★ / 2 fork / 1 open issue · Python ≥3.11 · 创建 2026-04-17 · 最近推送 2026-12-25
- 规模：约 1.46 万行 Python、56 个测试文件

## 定位

上下文压缩层的专用评测基准（不是运行时解决方案）。

## 核心机制

- 给 compactor 一段长对抗对话 → 多轮压缩（第 0 轮给全量 turns，之后只给上一轮 artifact + 新增 turns）→ 固定 reader 模型回答结构化问题，机械评分 + 置信区间，无 LLM 裁判。
- `--controls` 给出上限（全上下文）与下限（空）。
- 8 类失败家族：buried_constraint、decision_override、entity_confusion、reference_resolution、numeric_precision、conditional_scope、task_continuity、provenance_authority。
- 内置方法：naive-summary、sectioned-summary、structured-state、hierarchical-summary、hybrid-ledger、extractive、anthropic-compaction、codex-cli、langchain-summarization，以及 oracle/null/truncate-last-n 对照。
- 套件：starter / practice / drills / 隐藏 Elite；provider 覆盖 Anthropic、OpenAI 兼容、Groq、Google、Ollama；有 LangChain/LlamaIndex 集成。

## 覆盖的漂移

- 压缩失真：直接评测。
- 其余：不涉及（task_continuity 家族可间接测任务连续性）。

## 短板

极新（12★、1 个 issue）；排行榜暂无第三方参与；需要自备模型 key。
