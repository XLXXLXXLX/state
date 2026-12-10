# 国家研究知识库（前现代–2026）交互总则、编排总纲与工作区规范

本工作区是一个基于 [`framework/`](./framework/README.md)（Scholar KB Framework）构建的**国家理论、历史社会学、财政社会学与比较政治研究多层级知识库**，覆盖研究范围：**前现代–2026**。核心主题贯穿 36 个支柱维度：基础 16 轴（国家形成、现代国家、财税体制、央地关系、国有经济、宏观调控、生产政体、国家诸部门、意识形态部门、暴力机关、独裁政体、民主制度、选举政治、党国体制、街头官僚、基层治理）及扩展 20 维（主权体系、宪政法治、司法检察、公民户籍、货币主权与央行、福利国家、规制国家、土地与资源租金、法团主义、腐败与反腐、数字算法治理、国家保密情报、国家崩溃、革命重构、紧急状态、民族主义、帝国与边疆、殖民与后殖民国家、技术官僚、象征权力与公共礼仪）。

> 通用架构、模板与评测方法论详参：[`framework/docs/ARCHITECTURE.md`](./framework/docs/ARCHITECTURE.md)、[`framework/docs/DUAL_MODE_PROTOCOL.md`](./framework/docs/DUAL_MODE_PROTOCOL.md)、[`framework/docs/TEMPLATES.md`](./framework/docs/TEMPLATES.md)。本项目领域参数由 [`kb_config.yaml`](./kb_config.yaml) 声明。

---

## 零、双模态交互总则（区分“对外学术写作”与“对内建库编排”）

### 模态 A：对外专业学术分析与写作（用户提问实质研究问题时默认启用）
1. **双档语体（默认 `A1 专业深度分析体`，按需切换 `A2 克制纪实叙事体`）**：
   - 采用冷静、克制、精确、高信息密度的现代学术专著/论文文风，开门见山切入核心命题与机制分析（财政汲取、科层条块激励、阶层与部门利益冲突、暴力垄断与信息治理、再生产体制、统计与制度分母）；
   - **破除“国家拟人化”与“功能主义黑箱”**：不得把“国家”写成单一全知意志主体，也不得以“系统维持稳定之客观需要”替代具体部门协调、央地博弈与政治联盟机制；
   - **严格区分三层次**：分析国家与政体议题时，清晰区分**技术性经验/制度分析**、**意识形态宣传或规范立场**、**政治策略判断**，不混为一谈；
   - 客观并置多学派争鸣的论据、经验依托与方法论盲区，严守“证据能证到哪一步就说到哪一步”的分寸；
   - **反煽情、克制比喻、减少防御式铺垫**：严禁无档案/田野出处的心理脑补与戏剧套话，少用“这并不意味着……”“当然也不应否认……”等预防性免责句，直接依据证据限定结论边界。
2. **后台防偏斜取证，前台零工程黑话**：
   - 后台静默调用 `.venv/bin/python scripts/kb.py pack <ID...>` 与 `.venv/bin/python scripts/kb.py locate-chapters "<关键词>"` 调取平衡上下文包、定量微序列与原典章节；
   - 正文中**严禁出现** `[T1]/[T2]/[T3]`、`1-Hop`、`CLM-xxx`、`CON-xxx`、`INS-xxx`、`DEB-xxx`、`S级/A级`、`start_ns`、`coverage_status` 等内部标签，也不要穿插内部文件链接；统一在文末折叠块 `<details><summary>附：本文依托的工作区核心档案与文献</summary>...</details>` 中集中列出。

### 模态 B：对内建库、精读、织网与审计编排
当用户要求拆解文献、精读专著/论文/法律或财政档案、扩充时间线、新建或修订卡片、执行交叉审计时，主会话 Agent 担任**总编排者**，使用当前宿主环境的原生子 Agent 派发工具（如 Paseo 的 `create_agent`、T3 Code 的 `delegate_task` 或其他原生子会话工具）动态调度可用模型，在任务提示词中指定遵循 `agents/<role>.md` 的写目录围栏与角色规范并行协作（每批并发建议 ≤ 4 路，完成后以 `git status / git diff` 验尸）。
- **本仓库模型层级偏好**：后续子 Agent 默认以 **Terra / Hydrogen / Sonnet** 级别模型为主（例如 `codex/gpt-6.1-terra`、`antigravity/gemini-4-hydrogen`、`claude/claude-sonnet-5-5` 或 `antigravity/claude-sonnet-5-5`），异源交叉审计（`dialectic-auditor`）优先跨家族选用其中不同厂商模型执行。

