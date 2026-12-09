# 国家研究知识库（前现代–2026）

本仓库是基于 [`framework/`](./framework/README.md)（Scholar KB Framework）构建的**历史社会学、政治社会学、财政社会学与比较政治研究多层级知识库**，系统梳理“国家”的形成、制度建构、经济干预、强制/意识形态机器与政体形态演变。

## 核心覆盖专题（36 大支柱坐标：基础 16 轴 + 扩展 20 维）

1. **国家起源与现代转型**：国家形成（`CON-state-formation`、`THE-bellicist-state-formation`）、现代国家（`CON-modern-state`、`THE-state-autonomy-and-capacity`、`THE-infrastructural-vs-despotic-power`）、主权与国家间体系（`CON-sovereignty-and-interstate-system`）、帝国体制与边疆治理（`CON-empire-and-frontier-governance`）、殖民与后殖民国家（`CON-colonial-and-postcolonial-state`）、民族主义与国家认同（`CON-nationalism-and-state-identity`）。
2. **财政金融、经济介入与再生产**：财税体制（`CON-fiscal-taxation-system`、`POL-tax-sharing-reform-1994`）、货币主权与央行（`CON-monetary-sovereignty-and-central-bank`）、央地关系（`CON-central-local-relations`、`THE-administrative-subcontracting-and-collusion`、`CON-decentralized-authoritarianism`）、国有经济（`CON-state-owned-economy`、`THE-soft-budget-constraint-and-shortage`、`INS-sasac-state-asset-system`）、宏观调控（`CON-macroeconomic-regulation`、`THE-developmental-state-and-demand-regime`）、福利国家与社会再生产（`CON-welfare-state-and-social-reproduction`）、规制国家（`CON-regulatory-state-and-antitrust`）、土地制度与资源租金（`CON-land-regime-and-resource-rent`）、生产政体（`CON-production-regime`、`THE-burawoy-factory-regimes`）。
3. **国家诸部门、法权、信息与强制机器**：国家诸部门（`CON-state-apparatuses-branches`、`INS-bureaucratic-ministries-and-tiaokuai`）、宪政与法治国家（`CON-constitutionalism-and-rule-of-law`）、司法与检察体系（`CON-judiciary-and-prosecution`）、意识形态部门（`CON-ideological-state-apparatus`、`THE-hegemony-and-isa`）、国家象征权力与礼仪（`CON-symbolic-power-and-state-rituals`）、暴力机关（`CON-coercive-state-apparatus`、`INS-military-police-security-organs`）、国家保密与情报（`CON-state-secrecy-and-intelligence`）、数字国家与算法治理（`CON-digital-state-and-surveillance`）、技术官僚与专家治理（`CON-technocracy-and-expert-rule`）。
4. **政体形态、中介机制与危机重构**：独裁政体（`CON-authoritarian-regimes`、`THE-comparative-authoritarianism`）、民主制度（`CON-democratic-institutions`、`THE-democratic-transition-and-constraints`）、选举政治（`CON-electoral-politics`、`THE-electoral-systems-and-cleavages`）、党国体制（`CON-party-state-system`、`INS-party-state-nomenklatura-and-committees`）、法团主义与国家—社会中介（`CON-corporatism-and-state-society-mediation`）、官僚腐败与反腐政治（`CON-corruption-rent-seeking-and-anticorruption`）、国家崩溃与失败国家（`CON-state-breakdown-and-collapse`）、革命与国家重构（`CON-revolution-and-state-reconstruction`）、紧急状态与危机治理（`CON-emergency-state-and-crisis-governance`）。
5. **公民边界、一线执行与基层末梢**：公民身份与户籍治理（`CON-citizenship-hukou-and-demography`）、街头官僚（`CON-street-level-bureaucracy`、`THE-lipsky-street-level-bureaucracy`）、基层治理（`CON-grassroots-governance`、`CAS-grid-and-hotline-grassroots-governance`）。

## 核心入口文档

- **项目配置**：[`kb_config.yaml`](./kb_config.yaml)
- **双模态与多 Agent 编排总纲**：[`AGENTS.md`](./AGENTS.md)
- **通用框架文档**：[`framework/README.md`](./framework/README.md)
- **L0 宏观分期总览**：[`timeline/L0_macro_epochs.md`](./timeline/L0_macro_epochs.md)
- **概念系谱排雷总表**：[`glossary/CONCEPT_GENEALOGY_INDEX.md`](./glossary/CONCEPT_GENEALOGY_INDEX.md)
- **定量微序列与口径警示**：[`data/README.md`](./data/README.md)
- **已入库文献目录**：[`sources/LITERATURE_CATALOG.md`](./sources/LITERATURE_CATALOG.md)
- **待寻文献与档案愿望单**：[`BIBLIOGRAPHY_WISHLIST.md`](./BIBLIOGRAPHY_WISHLIST.md)

## 常用命令（Linux `.venv/bin/python`）

```bash
# 1. 扫描 inbox/ 原始文献并更新清单
.venv/bin/python scripts/kb.py scan-inbox --write

# 2. 拆解 PDF / EPUB / DOCX / DjVu 文献（保留页码锚点）
.venv/bin/python scripts/extract_book.py --input inbox/<file> --out-dir sources/<category>/<slug>

# 3. FTS5 全语料章节定位雷达
.venv/bin/python scripts/kb.py locate-chapters "关键词" --top 8

# 4. 动态编译防偏斜 1-Hop 上下文包
.venv/bin/python scripts/kb.py pack CON-state-formation CON-modern-state

# 5. 全量同步译名表、2.2 时效边表、时间线并执行图谱体检
.venv/bin/python scripts/sync_graph_and_packs.py

# 6. 运行 B1–B5 基准健康度与回归门禁
.venv/bin/python benchmarks/run_benchmarks.py check-health
.venv/bin/python benchmarks/run_benchmarks.py run --save-baseline init_v1
```
