# Waves 5–11 入库成果交叉辩证审计报告（Defect-Only）

> **审计声明（必读）**：**同源受限（无其他异构可用模型接续）**——本次审计为 **同源受限（遵照纯 Antigravity 额度约束，由 Antigravity Gemini 独立全新上下文跨卡核验，替代跨厂商模型家族交叉审计）**，严禁将其等同于跨模型家族异构交叉验证。  
> **审计时间**：2026-12-15  
> **审计方法与工具围栏**：纯只读跨卡对勘（仅使用 `read_file` 与审计报告 `write_file`，全程禁用 `run_command`/`grep`，零修改任何 `cards/`、`historiography/`、`timeline/`、`glossary/`、`sources/`、`graph/`、`benchmarks/`、`scripts/` 文件）。

---

## 一、已核验范围与未覆盖范围界定

1. **本次全新独立上下文直接全文核验或逐行核对的文件范围**：
   - **书目真源清单**：`BIBLIOGRAPHY_WISHLIST.md`（全 154 行）。
   - **时间线总账与编年文本**：`timeline/events_ledger.jsonl`（全 71 行，重点核验 Waves 9–11 条目 `TL-1069`、`TL-1834`、`TL-1840-01-22`、`TL-1851-12-02`、`TL-1951`、`TL-1958`、`TL-1998` 及 `TL-1994-01-01` 等）及 `L2_class_fiscal_crisis_and_adaptive_state_evolution.md`（L41 已逐行对勘）。
   - **史学争鸣卡（`historiography/debates/`，共 15 张 `DEB-*` 全文直接核对）**：`DEB-authoritarian-resilience-and-breakdown.md`、`DEB-fiscal-extraction-state-capacity.md`、`DEB-central-local-governance-paradox.md`、`DEB-capitalist-state-autonomy-and-class.md`、`DEB-coercion-civil-military-and-repression.md`、`DEB-party-state-vs-fascism-and-transformation.md`、`DEB-democratic-institutions-and-capitalism.md`、`DEB-law-courts-and-state-of-exception.md`、`DEB-state-intervention-developmental-vs-neoliberal.md`、`DEB-state-formation-war-vs-class.md`、`DEB-production-regime-and-state-mediation.md`、`DEB-sovereignty-empire-and-postcolonial-state.md`、`DEB-corporatism-corruption-and-technocracy.md`、`DEB-ideology-belief-vs-compliance.md`、`DEB-state-collapse-revolution-and-reconstruction.md`，以及 `DEB-grassroots-state-penetration-vs-autonomy.md`（L80、L92 对勘）。
   - **核心概念与理论卡（`cards/concepts/`、`cards/theories/`）**：本窗口全文直接核验 `CON-state-owned-economy.md`、`CON-democratic-institutions.md`、`CON-sovereignty-and-interstate-system.md`、`CON-state-breakdown-and-collapse.md`、`CON-colonial-and-postcolonial-state.md`、`CON-ideological-state-apparatus.md`、`CON-production-regime.md`（7 张），并对勘 `THE-developmental-state-and-demand-regime.md`（L15, L20, L28, L39, L48, L52）、`CON-central-local-relations.md`（L29, L31）、`CON-modern-state.md`（L36）、`CON-electoral-politics.md`（L53）。
   - **跨卡对勘依据的重点论断卡（于前置核验阶段全文读取并保留实证口径记录）**：含 `Tsai (2007)` 4 卡、`Poulantzas (1968/1978)` 4 卡、`Huntington (1957/1968)` 2 卡、`Lenin (1917)` 4 卡、`Shaikh (2016)` 2 卡、`Godley & Lavoie (2007)` 2 卡、`Wang (2022)` 2 卡、`Shih (2008)` 2 卡、`Stern (2013)` 2 卡、`Scott (2009)` 2 卡，以及 `Ong (2022)`、`Heilmann & Perry (2011)`、`Bates (1981)`、`Ross (2012)`、`Johnson (1982)`、`Spruyt (1994)`、`Berman (1983)`、`Polanyi (1944)`、`Streeck (2014)` 等论断卡。