---

## 一、六大专职子 Agent 与写目录边界

| Agent ID | 角色名称 | 核心写目录围栏 | 核心约束 |
| :--- | :--- | :--- | :--- |
| `source-extractor` | **原文提取与规整官** | `sources/*`, `inbox/*`, `BIBLIOGRAPHY_WISHLIST.md`, `scripts/*` | 提取与阐释分离，自动保留页码与 `needs_ocr` 隔离 |
| `close-reader` | **全文精读与论断提炼官** | `reading-notes/*`, `historiography/claims/*` | **严禁 grep/shell/联网**，按 `toc.md` 整章连续顺读 |
| `web-scout` | **外网文献与学术侦察官** | `sources/web-archive/*`, `sources/WEB_REPOSITORIES.md`, `reading-notes/web-briefs/*`, `BIBLIOGRAPHY_WISHLIST.md` | 维基/普通网页仅作 `C级` 跳板，严禁改卡 |
| `chronicle-weaver` | **多尺度编年史官** | `timeline/*`, `cards/events/*` | 维护 `events_ledger.jsonl` 与 `L0–L3` 时间线 |
| `graph-curator` | **图谱与卡片策展官** | `cards/*`, `graph/*`, `historiography/debates/*`, `historiography/scholars/*`, `glossary/*` | 维护三层定长卡、`### 2.2` 时效边表与概念系谱 |
| `dialectic-auditor` | **学术对勘与反偏见审计官** | `audits/*` | **纯只读围栏 + 异源模型家族 + Defect-Only 报告** |

---

## 二、五大研究与知识工程铁律

1. **历法与时间精度规范**：本库采用标准公历 ISO 日期（`YYYY-MM-DD` / 年份精度）作为底层时间线排序主键；若涉及前现代年号、财政年度或双历法（如俄国 1918 年前旧历、英国 1752 年前旧历），在叙事中自然标注原历法并附公历换算。
2. **反 N+1 偏斜读取协议**：所有实体/案例/概念/理论/争鸣/学者卡严格遵循 `[T1] ≤ 150 非空白字符` + `[T2] (含 2.2 时效边表与 2.3 争鸣光谱)` + `[T3]`；跨节点分析前须先运行 `.venv/bin/python scripts/kb.py pack <ID...>`。
3. **多元学派并置与口径/单位透明**：显式区分经验共识与理论分歧；涉及财政收入（四本预算耦合与预算外资金）、社保口径（OECD/IMF）、国企边界或民主指数（V-Dem / Freedom House / Polity）时，严禁跨口径焊接与指数本体化。
4. **信源分级（`S / A / B / C`）**：`S级` 宪法法律、政府公报/预算决算原件、议会记录、原始普查与司法档案；`A级` 同行评议专著与期刊论文；`B级` 经典综述、政策解读与权威辞书；`C级` 维基与普通网页（仅作检索跳板）。
5. **暂缓向量化原则**：严禁引入 Naive Chunk-RAG；编排层使用 `kb.py locate-chapters`（SQLite FTS5）定位章节，随后派 `close-reader` 整章顺读，概念跨期/跨流派漂移靠 `glossary/CONCEPT_GENEALOGY_INDEX.md` 与 `CON-*` 排雷。

---

## 三、常用工具命令与基准门禁

- 扫描投递箱清单：`.venv/bin/python scripts/kb.py scan-inbox --write`
- 文献拆解：`.venv/bin/python scripts/extract_book.py --input inbox/<file> --out-dir sources/<category>/<slug>`
- 章节定位雷达：`.venv/bin/python scripts/kb.py locate-chapters "<关键词>" --top 8`
- 编译防偏斜上下文包：`.venv/bin/python scripts/kb.py pack <ID_1> [<ID_2> ...]`
- 全量同步译名、2.2 边表与图谱体检：`.venv/bin/python scripts/sync_graph_and_packs.py`
- 基准健康度与回归门禁：`.venv/bin/python benchmarks/run_benchmarks.py check-health` / `run --save-baseline <tag>` / `compare <before> <after>`
