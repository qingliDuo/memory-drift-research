# Memori

- 仓库：https://github.com/MemoriLabs/Memori
- 许可证：Apache-2.0（原件见 [LICENSE](./LICENSE)；GitHub 识别为 NOASSERTION，商用前建议人工核对）
- 快照：v3.3.7 · 19,110★ / 4,901 fork / 78 open issues · Python + Rust 核心 · 创建 2025-07-24 · 最近推送 2026-10-03
- 规模：约 1.8 万行 Python、153 个测试文件

## 定位

SDK 式、LLM 无关的 agent 记忆层，强调 attribution（实体 + 进程）。

## 核心机制

- 拦截 LLM 调用 → `Manager.execute()` 去掉 system 消息 → 本地 `Writer` 或 cloud API 二选一。
- 必须设置 `attribution(entity_id, process_id)`，否则不会生成记忆。
- session 管理：`new_session` / `set_session`。
- 本地依赖 faiss-cpu、numpy，embedding 走 Rust fastembed 核心；提供 MCP、OpenClaw、Hermes 集成。
- 自述指标：LoCoMo 87% 准确率、平均 721 tokens/查询（约为全上下文的 2.8%）。

## 覆盖的漂移

- 跨会话遗忘：直接解决。
- 压缩失真：部分（结构化抽取）。
- 记忆污染/矛盾：部分（结构化事实）。
- 主题/目标漂移：不涉及。

## 短板

最近推送 2026-10-03（近 3 个月无更新）；attribution 模型强绑定；对比数据为自述。
