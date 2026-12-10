# Wave 2（改革开放后中国现代国家）全维度辩证审计报告（Defect-Only）

- **同源受限声明**：**`同源受限（无异构可用模型，由独立上下文 gemini-4-hydrogen 执行交叉核查）`**（因 `codex` 额度至 2026-12-11 01:47 恢复且 `claude` 当前均受限，本次审计由同属 Gemini 家族之独立 `dialectic-auditor` 上下文按只读围栏执行全量原文核验、外键/脚本体检与辩证审校）。
- **审计对象**：Wave 2（改革开放后中国现代国家，1978–2026）全套产物——26 张新建 `CLM-*` 论断卡（13 部已精读文献）、4 张新建 `EVT-*` 事件卡、9 张新建与 4 张更新 `SCH-*` 学者卡、`timeline/L2_chronicles/L2_post_reform_chinese_modern_state_1978_2026.md`、`timeline/L1_milestones/L1_state_evolution_backbone.md`、`timeline/events_ledger.jsonl`、8 篇更新 `DEB-*` 争鸣卡（含跨库关联检查之未改写 `DEB-*`）、`glossary/CONCEPT_GENEALOGY_INDEX.md` 第五节、35 张更新概念/理论/制度/政策/个案卡、全库 8 册未精读专著与待入库国内文献状态诚实性，以及 `benchmarks/run_benchmarks.py` 健康与对比门禁。
- **审计基准日**：`2026-12-10`（Git HEAD `f9b64f0` + 工作区变更 121 项）
- **结论汇总**：**P0 = 3 项**（P0-1 涉 3 文件 4 处；P0-2 涉 16 文件 34 处；P0-3 涉 10 文件 19 处通配符） · **P1 = 3 项**（P1-1 涉 1 处；P1-2 涉 4 处；P1-3 涉 1 文件 2 处） · **P2 = 3 项**；其余全部已核查维度明确标注 **`0 缺陷`**。

---

## 一、P0 级缺陷清单（人物姓名混同 / 正式 `CLM-*` 外键遗漏 / 通配符破坏 `kb.py pack`）

### P0-1：学术译名与人物混淆——将“蔡欣怡（Kellee S. Tsai）”与“蔡晓莉（Lily L. Tsai）”混用，且 `SCH-tsai-lily.md` 错误注册“蔡欣怡”为别名

- **核验依据**：
  - `historiography/scholars/SCH-tsai-lily.md:4, 6`：学者为 **Lily L. Tsai（蔡晓莉）**，MIT 政治学者，代表作 *Accountability Without Democracy* (2007)。
  - `historiography/scholars/SCH-naughton-barry-tsai-kellee.md:4, 6`：合编 *State Capitalism, Institutional Adaptation, and the Chinese Miracle* (2015) 之作者为 **Barry Naughton & Kellee S. Tsai（巴里·诺顿与蔡欣怡）**。
  - 当前 `SCH-tsai-lily.md:7` 将 `"蔡欣怡"` 写入 `aliases`，且 `CON-party-state-system.md` 与 `CON-state-apparatuses-branches.md` 在引述 `CLM-naughton-tsai-2015-*` 时均错写成“诺顿—蔡晓莉”。
- **Exact Paths & Target → Replacement**（共 3 文件 4 处）：
  1. **`historiography/scholars/SCH-tsai-lily.md:7`**：
     - **Target**：`  aliases: ["蔡欣怡", "Lily Tsai"]`
     - **Replacement**：`  aliases: ["Lily Tsai"]`
  2. **`cards/concepts/CON-party-state-system.md:43`**：
     - **Target**：`  - **[适应性韧性与再集中化悖论 / 迪克森、兰德里、诺顿—蔡晓莉、皮克]**：兰德里与诺顿—蔡晓莉论证“下管一级”与“党管核心央企”赋予分权转型强凝聚力（\`CLM-landry-2008-cadre-control-and-decentralization\`、\`CLM-naughton-tsai-2015-sasac-and-party-governance\`）；`
     - **Replacement**：`  - **[适应性韧性与再集中化悖论 / 迪克森、兰德里、诺顿—蔡欣怡、皮克]**：兰德里与诺顿—蔡欣怡论证“下管一级”与“党管核心央企”赋予分权转型强凝聚力（\`CLM-landry-2008-cadre-control-and-decentralization\`、\`CLM-naughton-tsai-2015-sasac-and-party-governance\`）；`
  3. **`cards/concepts/CON-state-apparatuses-branches.md:43`**：
     - **Target**：`  - **[普兰查斯“国家选择性”与“碎片化超规制”实证 / 普兰查斯、杰索普、诺顿—蔡晓莉]**：揭示不同资本与政治集团依托特定部门锚地争夺规则权，使名义独立监管机构屈从于组织、发改与国资系统的超规制角力（\`CLM-naughton-tsai-2015-tiered-state-capitalism\`）。`
     - **Replacement**：`  - **[普兰查斯“国家选择性”与“碎片化超规制”实证 / 普兰查斯、杰索普、诺顿—蔡欣怡]**：揭示不同资本与政治集团依托特定部门锚地争夺规则权，使名义独立监管机构屈从于组织、发改与国资系统的超规制角力（\`CLM-naughton-tsai-2015-tiered-state-capitalism\`）。`

---

### P0-2：Batch A 遗留——多张卡片及 `L2` 仅引用 `RN-xu-2011-fundamental-institutions-china` 或空泛文本，漏引正式 `CLM-xu-2011-*` 论断卡外键（含过时“待拆分”状态）