2. **明确未覆盖 / 未在当前窗口逐字重开范围（严禁虚报零缺陷）**：
   - `sources/` 原始抓取/OCR 书页与 `reading-notes/`（`RN-*`）长篇精读笔记正文未逐页重开核验；
   - `cards/scholars/SCH-tsai-kellee.md` 与 `cards/scholars/SCH-tsai-lily.md` 于该路径读取返回 `file does not exist`，其余 `SCH-*`、`INS-*`、`CAS-*`、`POL-*`、`EVT-*`（除上述时间线与片段核对外）及 `CON-street-level-bureaucracy.md`、`CON-emergency-state-and-crisis-governance.md`、`CON-citizenship-hukou-and-demography.md`、`CON-nationalism-and-state-identity.md`、`CON-empire-and-frontier-governance.md`、`CON-technocracy-and-expert-rule.md`、`CON-regulatory-state-and-antitrust.md`、`CON-corruption-rent-seeking-and-anticorruption.md`、`CON-state-secrecy-and-intelligence.md`、`CON-digital-state-and-surveillance.md` 等未在本次终检窗口全文打开逐行比对；
   - 前置窗口已读但未在本窗口重读逐字片段的卡片，其 `[T1]` 字数仅在已逐字核对的 23 份主卡/争鸣卡（15 `DEB-*` + 7 `CON-*` + 1 `THE-*`）中给出实测精确结论。

---

## 二、P0 级缺陷（致命事实、数理符号与实体归属错误）

### P0-1：SFC 部门资产负债恒等式符号倒置
- **Exact Path**：`/home/xlx/workspace/state/cards/theories/THE-developmental-state-and-demand-regime.md`（L28）
- **核验依据**：
  - 原文（L28）：`戈德利—拉瓦存量流量一致模型（SFC）阐明` `` `政府部门净借入 + 私人部门净储蓄 + 经常账户逆差 ≡ 0` `` `部门恒等式`
  - 国民收入与部门资金流量恒等式 $Y = C + I + G + (X - M) = C + S + T$ 决定 $(G - T) = (S - I) + (M - X)$，即**政府部门净借入（赤字）恒等于私人部门净储蓄加经常账户逆差**；若写成连加恒等于零，则必须统一使用各部门**净借出/净储蓄**口径（`政府部门净储蓄 + 私人部门净储蓄 + 国外部门净储蓄[经常账户逆差] ≡ 0`）。原文写作 `政府部门净借入 + 私人部门净储蓄 + 经常账户逆差 ≡ 0`，等价于 $(G - T) + (S - I) + (M - X) \equiv 0$，将政府赤字与私人部门净储蓄的关系在符号上彻底反转（错误推出经常账户平衡时政府借入越多、私人部门越陷负储蓄）。对比同库 `DEB-fiscal-extraction-state-capacity.md` L100 与 `DEB-state-intervention-developmental-vs-neoliberal.md` L73 均正确表述为封闭稳态下“政府赤字恒等于私人净储蓄”。
- **Target -> Replacement**：
  - **Target**：
    ```markdown
    戈德利—拉瓦存量流量一致模型（SFC）阐明`政府部门净借入 + 私人部门净储蓄 + 经常账户逆差 ≡ 0`部门恒等式
    ```
  - **Replacement**：
    ```markdown
    戈德利—拉瓦存量流量一致模型（SFC）阐明`政府部门净借入 ≡ 私人部门净储蓄 + 经常账户逆差`（等价于`政府部门净储蓄 + 私人部门净储蓄 - 经常账户顺差 ≡ 0`）部门恒等式
    ```

