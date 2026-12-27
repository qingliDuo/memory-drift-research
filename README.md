# memory-drift-research

AI Agent 的「记忆漂移」与「主题漂移」：7 个开源项目的源码级对比。

- 调研快照：2026-12-27
- 关注场景：编码/办公 Agent 长任务、知识库与跨会话记忆
- 关注问题：记忆漂移（长上下文遗忘/失真、压缩失真、记忆污染、跨会话不一致）+ 主题漂移（对话跑题、任务目标偏移、多 Agent 发散）
- 调研方法：GitHub REST API 元数据 + 下载源码包实读（manifest、核心模块、测试数量）

## 目录

- [一、总览](#一总览)
- [二、项目速览](#二项目速览)
- [三、漂移覆盖矩阵](#三漂移覆盖矩阵)
- [四、选型建议](#四选型建议)
- [五、来源](#五来源)
- [六、项目目录索引](#六项目目录索引)

## 一、总览

| # | 项目 | Star / Fork / Issue | 语言 | 许可证 | 代码与测试规模 | 最近推送 |
|---|---|---|---|---|---|---|
| 1 | [claude-mem](https://github.com/thedotmack/claude-mem) v17.21.0 | 124,301 / 10,998 / 132 | TypeScript (Bun) | Apache-2.0 | 1,303 个 TS 源文件，2,259 个测试文件 | 2026-12-27 |
| 2 | [graphiti](https://github.com/getzep/graphiti) v1.0.1 | 33,960 / 3,526 / 616 | Python ≥3.11 | Apache-2.0 | core 约 3.8 万行，106 个测试文件 | 2026-12-25 |
| 3 | [Letta](https://github.com/letta-ai/letta) → [letta-code](https://github.com/letta-ai/letta-code) v0.34.125 | letta 25,838★ → letta-code 4,084 / 508 / 39 | TypeScript (Bun) | Apache-2.0 | letta-code：1,479 源文件，557 测试文件 | 2026-12-27 |
| 4 | [Memori](https://github.com/MemoriLabs/Memori) v3.3.7 | 19,110 / 4,901 / 78 | Python + Rust 核心 | Apache-2.0（GitHub 识别为 NOASSERTION） | 约 1.8 万行，153 个测试文件 | 2026-10-03 |
| 5 | [CompactBench](https://github.com/compactbench/compactbench) v0.3.0 | 12 / 2 / 1 | Python ≥3.11 | Apache-2.0 | 约 1.46 万行，56 个测试文件 | 2026-12-25 |
| 6 | [Context Guard](https://github.com/dividehex/context-guard) v0.4.0 | 3 / 0 / 0 | Rust | MIT | 40 个 `.rs` 文件 + fixtures 测试 | 2026-10-15 |
| 7 | [nautilus-compass](https://github.com/chunxiaoxx/nautilus-compass) | 763 / 18 / 36 | Python | Modified MIT + CC0 锚点 | 仓库约 493 MB（含论文/证据资产） | 2026-12-27 |

## 二、项目速览

### 1. claude-mem — 编码 Agent 跨会话记忆

- 仓库：https://github.com/thedotmack/claude-mem
- **机制**：agent hooks（SessionStart / UserPromptSubmit / PreToolUse / PostToolUse / Stop / SessionEnd 等）把工具活动交给本地 Bun worker；第二个「观察者」模型把活动写成 observations、会话结束写 summary；存进 `~/.claude-mem/claude-mem.db`（SQLite，含语义 + 关键词索引）；下次会话 SessionStart 注入紧凑索引，详情按需通过 MCP 三步取：`search`（约 50–100 tokens/条）→ `timeline` → `get_observations`（约 500–1,000 tokens/条）。
- **适配**：Claude Code、Codex、Cursor、OpenCode 等，每种 agent 一个 adapter（`src/cli/adapters/`）。
- **亮点**：测试规模在 7 个里最大；记忆注入有预算控制（`ContextBudget`、`TokenCalculator`）；支持 `/learn-codebase` 预学习仓库。
- **短板**：依赖第二个模型做压缩（token 成本 + 压缩失真无评测兜底）；迭代极快（v17）、仓库 1.28 GB；记忆注入从第二个会话才开始；不做主题/目标漂移检测；132 个开放 issue。

### 2. graphiti — 时序知识图谱

- 仓库：https://github.com/getzep/graphiti
- **机制**：双时间字段 `valid_at` / `invalid_at` / `expired_at` / `reference_time`（`graphiti_core/edges.py`）；信息变化时旧关系失效不删除，可查询任意时间点的事实；每个实体/关系可溯源到原始 episode；增量构建（`ingestion/` 下有 delta、change_set、phases、scheduler、sqlite_state_store），不用批处理重算。
- **检索**：语义 + BM25 + 图遍历混合，预置 RRF / MMR / cross-encoder / node-distance / episode-mentions / community 等多套 recipe（`search/search_config_recipes.py`）。
- **部署**：默认 Neo4j 5.26+，可选 FalkorDB、嵌入式 FalkorDB Lite、Amazon Neptune、Relate；自带 MCP server 和 REST server。
- **短板**：616 个开放 issue；需要 LLM 做实体/关系抽取；要部署图数据库；不涉及对话跑题/目标漂移。

### 3. Letta → letta-code — 状态化、自改进 agent 运行时

- 仓库：https://github.com/letta-ai/letta （主仓已迁移）→ 当前源码 https://github.com/letta-ai/letta-code
- **注意**：`letta-ai/letta` 的 main 分支现在只剩 12 个文件（README、AGENTS 等），README 明确说明当前源码在 `letta-ai/letta-code`，V1 API server 退到 `archive` 分支。
- **机制**：memory blocks（agent 自己改写系统提示里的记忆块）+ **MemFS**（所有上下文含记忆块用 git 追踪，可同步到自定义 GitHub 仓库）+ `/sleeptime` 周期性 dreaming 整理 + `/search` 跨消息/跨 agent 检索 + skills、subagents、channels、crons。
- **快速开始**（摘自官方 README）：
  ```bash
  npm install -g @letta-ai/letta-code
  letta
  ```
- **短板**：架构观点强、接入成本高；agent 自改记忆有污染风险（靠 git 历史和约束审计兜底）；活跃仓 4,084★（老仓 25.8k★ 已不代表代码量）；Windows 自动 dreaming 默认关闭。

### 4. Memori — SDK 式记忆层

- 仓库：https://github.com/MemoriLabs/Memori
- **机制**：拦截 LLM 调用 → `Manager.execute()` 去掉 system 消息 → 本地 `Writer` 或 cloud API 二选一；必须设置 `attribution(entity_id, process_id)`，否则不会生成记忆；有 session 管理（`new_session` / `set_session`）；本地依赖 faiss-cpu、numpy，embedding 走 Rust fastembed 核心。
- **指标（自述）**：LoCoMo 87% 准确率、平均 721 tokens/查询（约为全上下文的 2.8%）。
- **亮点**：接入最轻；提供 MCP、OpenClaw、Hermes 集成；本地/云端双模式。
- **短板**：最近推送 2026-10-03（近 3 个月未动）；attribution 模型强绑定；GitHub 许可证识别为 NOASSERTION（LICENSE 正文为标准 Apache-2.0，商用前建议人工核对）；对标数据为自述。

### 5. CompactBench — 上下文压缩层基准

- 仓库：https://github.com/compactbench/compactbench
- **机制**：给 compactor 一段长对抗对话 → 多轮压缩（第 0 轮给全量 turns，之后只给上一轮 artifact + 新增 turns）→ 固定 reader 模型回答结构化问题，机械评分 + 置信区间，**无 LLM 裁判**；`--controls` 给出上限（全上下文）和下限（空）。
- **8 类失败家族**：buried_constraint、decision_override、entity_confusion、reference_resolution、numeric_precision、conditional_scope、task_continuity、provenance_authority。
- **内置方法**：naive-summary、sectioned-summary、structured-state、hierarchical-summary、hybrid-ledger、extractive、anthropic-compaction、codex-cli、langchain-summarization，以及 oracle / null / truncate-last-n 对照；provider 覆盖 Anthropic、OpenAI 兼容、Groq、Google、Ollama；有 LangChain / LlamaIndex 集成和 Hugging Face 数据集。
- **快速开始**（摘自官方 README）：
  ```bash
  pip install 'compactbench[providers]'
  export COMPACTBENCH_ANTHROPIC_API_KEY=...
  compactbench run --method built-in:hybrid-ledger --suite starter \
                   --provider anthropic --model claude-haiku-5-5 --controls
  compactbench score --results results.jsonl
  ```
- **短板**：极新（12★、1 个 issue），排行榜暂无第三方参与，方法要自备模型 key。

### 6. Context Guard — 带外健康分

- 仓库：https://github.com/dividehex/context-guard
- **机制**：从 LiteLLM 代理、Claude Code transcript、Codex rollout、opencode TUI 读会话流 → SQLite → 每条回复打 0–100 健康分；**不向模型上下文注入任何 token**。
- **9 个信号及默认扣分**（`src/config.rs`）：context_70 −5、context_80 −10、context_90 −20、repeated_tool_call −5、response_loop −5、known_value_drift −15、tool_result_without_call −20、tool_call_id_reference_unknown −25、suspicious_identifier −5。
- **亮点**：纯确定性、可解释、可复现；Rust 单二进制 + SQLite；带解释页、Prometheus 指标、HTTP API；对 Claude Code 的 compaction 摘要做了特殊处理（不当成已知事实）。
- **短板**：极早期（3★、0 fork、最后推送 2026-10-15）；`known_value_drift` 是「说错已声明事实」的检测，不是任务目标漂移；README 自述 Claude Code transcript 格式官方可能变。

### 7. nautilus-compass — 记忆 + prompt 级漂移 + 审计

- 仓库：https://github.com/chunxiaoxx/nautilus-compass
- **机制**：本地 BGE-m3 daemon + 三个 hook（UserPromptSubmit → recall + drift_check + profile；PostToolUse → 会话中写入；Stop → 会话总结）+ 17 个 MCP 工具（`ingest_obs`、`recall`、`drift_check`、`drift_history`、`feedback_log` 等）。
- **记忆**：写入零 LLM 调用、原文本地嵌入；utterance-routed chunk 检索 + 会话级 BM25+dense RRF 混合；自述 LongMemEval-S P@1 0.890（自己复现的 mem0 为 0.774）。
- **漂移**：每个 prompt 与锚点集（25 正 + 35 负真实失败转录）做 BGE-m3 余弦相似度，输出漂移分 + 最近负锚点；自述 held-out AUC 0.83、p95 <50 ms、生产触发率 0.5%。
- **治理**：跨 agent 契约 + Merkle 完整性审计日志。
- **快速开始**（摘自官方 README）：
  ```bash
  git clone https://github.com/chunxiaoxx/nautilus-compass ~/.claude/plugins/nautilus-compass
  bash ~/.claude/plugins/nautilus-compass/install.sh
  bash ~/.claude/plugins/nautilus-compass/daemon_start.sh
  ```
- **短板**：指标全部自述（含自己复现的对比）；许可证是 Modified MIT（带商标条款和 hosted-service 限制，对外提供托管服务前要读条款）；安装依赖 bash 脚本 + 本地 daemon，模型冷启动首次 recall 可能到 90 秒；漂移是 prompt 级黑盒锚点匹配，不做跨步骤目标追踪。

## 三、漂移覆盖矩阵

| 漂移现象 | claude-mem | graphiti | letta-code | Memori | CompactBench | Context Guard | nautilus-compass |
|---|---|---|---|---|---|---|---|
| 长上下文遗忘/失真 | ● 跨会话索引注入 | ● 增量图谱+混合检索 | ● 记忆块+检索 | ● 结构化记忆 | ○ | ◐ 上下文压力告警 | ● 本地检索 |
| 压缩失真 | ◐ LLM 观察压缩，无评测 | ◐ LLM 抽取+溯源 | ◐ 自总结/dreaming | ◐ 结构化抽取 | ● 专门评测 | ◐ 识别压缩摘要 | ◐ 写入零 LLM 调用 |
| 记忆污染/矛盾 | ○ 无冲突解决 | ● 失效不删除+溯源 | ◐ git 可回滚 | ◐ 结构化事实 | ○ | ◐ 事实矛盾检测 | ◐ Merkle 审计 |
| 跨会话不一致 | ● | ● | ● MemFS 跨机同步 | ● | ○ | ○ | ● 跨 agent 契约 |
| 对话跑题/目标漂移 | ○ | ○ | ○ | ○ | ○（只测 task_continuity） | ◐ 事实漂移/循环，非目标级 | ◐ prompt 级漂移 |

图例：● 直接解决　◐ 部分覆盖　○ 不涉及

## 四、选型建议

> 以下为分析建议，非事实陈述。

1. **编码 Agent 长任务（Claude Code / Codex / Cursor）**
   - 跨会话记忆：优先 `claude-mem`（适配最全、测试最厚），或 `nautilus-compass`（更轻、写入不调 LLM、顺带漂移检测）。
   - 实时健康监控：`context-guard`（零上下文开销、确定性打分），作为 `claude-mem` 的补充而不是替代。
   - 想一个插件全包：`nautilus-compass`，但要先小范围验证其自述指标和 Windows 部署体验。
2. **知识库 / 跨会话事实**
   - 事实随时间变化、需要溯源与矛盾处理：`graphiti`（双时间失效模型是 7 个里最严谨的），接受图数据库运维成本。
   - 想快速嵌入现有应用：`Memori`（attribution + session 模型清晰），注意其近 3 个月无推送。
   - 长生命周期、要人格/经验累积的 agent：`letta-code`，不要再看旧 `letta` 主仓。
3. **压缩策略验收**
   - 用 `CompactBench` 跑你当前方案，和内置的 `anthropic-compaction`、`codex-cli`、`hybrid-ledger` 对比，重点看 `task_continuity`、`decision_override`、`provenance_authority` 三类。
4. **组合方案**
   - 编码 Agent：`claude-mem`（记忆）+ `context-guard`（实时告警）。
   - 知识库：`graphiti`（事实层）+ `CompactBench`（验证会话压缩）。
   - 一体方案：`nautilus-compass`（记忆 + prompt 漂移 + 审计），并留意 Modified MIT 条款。
5. **共同短板**：这 7 个里没有任何一个做「跨步骤的目标锚定漂移纠正」——漂移检测只到 prompt/事实级。目标级方案仍只有 `intent-drift-skill`、`MINDLAS`、`djinn` 等小项目（均 <50★），需要自担风险。`CompactBench`、`context-guard` 都是个位数 star 的新项目，建议先在非关键路径试用。

## 五、来源

1. GitHub · thedotmack/claude-mem · 最近推送 2026-12-27 · https://github.com/thedotmack/claude-mem
2. GitHub · getzep/graphiti · 最近推送 2026-12-25 · https://github.com/getzep/graphiti
3. GitHub · letta-ai/letta · 最近推送 2026-10-18 · https://github.com/letta-ai/letta
4. GitHub · MemoriLabs/Memori · 最近推送 2026-10-03 · https://github.com/MemoriLabs/Memori
5. GitHub · compactbench/compactbench · 最近推送 2026-12-25 · https://github.com/compactbench/compactbench
6. GitHub · dividehex/context-guard · 最近推送 2026-10-15 · https://github.com/dividehex/context-guard
7. GitHub · chunxiaoxx/nautilus-compass · 最近推送 2026-12-27 · https://github.com/chunxiaoxx/nautilus-compass
8. GitHub · letta-ai/letta-code · 最近推送 2026-12-27 · https://github.com/letta-ai/letta-code
9. arXiv · Memori LoCoMo benchmark paper (2603.19935) · 2026 · https://arxiv.org/abs/2603.19935
10. GitHub REST API · 7 个仓库元数据（stars/forks/issues/license/pushed_at）· 快照时间 2026-12-27 · https://api.github.com/repos/

## 六、项目目录索引

轻量索引（只含链接、元数据、上游 LICENSE 原件与要点说明，不复制源码），详见 [projects/README.md](./projects/README.md)。

- [claude-mem](./projects/claude-mem/README.md)
- [graphiti](./projects/graphiti/README.md)
- [letta-code](./projects/letta-code/README.md)
- [memori](./projects/memori/README.md)
- [compactbench](./projects/compactbench/README.md)
- [context-guard](./projects/context-guard/README.md)
- [nautilus-compass](./projects/nautilus-compass/README.md)