- **核验依据**：
  - `framework/engine/kb_core.py:54, 458-462`：`cmd_pack` 仅使用 `CLM_ID_PAT = re.compile(r"\bCLM-[A-Za-z0-9_-]+\b")` 从主卡正文提取论断卡并挂载至第 3.1 节 `CLM-* → SCH-*`，**不提取 `RN-*`**。
  - Wave 2 后期已新建 `CLM-xu-2011-rda-and-personnel-control`（M 型属地架构、下管一级、相对绩效锦标赛与 1992–2008 省级履历）及 `CLM-xu-2011-regional-experimentation-and-limits`（地方试验、配额替代法治及多任务/独立司法终极极限），但此前完成的 12 张实体/概念/机构/政策/事件/理论卡、`L2` 专题卷及 2 篇争鸣卡尚未回补该两张正式外键，且 `CON-decentralized-authoritarianism.md:47` 仍残留 `CLM-* 待从札记拆分`。
- **Exact Paths & Target → Replacement**（共 15 文件，精确定位至行）：
  1. **`cards/concepts/CON-authoritarian-regimes.md:32, 47`**：
     - **L32 Target**：``| `CON-decentralized-authoritarianism` | `subnational_variant_of` | 1978–当代 | 借“下管一级”与“无政治输家”双轨晋升化解高分权对威权存续的腐蚀 | `CLM-landry-2008-cadre-control-and-decentralization`, `CLM-landry-2008-promotion-performance-and-tenure`, `RN-xu-2011-fundamental-institutions-china` |``
     - **L32 Replacement**：``| `CON-decentralized-authoritarianism` | `subnational_variant_of` | 1978–当代 | 借“下管一级”与“无政治输家”双轨晋升化解高分权对威权存续的腐蚀 | `CLM-landry-2008-cadre-control-and-decentralization`, `CLM-landry-2008-promotion-performance-and-tenure`, `CLM-xu-2011-rda-and-personnel-control` |``
     - **L47 Target**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L47 Replacement**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）。``
  2. **`cards/concepts/CON-central-local-relations.md:25, 44, 45, 50`**：
     - **L25 Target**：``构成“地区分权威权制（RDA）”（`RN-xu-2011-fundamental-institutions-china`）；``
     - **L25 Replacement**：``构成“地区分权威权制（RDA）”（`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）；``
     - **L44 Target**：``（`RN-xu-2011-fundamental-institutions-china`, `CLM-zhou-lian-2017-administrative-subcontracting`）。``
     - **L44 Replacement**：``（`CLM-xu-2011-rda-and-personnel-control`, `CLM-zhou-lian-2017-administrative-subcontracting`）。``
     - **L45 Target**：``（`CLM-zhou-lian-2017-*`, `RN-xu-2011-fundamental-institutions-china`）；``（注：此处合并修复 P0-3 通配符）
     - **L45 Replacement**：``（`CLM-zhou-lian-2017-administrative-subcontracting`, `CLM-zhou-lian-2017-promotion-tournament-and-limits`, `CLM-xu-2011-rda-and-personnel-control`, `CLM-xu-2011-regional-experimentation-and-limits`）；``
     - **L50 Target**：``Xu（2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`）、``
     - **L50 Replacement**：``Xu（2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）、``
  3. **`cards/concepts/CON-decentralized-authoritarianism.md:25, 42, 47`**：
     - **L25 Target**：``多任务冲突、耕地/环保指标失灵及司法不独立构成其内生极限（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L25 Replacement**：``多任务冲突、耕地/环保指标失灵及司法不独立构成其内生极限（`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）。``
     - **L42 Target**：``许成钢阐明 M 型属地试验与锦标赛何以在缺正式法治下催生增长（`RN-xu-2011-fundamental-institutions-china`），``
     - **L42 Replacement**：``许成钢阐明 M 型属地试验与锦标赛何以在缺正式法治下催生增长（`CLM-xu-2011-rda-and-personnel-control`, `CLM-xu-2011-regional-experimentation-and-limits`），``
     - **L47 Target**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`；`CLM-*` 待从札记拆分）、``
     - **L47 Replacement**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）、``
  4. **`cards/concepts/CON-democratic-institutions.md:25, 34, 41, 47`**：
     - **L25 Target**：``方能把 RDA 无解的多任务冲突转为单任务选举问责（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L25 Replacement**：``方能把 RDA 无解的多任务冲突转为单任务选举问责（`CLM-xu-2011-regional-experimentation-and-limits`）。``
     - **L34 Target**：``| `CON-constitutionalism-and-rule-of-law` | `interdependent_with` | 1789–当代 | 缺乏县级向上独立司法与公民诉讼防卫权，仅办局部选举无法兑现限权问责 | `RN-xu-2011-fundamental-institutions-china`, `CLM-wang-2015-partial-rule-of-law` |``
     - **L34 Replacement**：``| `CON-constitutionalism-and-rule-of-law` | `interdependent_with` | 1789–当代 | 缺乏县级向上独立司法与公民诉讼防卫权，仅办局部选举无法兑现限权问责 | `CLM-xu-2011-regional-experimentation-and-limits`, `CLM-wang-2015-partial-rule-of-law` |``
     - **L41 Target**：``许成钢主张选举与独立司法是破解 RDA 多任务治理困境的制度终解（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L41 Replacement**：``许成钢主张选举与独立司法是破解 RDA 多任务治理困境的制度终解（`CLM-xu-2011-regional-experimentation-and-limits`）。``
     - **L47 Target**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L47 Replacement**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-regional-experimentation-and-limits`）。``
  5. **`cards/concepts/CON-macroeconomic-regulation.md:25, 47`**：
     - **L25 Target**：``1998 年取消银行信贷规模配额（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L25 Replacement**：``1998 年取消银行信贷规模配额（`CLM-xu-2011-regional-experimentation-and-limits`）。``
     - **L47 Target**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`)。``
     - **L47 Replacement**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-regional-experimentation-and-limits`)。``
  6. **`cards/concepts/CON-party-state-system.md:24, 32, 48`**：
     - **L24 Target**：``1992–2008 年高层及新任政治局常委亦均具省级主政履历（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L24 Replacement**：``1992–2008 年高层及新任政治局常委亦均具省级主政履历（`CLM-xu-2011-rda-and-personnel-control`）。``
     - **L32 Target**：``| `CON-decentralized-authoritarianism` | `politically_centralizes` | 1978–当代 | 以党委人事垄断与行政区划调整稳住高度财政分权下的地方精英顺从 | `CLM-landry-2008-cadre-control-and-decentralization`, `RN-xu-2011-fundamental-institutions-china` |``
     - **L32 Replacement**：``| `CON-decentralized-authoritarianism` | `politically_centralizes` | 1978–当代 | 以党委人事垄断与行政区划调整稳住高度财政分权下的地方精英顺从 | `CLM-landry-2008-cadre-control-and-decentralization`, `CLM-xu-2011-rda-and-personnel-control` |``
     - **L48 Target**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L48 Replacement**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`）。``
  7. **`cards/concepts/CON-production-regime.md:24, 46`**：
     - **L24 Target**：``（`CLM-naughton-tsai-2015-sasac-and-party-governance`、`CLM-lee-2007-decentralized-legal-authoritarianism`、`RN-xu-2011-fundamental-institutions-china`）。``
     - **L24 Replacement**：``（`CLM-naughton-tsai-2015-sasac-and-party-governance`、`CLM-lee-2007-decentralized-legal-authoritarianism`、`CLM-xu-2011-regional-experimentation-and-limits`）。``
     - **L46 Target**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L46 Replacement**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-regional-experimentation-and-limits`）。``
  8. **`cards/concepts/CON-state-apparatuses-branches.md:24, 48`**：
     - **L24 Target**：``地方公务员与事业编占比逾 93%（`CLM-zhou-lian-2017-administrative-subcontracting`、`RN-xu-2011-fundamental-institutions-china`）。``
     - **L24 Replacement**：``地方公务员与事业编占比逾 93%（`CLM-zhou-lian-2017-administrative-subcontracting`、`CLM-xu-2011-rda-and-personnel-control`）。``
     - **L48 Target**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`）。``
     - **L48 Replacement**：``Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`）。``
  9. **`cards/concepts/CON-state-owned-economy.md:24, 49`**：
     - **L24 Target**：``至 2005 年净利润回升至 9,580 亿元；`RN-xu-2011-fundamental-institutions-china`），``
     - **L24 Replacement**：``至 2005 年净利润回升至 9,580 亿元；`CLM-xu-2011-regional-experimentation-and-limits`），``
     - **L49 Target**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`)。``
     - **L49 Replacement**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-regional-experimentation-and-limits`)。``
  10. **`cards/events/EVT-1984-cadre-one-level-down-reform.md:31, 39, 44`**：
      - **L31 Target**：``| `CON-decentralized-authoritarianism` | `institutional_foundation_of` | 1984–当代 | 为地区分权威权（RDA）与政治锦标赛提供集中人事锁定与相对绩效边界 | `CLM-landry-2008-cadre-control-and-decentralization`, `CLM-zhou-lian-2017-promotion-tournament-and-limits` |``
      - **L31 Replacement**：``| `CON-decentralized-authoritarianism` | `institutional_foundation_of` | 1984–当代 | 为地区分权威权（RDA）与政治锦标赛提供集中人事锁定与相对绩效边界 | `CLM-landry-2008-cadre-control-and-decentralization`, `CLM-xu-2011-rda-and-personnel-control`, `CLM-zhou-lian-2017-promotion-tournament-and-limits` |``
      - **L39 Target**：``（`CLM-zhou-lian-2017-administrative-subcontracting`, `CLM-zhou-lian-2017-promotion-tournament-and-limits`）。``
      - **L39 Replacement**：``（`CLM-xu-2011-rda-and-personnel-control`, `CLM-zhou-lian-2017-administrative-subcontracting`, `CLM-zhou-lian-2017-promotion-tournament-and-limits`）。``
      - **L44 Target**：``、`RN-xu-2011-fundamental-institutions-china`（`ch02_2_the_fundamental_institution_regionally.md#L640-L738`, pp. 1086–1088）。``
      - **L44 Replacement**：``、`RN-xu-2011-fundamental-institutions-china`（`CLM-xu-2011-rda-and-personnel-control`；`ch02_2_the_fundamental_institution_regionally.md#L640-L738`, pp. 1086–1088）。``
  11. **`cards/institutions/INS-party-state-nomenklatura-and-committees.md:24, 42, 47`**：
      - **L24 Target**：``、`RN-xu-2011-fundamental-institutions-china`、`CLM-zhou-lian-2017-promotion-tournament-and-limits`）。``
      - **L24 Replacement**：``、`CLM-xu-2011-rda-and-personnel-control`、`CLM-zhou-lian-2017-promotion-tournament-and-limits`）。``
      - **L42 Target**：``打破“党务干部被纯技术官僚取代”的线性叙事（`CLM-landry-2008-cadre-control-and-decentralization`, `CLM-landry-2008-promotion-performance-and-tenure`）。``
      - **L42 Replacement**：``打破“党务干部被纯技术官僚取代”的线性叙事（`CLM-landry-2008-cadre-control-and-decentralization`, `CLM-landry-2008-promotion-performance-and-tenure`, `CLM-xu-2011-rda-and-personnel-control`）。``
      - **L47 Target**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`）、``
      - **L47 Replacement**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`）、``
  12. **`cards/policies/POL-tax-sharing-reform-1994.md:25, 48`**：
      - **L25 Target**：``地方预算内收入占比由 1993 年 78.0% 骤降至 1994 年 44.3%（`RN-xu-2011-fundamental-institutions-china`），``
      - **L25 Replacement**：``地方预算内收入占比由 1993 年 78.0% 骤降至 1994 年 44.3%（`CLM-xu-2011-rda-and-personnel-control`），``
      - **L48 Target**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`）、``
      - **L48 Replacement**：``Xu (2011 `W-024`，`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`、`CLM-xu-2011-regional-experimentation-and-limits`）、``
  13. **`cards/theories/THE-administrative-subcontracting-and-collusion.md:32`**：
      - **L32 Target**：``| `CON-decentralized-authoritarianism` | `theoretical_sibling_to` | 2007–当代 | 与许成钢 RDA、李静君 DLA、兰德里双轨晋升及洪源远定向即兴互证央地耦合 | `CLM-landry-2008-promotion-performance-and-tenure`, `CLM-ang-2016-directed-improvisation`, `CLM-lee-2007-decentralized-legal-authoritarianism`, `DEB-central-local-governance-paradox` |``
      - **L32 Replacement**：``| `CON-decentralized-authoritarianism` | `theoretical_sibling_to` | 2007–当代 | 与许成钢 RDA、李静君 DLA、兰德里双轨晋升及洪源远定向即兴互证央地耦合 | `CLM-xu-2011-rda-and-personnel-control`, `CLM-landry-2008-promotion-performance-and-tenure`, `CLM-ang-2016-directed-improvisation`, `CLM-lee-2007-decentralized-legal-authoritarianism`, `DEB-central-local-governance-paradox` |``
  14. **`timeline/L2_chronicles/L2_post_reform_chinese_modern_state_1978_2026.md:18, 82`**：
      - **L18 Target**：``（`RN-xu-2011-fundamental-institutions-china`；`CLM-zhou-lian-2017-administrative-subcontracting`）。``
      - **L18 Replacement**：``（`CLM-xu-2011-rda-and-personnel-control`, `CLM-xu-2011-regional-experimentation-and-limits`, `CLM-zhou-lian-2017-administrative-subcontracting`）。``
      - **L82** 见下文 P0-3 一并补入 `CLM-xu-2011-rda-and-personnel-control`, `CLM-xu-2011-regional-experimentation-and-limits`。
  15. **`historiography/debates/DEB-authoritarian-resilience-and-breakdown.md:21`**：
      - **Target**：``| 威权韧性与内生危机张力 | 黎安友 (2003)、周雪光 (2017) `SCH-zhou-xueguang`, `SCH-xu-chenggang` | ... | —（待专著入库 `W-035`, `W-022`） |``
      - **Replacement**：``| 威权韧性与内生危机张力 | 黎安友 (2003)、周雪光 (2017)、许成钢 (2011) `SCH-zhou-xueguang`, `SCH-xu-chenggang` | ... | `CLM-zhou-xueguang-2017-empire-logic-and-effective-governance`, `CLM-xu-2011-regional-experimentation-and-limits`（黎安友 `W-035` 待入库） |``
  *(附注：`timeline/events_ledger.jsonl:24` `TL-1984-cadre-one-level-down` 亦在 `sources` 中未列 `CLM-xu-2011-rda-and-personnel-control`，建议同步补入。)*

---

### P0-3：在卡片、`DEB-*` 与 `L2` 中使用 `CLM-*-*` 通配符伪外键，导致 `kb.py pack` 截断并生成不存在的僵尸论断 ID

- **核验依据**：实测运行 `.venv/bin/python scripts/kb.py pack CON-central-local-relations`，因 `framework/engine/kb_core.py:54` 正则 `CLM_ID_PAT = re.compile(r"\bCLM-[A-Za-z0-9_-]+\b")` 不含 `*`，所有 `CLM-*-*` 均被截去 `*` 后当成真实论断卡 ID 索引（如直接输出不存在的 `CLM-tilly-1990`）。
- **Exact Paths & Target → Replacement**（全库共 10 文件 19 处通配符，须全部展开为明确 `CLM-*` ID）：
  1. **`cards/concepts/CON-central-local-relations.md:45, 46, 50`**：
     - **L45**：已于 P0-2 第 2 项合并给出替换。
     - **L46 Target**：``（`CLM-zhou-xueguang-2017-*`）；``
     - **L46 Replacement**：``（`CLM-zhou-xueguang-2017-empire-logic-and-effective-governance`, `CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns`）；``
     - **L50 Target**：``周雪光（2017 `W-022`，`RN-zhou-xueguang-2017-institutional-logic`、`CLM-zhou-xueguang-2017-*`）、周飞舟（2012 `W-021`，`RN-zhou-feizhou-2012-yi-li-wei-li`、`CLM-zhou-feizhou-2012-*`）... 2020 `W-054`，`RN-ang-2020-chinas-gilded-age`、`CLM-ang-2020-*`）、Rithmire（2015 `W-064`，`RN-rithmire-2015-land-bargains`、`CLM-rithmire-2015-*`）、O'Brien & Li（2006 `W-040`，`CLM-obrien-li-2006-*`）、``
     - **L50 Replacement**：将 5 处通配符分别展开为具体双卡 ID：`CLM-zhou-xueguang-2017-empire-logic-and-effective-governance`、`CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns`；`CLM-zhou-feizhou-2012-tax-sharing-and-suspension`、`CLM-zhou-feizhou-2012-land-finance-and-trinity`；`CLM-ang-2020-unbundled-corruption-access-money`、`CLM-ang-2020-evolution-of-chinese-corruption`；`CLM-rithmire-2015-state-land-monopoly`、`CLM-rithmire-2015-subnational-land-coalitions`；`CLM-obrien-li-2006-rightful-resistance-mechanism`、`CLM-obrien-li-2006-selective-implementation`。
  2. **`cards/concepts/CON-modern-state.md:44, 49`**：
     - **L44 Target**：``（`CLM-scott-1998-*`, `CLM-hui-2005-*`, `CLM-krasner-1999-*`）；``
     - **L44 Replacement**：``（`CLM-scott-1998-legibility-and-cadastral-mapping`, `CLM-scott-1998-high-modernism-and-metis`, `CLM-hui-2005-state-formation-divergence`, `CLM-krasner-1999-four-meanings-of-sovereignty`）；``
     - **L49 Target**：``（`RN-skocpol-1979-states-and-social-revolutions`、`CLM-skocpol-1979-*`）、Tilly (1990) `W-001`（`RN-tilly-1990-coercion-capital`、`CLM-tilly-1990-*`）、Hui (2005) `W-004`（`RN-hui-2005-war-and-state-formation`、`CLM-hui-2005-*`）、Scott (1998) `W-005`（`RN-scott-1998-seeing-like-a-state`、`CLM-scott-1998-*`）、Krasner (1999) `W-043`（`RN-krasner-1999-sovereignty`、`CLM-krasner-1999-*`）、``
     - **L49 Replacement**：依次展开为各自完整双 ID（`CLM-skocpol-1979-revolutionary-state-building`、`CLM-skocpol-1979-state-autonomy-and-breakdown`；`CLM-tilly-1990-coercion-capital-paths`、`CLM-tilly-1990-war-extraction-bargaining`；`CLM-hui-2005-state-formation-divergence`、`CLM-hui-2005-self-strengthening-vs-balancing`；`CLM-scott-1998-legibility-and-cadastral-mapping`、`CLM-scott-1998-high-modernism-and-metis`；`CLM-krasner-1999-four-meanings-of-sovereignty`、`CLM-krasner-1999-organized-hypocrisy`）。
  3. **`cards/institutions/INS-bureaucratic-ministries-and-tiaokuai.md:46`**：
     - **Target**：``周雪光（2017 `W-022`，`RN-zhou-xueguang-2017-institutional-logic`、`CLM-zhou-xueguang-2017-*`）、周黎安（2017 `W-023`，`RN-zhou-lian-2017-local-governments`、`CLM-zhou-lian-2017-*`）、Naughton & Tsai（2015 `W-065`，`CLM-naughton-tsai-2015-*`）、Ang（2016 `W-068`，`CLM-ang-2016-directed-improvisation`）、O'Brien & Li（2006 `W-040`，`CLM-obrien-li-2006-*`）、``
     - **Replacement**：展开为各自精确 `CLM-*` 双卡 ID（`CLM-zhou-xueguang-2017-empire-logic-and-effective-governance`、`CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns`、`CLM-zhou-lian-2017-administrative-subcontracting`、`CLM-zhou-lian-2017-promotion-tournament-and-limits`、`CLM-naughton-tsai-2015-tiered-state-capitalism`、`CLM-naughton-tsai-2015-sasac-and-party-governance`、`CLM-obrien-li-2006-rightful-resistance-mechanism`、`CLM-obrien-li-2006-selective-implementation`）。
  4. **`cards/theories/THE-administrative-subcontracting-and-collusion.md:46`**：
     - **Target**：``周雪光（2017 `W-022`，`RN-zhou-xueguang-2017-institutional-logic`、`CLM-zhou-xueguang-2017-*`）、``
     - **Replacement**：``周雪光（2017 `W-022`，`RN-zhou-xueguang-2017-institutional-logic`、`CLM-zhou-xueguang-2017-empire-logic-and-effective-governance`、`CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns`）、``
  5. **`timeline/L2_chronicles/L2_post_reform_chinese_modern_state_1978_2026.md:82-85`**：
     - **Target**：表尾第 5 列所含 13 个 `CLM-*-*` 通配符（`CLM-landry-2008-*`、`CLM-zhou-lian-2017-*`、`CLM-ang-2016-*`、`CLM-zhou-feizhou-2012-*`、`CLM-rithmire-2015-*`、`CLM-naughton-tsai-2015-*`、`CLM-lee-2007-*`、`CLM-ng-he-2017-*`、`CLM-wang-2015-*`、`CLM-obrien-li-2006-*`、`CLM-tsai-2007-*`、`CLM-ong-2022-*`、`CLM-dickson-2021-*`）。
     - **Replacement**：逐一展开为全名 `CLM-*` ID（并在 L82 补入 `CLM-xu-2011-rda-and-personnel-control`, `CLM-xu-2011-regional-experimentation-and-limits`）。
  6. **5 篇 `DEB-*` 争鸣卡末尾**：`DEB-corporatism-corruption-and-technocracy.md:25`（`CLM-ang-2020-*`）、`DEB-fiscal-extraction-state-capacity.md:25`（`CLM-tilly-1990-*`、`CLM-zhou-feizhou-2012-*`）、`DEB-sovereignty-empire-and-postcolonial-state.md:26`（`CLM-krasner-1999-*`）、`DEB-state-collapse-revolution-and-reconstruction.md:25`（`CLM-skocpol-1979-*`、`CLM-marx-1871-*`、`CLM-lenin-1917-*`）、`DEB-state-formation-war-vs-class.md:25`（`CLM-tilly-1990-*`、`CLM-hui-2005-*`）——全部展开为具体 `CLM-*` 全名。

---

## 二、P1 级缺陷清单（时期/对象混同、统计分母缺失、过时状态残留）

### P1-1：`L2` 专题卷将 1994–2008 年十五年期央企“政策性破产”累计规模混置为 `1997 年“抓大放小”` 括号附注

- **Exact Path**：`timeline/L2_chronicles/L2_post_reform_chinese_modern_state_1978_2026.md:40`
- **核验依据**：
  - `sources/monographs/naughton_tsai_2015_state_capitalism/ch13_section_i_evolution_of_the_state_sector.md:1397-1414` 与 `reading-notes/RN-naughton-tsai-2015-state-capitalism.md:38, 103` 明确区分两条改制路径与时段：地方小国企多直接关停抛售（“抓大放小”）；而 **1,018 万职工安置、5,600 家企业关闭重组与约 1 万亿元成本（核销坏账 4,640 亿元）** 系 **1994–2008 年持续十五年的央企“政策性破产”总计数据**（"extended over fifteen years"），不可压缩塞入单一年份 `1997 年“抓大放小”` 括注中。
- **Target → Replacement**：
  - **Target**：`- **党管分层国家资本主义的三层构造**：经历 1997 年“抓大放小”（政策性破产安置 1,018 万职工、关闭重组 5,600 家企业、总成本约 1 万亿元）及 1998 年撤并 15 个工业部委后，中国在 2003–2004 年并未过渡至新自由主义市场，而是定型为**中国共产党管理下的分层国家资本主义**（\`CLM-naughton-tsai-2015-tiered-state-capitalism\`）：`
  - **Replacement**：`- **党管分层国家资本主义的三层构造**：经历 1997 年“抓大放小”（放开地方中小国企同时对中央大中型国企推行跨越 1994–2008 年十五年的“政策性破产”，累计安置 1,018 万职工、关闭重组 5,600 家企业、总成本约 1 万亿元）及 1998 年撤并 15 个工业部委后，中国在 2003–2004 年并未过渡至新自由主义市场，而是定型为**中国共产党管理下的分层国家资本主义**（\`CLM-naughton-tsai-2015-tiered-state-capitalism\`）：`