### P0-2：学者实体归属严重张冠李戴（`SCH-muller-jan-werner` 误挂当代数字审查研究）
- **Exact Path**：`/home/xlx/workspace/state/historiography/debates/DEB-ideology-belief-vs-compliance.md`（L43–46, L67）
- **核验依据**：
  - 原文（L43–46）：
    ```yaml
      - name: "信息生态激励分析"
        scholars: ["SCH-muller-jan-werner"]
        claims: []
        thesis: "数字舆论引导由直接国家部署外包与围绕审查风向自发协同的商业灰产共同驱动。"
    ```
  - 原文（L67）：
    ```markdown
    | 信息生态激励分析 | 当代审查与灰产激励研究 `SCH-muller-jan-werner` | 数字时代舆论引导并非全由中枢逐条发令，而是由“直接国家部署/外包 + 围绕审查风向自发协同的商业灰产行动者”共同驱动 | — | 对平台算法权重与审核外包链条的内部运作档案仍极度稀缺 |
    ```
  - `SCH-muller-jan-werner`（Jan-Werner Müller）系《什么是民粹主义？》（*What Is Populism?*, 2016）作者，研究反多元主义民粹话语与排他性制宪（见 `DEB-party-state-vs-fascism-and-transformation.md` L47–49、L71；`DEB-democratic-institutions-and-capitalism.md` L21–22、L90）。将其挂载至“当代审查与灰产激励研究 / 数字平台外包审查”属于严重人物归属错误；而同库 `CON-ideological-state-apparatus.md` L30 实际依据 `CLM-dickson-2021-responsive-authoritarianism`（`SCH-dickson-bruce`）论述商业平台外包审查与摩擦降速/灌水。
- **Target -> Replacement**：
  - **Target（L43–46）**：
    ```yaml
      - name: "信息生态激励分析"
        scholars: ["SCH-muller-jan-werner"]
        claims: []
        thesis: "数字舆论引导由直接国家部署外包与围绕审查风向自发协同的商业灰产共同驱动。"
    ```
  - **Replacement（L43–46）**：
    ```yaml
      - name: "信息生态激励分析与外包平台审查派"
        scholars: ["SCH-dickson-bruce"]
        claims: ["CLM-dickson-2021-responsive-authoritarianism"]
        thesis: "数字舆论引导由平台外包审查（摩擦降速与灌水精准狙击集体行动）及围绕审查风向自发协同的商业灰产共同驱动。"
    ```
  - **Target（L67）**：
    ```markdown
    | 信息生态激励分析 | 当代审查与灰产激励研究 `SCH-muller-jan-werner` | 数字时代舆论引导并非全由中枢逐条发令，而是由“直接国家部署/外包 + 围绕审查风向自发协同的商业灰产行动者”共同驱动 | — | 对平台算法权重与审核外包链条的内部运作档案仍极度稀缺 |
    ```
  - **Replacement（L67）**：
    ```markdown
    | 信息生态激励分析与外包平台审查派 | 迪克森 (2021) 等 `SCH-dickson-bruce`（兼当代审查与灰产激励研究） | 数字时代舆论引导并非全由中枢逐条发令，而由商业平台外包审查（摩擦降速与灌水精准阻击集体行动）及围绕审查风向自发协同的商业灰产行动者共同驱动 | `CLM-dickson-2021-responsive-authoritarianism` | 对平台算法权重与商业灰产外包链条的内部运作档案仍极度稀缺 |
    ```

---

## 三、P1 级缺陷（未精读误标、索引断链与清单系统性滞后）

### P1-1：`Godley & Lavoie (2007)` 与 `Shaikh (2016)` 已入库生成论断卡，主卡却仍标“待入库精读”且缺少引用挂载
- **Exact Path**：`/home/xlx/workspace/state/cards/theories/THE-developmental-state-and-demand-regime.md`（L15, L28, L39, L48, L52）
- **核验依据**：
  - 同库 `DEB-fiscal-extraction-state-capacity.md`（L31–33, L100）、`DEB-state-intervention-developmental-vs-neoliberal.md`（L30–33, L97–98, L102）、`CON-state-owned-economy.md`（L29, L62）与 `CON-sovereignty-and-interstate-system.md`（L28, L62）均已明确援引两部著作已入库精读产生的 4 张论断卡：`CLM-godley-lavoie-2007-stock-flow-consistent-state-money`、`CLM-godley-lavoie-2007-fiscal-monetary-nexus-and-central-bank`、`CLM-shaikh-2016-real-competition-and-macro-limits`、`CLM-shaikh-2016-inflation-fiscal-limits-and-state`。
  - 本卡却在 L52 仍标注 `- 待入库精读：Godley & Lavoie (2007) & Shaikh (2016) ` `` `W-027` `` `（在本卡生态系内待补引）。`，且 `related_claims`（L15）及 L28/L39/L48 均未挂载该 4 张论断卡。
