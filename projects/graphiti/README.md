# graphiti

- 仓库：https://github.com/getzep/graphiti
- 许可证：Apache-2.0（原件见 [LICENSE](./LICENSE)）
- 快照：graphiti-core v1.0.1 · 33,960★ / 3,526 fork / 616 open issues · Python ≥3.11 · 创建 2024-08-08 · 最近推送 2026-12-25
- 规模：core 约 3.8 万行 Python、106 个测试文件

## 定位

面向 AI Agent 的实时时序知识图谱，专治「事实变了但旧记忆还在」。

## 核心机制

- 双时间字段：`valid_at` / `invalid_at` / `expired_at` / `reference_time`（`graphiti_core/edges.py`）；信息变化时旧关系失效不删除，可查任意时间点。
- 每个实体/关系可溯源到原始 episode。
- 增量构建（`ingestion/`：delta、change_set、phases、scheduler、sqlite_state_store），无需批处理重算。
- 混合检索：语义 + BM25 + 图遍历，预置 RRF / MMR / cross-encoder / node-distance / episode-mentions / community 等 recipe。
- 后端：Neo4j 5.26+（默认）、FalkorDB / FalkorDB Lite、Amazon Neptune、Relate；自带 MCP server 与 REST server。

## 覆盖的漂移

- 跨会话遗忘：直接解决。
- 压缩失真：部分（LLM 抽取 + 溯源）。
- 记忆污染/矛盾：直接解决（失效不删除 + 溯源）。
- 主题/目标漂移：不涉及。

## 短板

616 个开放 issue；需要 LLM 抽取；需部署图数据库。