---

### P1-2：引用 Dickson (2021) “NGO 党支部覆盖率由 35.2% 升至 58.9%”时未附分母口径限定（恐仅统计已登记且满足建党人数门槛的 NGO）

- **核验依据**：
  - `sources/monographs/dickson_2021_party_and_people/ch13_notes.md:751-753`（Note 25）与 `historiography/claims/CLM-dickson-2021-responsive-authoritarianism.md:50` 明确提示：该官报 `58.9%` 数字或遭高估，**很可能仅以已正式登记并符合建党支部人数（≥3 名党员）门槛的 NGO 为分母**，而未计入总数约 100–150 万家未登记草根 NGO。然而下游 4 处文本均直接无条件复述 `58.9%`。
- **Exact Paths & Target → Replacement**（共 4 文件）：
  1. **`cards/concepts/CON-party-state-system.md:25`**：
     - **Target**：`NGO 党支部覆盖率由 2012 年 35.2% 升至 2017 年 58.9%`
     - **Replacement**：`在册合标 NGO 党支部覆盖率官报由 2012 年 35.2% 升至 2017 年 58.9%（未含 100–150 万未登记草根组织）`
  2. **`cards/concepts/CON-corporatism-and-state-society-mediation.md:24`**：
     - **Target**：`NGO 党支部覆盖率由 2012 年 35.2% 升至 2017 年 58.9%，并关停天则所与守望等教会`
     - **Replacement**：`官报在册合标 NGO 党支部覆盖率由 2012 年 35.2% 升至 2017 年 58.9%（分母未含大量未登记小微 NGO），并关停天则所与守望等教会`
  3. **`cards/cases/CAS-grid-and-hotline-grassroots-governance.md:33`**：
     - **Target**：`| \`CON-party-state-system\` | \`legally_codified_in\` | 2026-01–当代 | 延续早期对居委会党组与NGO党支部覆盖（58.9%）的扩编，在末梢法定化党委前置 |`
     - **Replacement**：`| \`CON-party-state-system\` | \`legally_codified_in\` | 2026-01–当代 | 延续对居委会党组与在册合标 NGO 党支部（官报 58.9%）扩编，在末梢法定化党委前置 |`
  4. **`timeline/L2_chronicles/L2_post_reform_chinese_modern_state_1978_2026.md:73`**：
     - **Target**：`（NGO 建党率官报由 35.2% 升至 58.9%）`
     - **Replacement**：`（官报在册合标 NGO 建党率由 35.2% 升至 58.9%，分母未计大量未登记组织）`