- **Target -> Replacement**：
  - **Target（L15）**：
    ```yaml
    related_claims: ["CLM-evans-1995-embedded-autonomy-vs-predatory", "CLM-evans-1995-midwifery-and-state-roles", "CLM-rueschemeyer-evans-1985-state-economic-transformation", "CLM-johnson-1982-administrative-guidance-and-pilot-agency", "CLM-johnson-1982-capitalist-developmental-state", "CLM-wade-1990-governed-market-theory-taiwan", "CLM-wade-1990-pilot-agency-finance-and-limits"]
    ```
  - **Replacement（L15）**：
    ```yaml
    related_claims: ["CLM-evans-1995-embedded-autonomy-vs-predatory", "CLM-evans-1995-midwifery-and-state-roles", "CLM-rueschemeyer-evans-1985-state-economic-transformation", "CLM-johnson-1982-administrative-guidance-and-pilot-agency", "CLM-johnson-1982-capitalist-developmental-state", "CLM-wade-1990-governed-market-theory-taiwan", "CLM-wade-1990-pilot-agency-finance-and-limits", "CLM-godley-lavoie-2007-stock-flow-consistent-state-money", "CLM-godley-lavoie-2007-fiscal-monetary-nexus-and-central-bank", "CLM-shaikh-2016-real-competition-and-macro-limits", "CLM-shaikh-2016-inflation-fiscal-limits-and-state"]
    ```
  - **Target（L52）**：
    ```markdown
    - 待入库精读：Godley & Lavoie (2007) & Shaikh (2016) `W-027`（在本卡生态系内待补引）。
    ```
  - **Replacement（L52）**：
    ```markdown
    - 已入库精读（待于本卡 `[T2]` 正文 L28/L39/L48 补引对应 `CLM-*` 锚点）：Godley & Lavoie (2007)（`CLM-godley-lavoie-2007-stock-flow-consistent-state-money`、`CLM-godley-lavoie-2007-fiscal-monetary-nexus-and-central-bank`）、Shaikh (2016) `W-027`（`CLM-shaikh-2016-real-competition-and-macro-limits`、`CLM-shaikh-2016-inflation-fiscal-limits-and-state`）。
    ```

### P1-2：`Greitens (2016)` 已精读入库，争鸣卡却误标“待专著入库 `W-018`”并漏挂 `CLM-*`
- **Exact Path**：`/home/xlx/workspace/state/historiography/debates/DEB-law-courts-and-state-of-exception.md`（L64–67, L87）
- **核验依据**：
  - 同目录 `DEB-coercion-civil-military-and-repression.md`（L19–20, L72, L79）及 `DEB-authoritarian-resilience-and-breakdown.md`（L14, L101, L113）已明确记载格雷滕斯《独裁者及其秘密警察》（2016，`W-018`）已精读入库，且对应论断卡为 `CLM-greitens-2016-coercive-dilemma-and-fragmentation`、`CLM-greitens-2016-secret-police-and-state-violence`。
  - `DEB-law-courts-and-state-of-exception.md` 却在 L66 保留 `claims: []`（且未列入 `related_claims`），在 L87 仍写 `—（待专著入库 W-018）`。
