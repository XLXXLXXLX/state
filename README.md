# 国家研究知识库（前现代–2026）

本仓库是基于 [`framework/`](./framework/README.md)（Scholar KB Framework）构建的**历史社会学、政治社会学、财政社会学与比较政治研究多层级知识库**，系统梳理“国家”的形成、制度建构、经济干预、强制/意识形态机器与政体形态演变。

## 核心覆盖专题（16 大支柱坐标）

1. **国家起源与现代转型**：国家形成（`CON-state-formation`、`THE-bellicist-state-formation`）、现代国家（`CON-modern-state`、`THE-state-autonomy-and-capacity`、`THE-infrastructural-vs-despotic-power`）。
2. **财政汲取、央地结构与经济介入**：财税体制（`CON-fiscal-taxation-system`、`POL-tax-sharing-reform-1994`）、央地关系（`CON-central-local-relations`、`THE-administrative-subcontracting-and-collusion`、`CON-decentralized-authoritarianism`）、国有经济（`CON-state-owned-economy`、`THE-soft-budget-constraint-and-shortage`、`INS-sasac-state-asset-system`）、宏观调控（`CON-macroeconomic-regulation`、`THE-developmental-state-and-demand-regime`）、生产政体（`CON-production-regime`、`THE-burawoy-factory-regimes`）。
3. **国家内部机器与双重支柱**：国家诸部门（`CON-state-apparatuses-branches`、`INS-bureaucratic-ministries-and-tiaokuai`）、意识形态部门（`CON-ideological-state-apparatus`、`THE-hegemony-and-isa`）、暴力机关（`CON-coercive-state-apparatus`、`INS-military-police-security-organs`）。
4. **政体类型、代议竞争与党国组织**：独裁政体（`CON-authoritarian-regimes`、`THE-comparative-authoritarianism`）、民主制度（`CON-democratic-institutions`、`THE-democratic-transition-and-constraints`）、选举政治（`CON-electoral-politics`、`THE-electoral-systems-and-cleavages`）、党国体制（`CON-party-state-system`、`INS-party-state-nomenklatura-and-committees`）。
5. **一线执行与基层政权末梢**：街头官僚（`CON-street-level-bureaucracy`、`THE-lipsky-street-level-bureaucracy`）、基层治理（`CON-grassroots-governance`、`CAS-grid-and-hotline-grassroots-governance`）。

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