---

### P1-3：`DEB-fiscal-extraction-state-capacity.md`（`updated_at: "2026-12-10"`）仍将周黎安（`W-023`）与许成钢（`W-024`）标为 `待专著入库` / `待检验`

- **Exact Path**：`historiography/debates/DEB-fiscal-extraction-state-capacity.md:21, 25`
- **核验依据**：周黎安（2017 `W-023`）与许成钢（2011 `W-024`）已在 Wave 2 完成精读入库并建有正式 `RN-*` 与 4 张 `CLM-*` 卡，而 `DEB-fiscal-extraction-state-capacity.md` 在 Wave 2 更新 `updated_at` 时未同步刷新该两项状态。
- **Target → Replacement**：
  - **L21 Target**：`| 地区分权与财政联邦对比派 | 许成钢 (2011)、周黎安 (2017) \`SCH-xu-chenggang\`, \`SCH-zhou-lian\` | ... | —（待专著入库 \`W-023\`, \`W-024\`） |`
  - **L21 Replacement**：`| 地区分权与财政联邦对比派 | 许成钢 (2011)、周黎安 (2017) \`SCH-xu-chenggang\`, \`SCH-zhou-lian\` | ... | \`CLM-xu-2011-rda-and-personnel-control\`, \`CLM-xu-2011-regional-experimentation-and-limits\`, \`CLM-zhou-lian-2017-administrative-subcontracting\`, \`CLM-zhou-lian-2017-promotion-tournament-and-limits\` |`
  - **L25 Target**：`蒂利《强制、资本和欧洲国家》（\`W-001\`）与周飞舟《以利为利》（\`W-021\`）已精读入库（\`CLM-tilly-1990-*\`、\`CLM-zhou-feizhou-2012-*\`）；待检验《国务院关于实行分税制财政管理体制的决定》（\`W-019\`）、马丁等《新财政社会学》（\`W-020\`）、周黎安（\`W-023\`）、许成钢（\`W-024\`）、`
  - **L25 Replacement**：`蒂利《强制、资本和欧洲国家》（\`W-001\`，\`CLM-tilly-1990-coercion-capital-paths\`、\`CLM-tilly-1990-war-extraction-bargaining\`）、周飞舟《以利为利》（\`W-021\`，\`CLM-zhou-feizhou-2012-tax-sharing-and-suspension\`、\`CLM-zhou-feizhou-2012-land-finance-and-trinity\`）、周黎安（\`W-023\`，\`CLM-zhou-lian-2017-administrative-subcontracting\`、\`CLM-zhou-lian-2017-promotion-tournament-and-limits\`）与许成钢（\`W-024\`，\`CLM-xu-2011-rda-and-personnel-control\`、\`CLM-xu-2011-regional-experimentation-and-limits\`）已精读入库；待检验《国务院关于实行分税制财政管理体制的决定》（\`W-019\`）、马丁等《新财政社会学》（\`W-020\`）、`