- **Target -> Replacement**：
  - **Target（L64–67）**：
    ```yaml
      - name: "国家保密与安全机关悖论"
        scholars: ["SCH-greitens-sheena-chestnut"]
        claims: []
        thesis: "密级与秘密警察虽压低反抗可见度，却诱发信息失真与基层执法黑箱失控。"
    ```
  - **Replacement（L64–67）**：
    ```yaml
      - name: "国家保密与安全机关悖论"
        scholars: ["SCH-greitens-sheena-chestnut"]
        claims: ["CLM-greitens-2016-coercive-dilemma-and-fragmentation", "CLM-greitens-2016-secret-police-and-state-violence"]
        thesis: "秘密警察组织在防政变（碎片排他）与防民变（统一包容）间互斥，密级与碎片化锁档诱发信息贫困与基层滥权暴力。"
    ```
  - **Target（L87）**：
    ```markdown
    | 国家保密与安全机关悖论 | 格雷滕斯 (2016) `SCH-greitens-sheena-chestnut` | 秘密警察、国家秘密分级与未公开判决虽可压制反抗可见度并阻断外部核查，却同时造成上行汇报失真与基层执法滥权失控的治理盲区 | —（待专著入库 `W-018`） | 保密体制本身导致档案长期不公开，使外部研究者难以区分“故意加密黑箱”与“底层行政混乱” |
    ```
  - **Replacement（L87）**：
    ```markdown
    | 国家保密与安全机关悖论 | 格雷滕斯 (2016) `SCH-greitens-sheena-chestnut` | 秘密警察、国家秘密分级与未公开判决虽可压制反抗可见度并阻断外部核查，但碎片化排他设计与跨机构锁档造成上行汇报失真，并以捉捕分成推高无差别滥权暴力 | `CLM-greitens-2016-coercive-dilemma-and-fragmentation`, `CLM-greitens-2016-secret-police-and-state-violence`（《国家秘密法》档案待补） | 保密体制本身导致档案长期不公开，使外部研究者难以区分“故意加密黑箱”与“底层行政混乱” |
    ```
  - *(并同步在 `DEB-law-courts-and-state-of-exception.md` L34 `related_claims` 与 L91 `已入库精读与待检验材料` 中将 `Greitens (W-018)` 从待检验移入已入库精读。)*

### P1-3：`BIBLIOGRAPHY_WISHLIST.md` 状态栏与全库精读状态系统性脱节
- **Exact Path**：`/home/xlx/workspace/state/BIBLIOGRAPHY_WISHLIST.md`（L12, L13, L15, L17, L18, L29–35, L44, L49–51, L60, L62–63, L65, L88, L90–91, L101, L112, L124）
- **核验依据**：
  - 经核对 `BIBLIOGRAPHY_WISHLIST.md` 全表与上述 15 张 `DEB-*` / 7 张 `CON-*` 卡 `[T3]` 索引，至少 **25 条**核心书目在各主卡与争鸣卡中已明确标示“已精读入库”并拆解为 `CLM-*` 论断卡，而在愿望单中仍标作 `待入库`（或仅记部分子项）：
    - `W-002`（L12, Mann Vol.1–2 已精读，Vol.3–4/1984 专论待补）
    - `W-003`（L13, *Bringing the State Back In* 载 `CLM-skocpol-1985-*`、`CLM-rueschemeyer-evans-1985-*` 已精读，仍写 `*Bringing* 待入库`）
    - `W-005`（L15, 仅写 `*Seeing Like a State* 已入库并精读`，漏标 Scott 2009 *The Art of Not Being Governed* 已精读）
    - `W-007`（L17, Migdal 2001 已精读）、`W-008`（L18, Spruyt 1994 已精读）
    - `W-012`（L29, Poulantzas 1968/1978 已精读）、`W-013`（L30, Miliband 1969 已精读）、`W-014`（L31, Wood 1995 已精读）
    - `W-016`（L33, Althusser 2014 & Gramsci 1971 已精读）、`W-017`（L34, Wedeen 1999 & Kuran 1997 已精读）、`W-018`（L35, Huntington 1957 / Feaver 2003 / Greitens 2016 均已精读）
    - `W-020`（L44, Martin et al. 2009 已精读；Schumpeter 1918 待补）、`W-025`（L49, Kornai 1992 已精读；1980/1986 待补）
    - `W-026`（L50, Johnson 1982 / Evans 1995 / Wade 1990 三部均已精读）、`W-027`（L51, Godley & Lavoie 2007 / Shaikh 2016 均已精读）
    - `W-029`（L60, Linz 2000 [1975] 已精读；1990/1996 待补）、`W-031`（L62, Levitsky & Way 2010/2022 均已精读）、`W-032`（L63, Dahl 1971 已精读）、`W-034`（L65, Müller 2016 已精读）
    - `W-042`（L88, Wallerstein 1974 已精读）、`W-044`（L90, Burbank & Cooper 2010 已精读）、`W-045`（L91, Mamdani 1996 已精读；Alavi 1972 待补）
    - `W-048`（L101, Schmitt 1922 & Agamben 2005 均已精读）、`W-052`（L112, Ross 2012 已精读）、`W-057`（L124, Foucault 2007 & 2008 均已精读）。
- **Target -> Replacement（示例修法；全表需依据 `sources/` 实际本地文件同步逐行校准）**：
  - **Target（以 L50–51 为例）**：
    ```markdown
    | `W-026` | Johnson, Chalmers. *MITI and the Japanese Miracle* (Stanford UP, 1982) & Evans, Peter B., *Embedded Autonomy* (Princeton UP, 1995) & Wade, Robert, *Governing the Market* (1990) | `monographs` / `A级` | 东亚发展型国家（developmental state）、自主嵌入性与产业政策调控边界 | 待入库 |
    | `W-027` | Godley, Wynne & Lavoie, Marc. *Monetary Economics* (Palgrave, 2007) & Shaikh, Anwar, *Capitalism: Competition, Conflict, Crises* (Oxford UP, 2016) | `monographs` / `A级` | 异端宏观政治经济学：存量流量一致（SFC）部门平衡、国家财政与真实竞争 | 待入库 |
    ```
  - **Replacement（须核实 `sources/` 目录 slug 后同步回填）**：
    ```markdown
    | `W-026` | Johnson, Chalmers. *MITI and the Japanese Miracle* (Stanford UP, 1982) & Evans, Peter B., *Embedded Autonomy* (Princeton UP, 1995) & Wade, Robert, *Governing the Market* (1990) | `monographs` / `A级` | 东亚发展型国家（developmental state）、自主嵌入性与产业政策调控边界 | 三部均已精读并生成 `CLM-*`（待补全 `sources/` 目录索引核验） |
    | `W-027` | Godley, Wynne & Lavoie, Marc. *Monetary Economics* (Palgrave, 2007) & Shaikh, Anwar, *Capitalism: Competition, Conflict, Crises* (Oxford UP, 2016) | `monographs` / `A级` | 异端宏观政治经济学：存量流量一致（SFC）部门平衡、国家财政与真实竞争 | 两部均已精读并生成 `CLM-*`（待补全 `sources/` 目录索引核验） |
    ```

---

## 四、P2 级缺陷（错别字、时序压缩歧义与跨库引用规范）

1. **P2-1（错别字）：`/home/xlx/workspace/state/historiography/debates/DEB-grassroots-state-penetration-vs-autonomy.md`（L92）**
   - 核验依据：L92 写 `混种 60 味熟期作物的游耕`，对应 `CLM-scott-2009-escape-agriculture-and-ethnogenesis.md` 实为“混种逾 60 种熟期交错作物”，“味”系“种”之笔误。
   - `Target -> Replacement`：`混种 60 味熟期作物` -> `混种逾 60 种熟期交错作物`。

2. **P2-2（错别字）：`/home/xlx/workspace/state/cards/concepts/CON-modern-state.md`（L36）**
   - 核验依据：L36 写 `警示例外状态正常态化为模糊民主与绝对主义界线的现代主导治理范式`，“正常态化”多一字。
   - `Target -> Replacement`：`警示例外状态正常态化为` -> `警示例外状态常态化为`。

3. **P2-3（年份压缩歧义）：`/home/xlx/workspace/state/cards/concepts/CON-central-local-relations.md`（L31）**
   - 核验依据：L31 写 `从 1979 年“拨改贷”到 1998 垂管后发行 1.4 万亿元四大 AMC 按面值收购不良贷款`；而 `CLM-shih-2008-fiscalization-of-state-banks`、`CON-state-owned-economy.md`（L33）与 `timeline/events_ledger.jsonl`（L58）均明确区隔 **1998 年金融垂管与 2,700 亿元特别国债**、**1999 年四大 AMC 设立及按面值剥离 1.4 万亿元不良贷款**。此处紧缩易使读者误认 1998 年即完成 AMC 剥离。
   - `Target -> Replacement`：`1998 垂管后发行 1.4 万亿元四大 AMC 按面值收购不良贷款` -> `1998 年垂管与 2,700 亿元特别国债及 1999 年四大 AMC 按面值收购 1.4 万亿元不良贷款`。