---

## 三、P2 级缺陷清单（统计单位微瑕与译名标准化备注）

1. **P2-1：`EVT-2005-petition-regulation-revision.md:24-25` 集体信访 `76.5%` 分子单位微瑕及条号外援注记**：
   - `sources/monographs/obrien_li_2006_rightful_resistance/ch14_6_implications_for_china.md:359` 原文为 `"76.5% of the petitioners were involved in 'collective petitions'"`（指信访**人次**占 76.5%，而非 1,020 万**件**中 76.5% 为集体访）；另第 25 行所列 `第 16、18、20、33–35 条` 超出 O'Brien & Li 注 13 所引 `arts. 16, 20, 33`，建议微调为 `1,020 万件（涉及集体访者占总信访人次 76.5%）` 并标明条文对应关系。
2. **P2-2：`CLM-xu-2011-rda-and-personnel-control.md:40`（`70%→40%`）与 `POL-tax-sharing-reform-1994.md:25`（`78.0%→44.3%`）口径衔接**：
   - 经核对 `sources/articles/xu_2011_fundamental_institutions_china/ch03#L874`（税入占比约 70%→40%）与 `ch02#L541,546` Table 1（1993 年地方财政总收入占比 78.0% → 1994 年 44.3%），两者均忠实原文但口径略异；建议在 `CLM-xu-2011-rda-and-personnel-control.md:40` 括号内补注 `（Table 1 全口径地方财政收入比则由 1993 年 78.0% 降至 1994 年 44.3%）`。