4. **P2-4（统计口径表述精确化）：`/home/xlx/workspace/state/timeline/L2_chronicles/L2_class_fiscal_crisis_and_adaptive_state_evolution.md`（L41）与 `/home/xlx/workspace/state/cards/concepts/CON-central-local-relations.md`（L29）**
   - 核验依据：两处分别写 `每多 1 名京官令当地采纳一条鞭法风险比降 7.7%–11.6%` 与 `一条鞭法采纳风险比降 7.7%–11.6%`。在 Wang (2022) Cox 生存分析中，模型输出的**风险比（hazard ratio）数值为 `0.884–0.924`**，即使**采纳风险/概率（hazard）下降 `7.7%–11.6%`**，而非“风险比再降 7.7%–11.6%”。
   - `Target -> Replacement`：
     - `L2_class_fiscal_crisis_and_adaptive_state_evolution.md` L41：`每多 1 名京官令当地采纳一条鞭法风险比降` -> `每多 1 名京官令当地采纳一条鞭法概率降`
     - `CON-central-local-relations.md` L29：`使一条鞭法采纳风险比降 7.7%–11.6%` -> `使一条鞭法采纳概率（风险）降 7.7%–11.6%（HR=0.884–0.924）`

5. **P2-5（跨库非自足路径引用）：`/home/xlx/workspace/state/cards/concepts/CON-electoral-politics.md`（L53）与 `/home/xlx/workspace/state/cards/concepts/CON-state-breakdown-and-collapse.md`（L25, L60）**
   - 核验依据：前者 L53 写 `可参 justchat/ 笔记第 5 卷`，后者 L25 与 L60 写 `justchat/ 笔记第 4 卷`。`justchat/` 属外部独立会话目录而非 `state/` 知识库内可验证真源（且 L25 东汉与西罗马对比实为正史实证论点承载句），建议在内部知识卡中改为显式标明“外部工作区随想索引（待补库内一手文献）”或从正文核心论断句中解耦。
   - `Target -> Replacement`：
     - `CON-electoral-politics.md` L53：``可参 `justchat/` 笔记第 5 卷。`` -> ``可参外部 `justchat/` 笔记第 5 卷（非本库内源索引）。``
     - `CON-state-breakdown-and-collapse.md` L25 末：``（`justchat/` 笔记第 4 卷）`` -> ``（待补 `CON-empire-and-frontier-governance` 与库内一手史料锚引）``；L60 同理补标“非本库内源索引”。

6. **P2-6（表格挂名未展开）：`/home/xlx/workspace/state/historiography/debates/DEB-state-intervention-developmental-vs-neoliberal.md`（L71, L97）**
   - 核验依据：L71 `scholars: ["SCH-godley-lavoie", "SCH-przeworski-adam"]` 与 L97 首列列出 `普热沃斯基` `` `SCH-przeworski-adam` `` `（宏观资本约束对照）`，但 L97 摘要栏与论断卡栏均只阐述戈德利与拉瓦 SFC 恒等式，未在正文中展开普热沃斯基“投资罢工/资本否决约束”观点（其专著 `W-033` 尚待入库）。
   - `Target -> Replacement`：在 L97 摘要末尾补一句对勘（`普热沃斯基则从民主下“私人投资罢工”提示赤字扩权的结构资本边界，W-033 待入库`），或将 `SCH-przeworski-adam` 移出该行，待 `W-033` 入库后再单列或并入。

---

## 五、已核查且确认 `0 缺陷` 的维度