3. **P2-3：学者译名标准化一致性说明**：
   - `SCH-ong-lynette.md` 全库统一译作 **王慧颖**（0 处混用“翁慧颖”）；
   - `SCH-ng-kwai-hang-he-xin.md` 全库统一译作 **吴礼亨与何欣**（“贺欣”仅作为检索别名 `aliases` 保留，正文 0 处混用）；
   - `SCH-wang-yuhua.md` 全库正文统一使用 **汪宇华**（`title` 写作 `汪宇华（王裕华）`、`aliases` 含 `"王裕华"`；注：该学者实际中文名为王裕华，全库内部保持一致无混用，可在后续例行维护中按需决定是否统一主标题为王裕华）。

---

## 四、明确标注 `0 缺陷` 的已核查维度

1. **Benchmark 门禁与工程规范校验**：**`0 缺陷`**。`.venv/bin/python benchmarks/run_benchmarks.py check-health` 全绿；`run` 评测 `B1–B5` 全部 `PASS`（YAML 保真 100%、2.2 边表同步率 100%、僵尸边 0、B4 金丝雀 14 题全过）；全库 195 份 `[T1]` **0 违例**（全部 ≤ 150 非空白字符）；88 份新增/变更 `.md` 文件 `updated_at` 均为 `"2026-12-10"`（注：`B2/B5` 包字符数随 Wave 2 扩库由 23k/28k 升至 34k/39k，仍在 53.5k/63.5k 预算上限内 100% 达标）。
2. **Wave 1 已修错误防回弹核查**：**`0 缺陷`**。全库检索确认 `0` 处回弹“县级截留”错误（仅排雷警示句中明确要求“不可简称为‘县级截留’”）；`0` 处回弹“1998《公务员法》”错误（`CON-corruption-rent-seeking-and-anticorruption.md:25` 已准确写作“后续《公务员法》（2005 年通过、2006 年施行）”）。
3. **未精读旧库专著与待入库国内文献状态诚实性**：**`0 缺陷`**。`anderson_1991`、`bourdieu_2014`、`easter_2012`、`esping_andersen_1990`、`geddes_2018`、`jessop_2016`、`svolik_2012`、`ginsburg_moustafa_2008` 8 册未精读专著及 Burawoy (1985)、折晓叶 (2011)、渠敬东 (2009)、曹正汉 (2011)、冯仕政 (2011)、Pieke (2022/2026)、Lee (2017) 均忠实标注为待入库/待精读，**无任何一处**误标为“已精读入库”或 `grounded`。
4. **26 张新建 `CLM-*` 核心统计、比例、年份与原文页码核验**：**`0 项 P0/P1 缺陷`**。逐一对照 `sources/monographs/` 与 `sources/articles/` 核实：`Zhou Lian 2017`（>70%/85%、<0.5%、16%→42%、省界县低 ~8%）、`Landry 2008`（17.76% vs 70%/51%、N=2,058 市长-年、N=245 江苏调查、64% 成人教育/党校、高邮 1994–2004 居委会 3 倍）、`Xu 2011`（Condition A 70%、1992–2008 100% 省级履历）、`Lee 2007`（辽宁/深圳案例、DLA、42% 房改、1998《土地管理法》30 年承包权）、`OBrien & Li 2006`（1995–2003《人民日报》2,408 篇、1999/2003–04/2003–05 样本、2005-05-01 生效与 3,000 人联署）、`Rithmire 2015`（大连/哈尔滨/长春、1994 土地垄断、9.75%→72.38%/86.7%）、`Naughton & Tsai 2015`（53 家中组部直管央企、23% 在职党员、18 家金字塔 RPT -2.02%）、`Ng & He 2017`（陕西审委会 430 案/91%、2009 年 467.8 亿经费 77%+ 地方财政、2010–2014 年 1,099 万→1,379 万、2014–2016 改革张力）、`Wang 2015`（N=12,400 企业/N=7,714 居民、经济案 `-0.650*` vs 行政案 `-0.028`、31 省 ECM `+0.028***`/`-0.019*`/`-0.005***`）、`Ong 2022`（N=2,209 征拆事件 `+0.294`/`+0.022`/`-0.037`/`+0.198`/`+0.034`、265 份法规与 146 起事件卡方 79% vs 87%、成都曹家巷 2,885 户、2018 扫黑除恶）、`Tsai 2007`（316 村 SUR、947 问卷、14% 庙宇 +48/+49 元、7% 全村宗祠 +71/+137 元、p=0.51 民主无效）、`Dickson 2021`（BAS 1998–2013 & 2014 民调、9,000 万党员/460 万+支部、1993/2005/2010 群体事件 8,700/87,000/18 万、66.2%→0.5% 脱贫率、习时代集权悖论）及 `Ang 2016`（1980 vs 2012 人均 GDP、5000 万官僚三层、山东县级 26% vs 72%、福县/林山/谦县/新贵县）全部有精确页码与行号实据支撑。
5. **学派平衡与规范宪政边界核查**：**`0 缺陷`**。`CON-constitutionalism-and-rule-of-law`、`CON-judiciary-and-prosecution`、`CON-democratic-institutions`、`CON-authoritarian-regimes`、`DEB-law-courts-and-state-of-exception` 及 `glossary/CONCEPT_GENEALOGY_INDEX.md` 第五节均显式区分“部分法治/二元法治/无问责回应性/道德声望”与实质宪政限权及程序民主，并保留规范法权与马克思主义批判视角，无单边拔高偏见。
6. **时代分期边界与 `EVT-1984 / EVT-2002-03 / EVT-2014 / L1 / events_ledger.jsonl` 一致性核查**：**`0 缺陷`**。1978–1993 / 1994–2012 / 2013–2026 分期边界清晰，4 张新建事件卡日期粒度严格受控于原著实据（未见伪造具体日）。