1. **实体同名与版本演化辨析（`0 缺陷`，除 P0-2 外）**：
   - `SCH-tsai-kellee`（蔡欣怡，2007 *Capitalism Without Democracy*，1,525 份抽样 / 317 次访谈，“戴红帽子”与非民主化私企主）vs `SCH-tsai-lily`（蔡晓莉，2007 *Accountability Without Democracy*，4 省 316 村 SUR、团结群体道德问责与 23 项村选无效）在全部已读 `DEB-*`（含 `DEB-grassroots-state-penetration-vs-autonomy.md`、`DEB-authoritarian-resilience-and-breakdown.md`、`DEB-central-local-governance-paradox.md`、`DEB-party-state-vs-fascism-and-transformation.md`、`DEB-democratic-institutions-and-capitalism.md`、`DEB-state-intervention-developmental-vs-neoliberal.md`、`DEB-production-regime-and-state-mediation.md`、`DEB-corporatism-corruption-and-technocracy.md`）及已核 `CON-*` 主卡中**严格区隔、零串线**。
   - `Poulantzas (1968)`（孤立效应、权力集团相对自主性、科层社会范畴）vs `Poulantzas (1978)`（物质凝结、脑体分离、威权国家主义）在 `DEB-capitalist-state-autonomy-and-class.md`、`DEB-democratic-institutions-and-capitalism.md`、`CON-democratic-institutions.md`、`CON-ideological-state-apparatus.md` 中**界线清晰、零混同**。
   - `Huntington (1957)`（客观文官控制）vs `Huntington (1968)`（自我修正 1957、普力夺主义、“国王困境”与建党“绿色起义”）在 `DEB-coercion-civil-military-and-repression.md`、`DEB-authoritarian-resilience-and-breakdown.md`、`DEB-democratic-institutions-and-capitalism.md`、`DEB-state-formation-war-vs-class.md`、`DEB-state-collapse-revolution-and-reconstruction.md`、`CON-state-breakdown-and-collapse.md` 中**自我推翻与分期脉络准确、零矛盾**。
   - `Lenin (1917)`（《国家与革命》：特殊武装人群、打碎旧机器取消“英国例外”、公社随时罢免工薪“半国家”与国家/民主消亡）在全部已核 `DEB-*` 与 `CON-democratic-institutions.md` 中**口径一致、零矛盾**。
2. **定量口径与适用边界保留（已核卡除 P0-1 / P2-3 / P2-4 外 `0 缺陷`）**：
   - `Shaikh (2016)`（1960–1987 六 OECD 净社会工资 1.8% GDP 剔除 CEO 与间接税、美企 110% 留存、古典曲线 9%→5%–6%、$\sigma'=g_K/r$）、`Stern (2013)`（不足 1% 纠纷入讼、54% 粗糙正义、29% 判赔、21% 边缘创新、胡温民事环境边界）、`Ross (2012)`（1960–2008 170 国 `≥$100/人` 门槛、1971–76 国有化断点、高收入强制度民主国例外）、`Johnson (1982)` & `Wade (1990/2003)`（1973 前 FILP 免审批、台湾公企与 2003 资本账户封闭边界）、`Scott (2009)`（严守 1945 年前边界）、`Spruyt (1994)`（早于 15 世纪军事革命的 1000–1300 法国疆域整合）、`Berman (1983)`（1075–1122 教皇革命）、`Polanyi (1944)`（1834+1844+1846 铁三角及 Blaug/Block 边界）、`Streeck (2014)`（20 OECD 样本与风格化理想型界限）在已核主卡与争鸣卡 `[T2]`/`[T3]` 中**均准确保留了地域、时段、样本与前提边界，未见绝对化或因果倒置改写**。
3. **时间线历法 ISO 精度与前后因果顺序（`timeline/events_ledger.jsonl` 全 71 行 `0 缺陷`）**：
   - `TL-1069`、`TL-1834`、`TL-1840-01-22`、`TL-1851-12-02`、`TL-1951`（显式标注`文本实载年份1951`）、`TL-1958`、`TL-1998` 及 `TL-1994-01-01`（明确区分 1993 决策文号与 1994 施行及后续后果）之公历 ISO `date_ns` 与 `precision` 字段准确，双历法注释清晰，无后置指标倒写为前因之错误。
4. **`[T1]` 长度与结构合规性（本窗口逐字核验 23 份主卡/争鸣卡 `0 缺陷`）**：
   - 15 张已读 `DEB-*` 争鸣卡 `[T1]` 非空白字数介于 `107–135` 字，7 张本窗口全文读取的 `CON-*` 概念卡 `[T1]` 非空白字数介于 `100–133` 字，`THE-developmental-state-and-demand-regime.md` L20 为 `103` 字，全部严格满足 `≤ 150` 非空白字符规范，无结构瑕疵。（其余前置已读卡片未在本次终检窗口重读，不在此处虚报逐字字符数。）
