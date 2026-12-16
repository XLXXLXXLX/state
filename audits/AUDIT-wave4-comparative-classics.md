# Wave 4（8 部比较政治与历史社会学经典入库与织网）独立辩证盲审报告（Defect-Only）

> **模型同源性声明**：同源受限（遵照纯 Antigravity 额度约束，由 Antigravity Gemini 独立全新上下文跨卡核验，替代跨厂商模型家族交叉审计）。本次审计严守写围栏，未执行任何 shell 命令，仅通过全文通读与原典片段逐行核验生成。

## 缺陷分级汇总

| 缺陷等级 | 数量 | 核心结论摘要 |
| :--- | :---: | :--- |
| **P0 严重硬伤** | **0** | 全部 `[T1]` 长度（`<= 150` 非空白字符）、公历日历粒度、核心样本分母隔离、Jessop (2016) vs (2002) 术语边界及抽核原典直引均无致命硬伤。 |
| **P1 实质越界、口径混同与跨卡织网脱节** | **7** | `L2` 表 8.1 将 `Non-CCP members` 误译为“群众”并漏引对应主卡（2 项）；`CLM-bourdieu-2014-symbolic-violence-and-official` `local_source_path` / `original_pages` 与 `verbatim_quote` 出处跨讲错位；3 处未随 Wave 4 同步修订的既有卡/争鸣仍错误标注 `Jessop (W-015)`、`Bourdieu (W-056)`、`Scott (W-005)` 为“待精读/待入库”；另有 11 张次级 `targets_cards` 与 5 篇次级 `related_debates` 滞留于 `2026-12-09`–`2026-12-12` 未同步纳入 Wave 4 论断。 |
| **P2 微瑕** | **4** | Esping-Andersen 笔记未注表 2.1/2.2 原书 `13.8` vs `14.2` 加和出入且表格页码偏后；两处 `[T3]` 行号范围偏差 1–2 行；Geddes 失效概率绝对百分点在 3 处简写为 `%`。 |

---

## 一、P0 严重硬伤（0 缺陷）

- **0 缺陷**：已核验 Wave 4 全部 16 张新论断卡、8 份精读札记、8 张学者卡、2 张新事件卡、16 张修订实体/理论卡、10 篇修订争鸣卡、术语谱系第 7 节、`L1` 骨干时间线、`L2` 专题时间线及 `events_ledger.jsonl` 之 `[T1]` 字数上限、日历粒度精度（`1979` 年、`1988-12` 月、`1993` 年、`2003` 年）、跨样本分母隔离、Jessop (2016) `postnational workfare regimes` / `enduring austerity state` 原书口径以及 8 部专著抽核 `verbatim_quote` 与 `[T3]` 原典引文，均未发现 P0 级事实、外键、引文伪造或字数越界硬伤。

---

## 二、P1 实质越界、口径混同与跨卡织网脱节（共 7 项）

### P1-1：`L2` 专题时间线第四节将 ILRC `Non-CCP members` 误译为“群众”并漏挂核心依据卡
- **Exact Path**：`/home/xlx/workspace/state/timeline/L2_chronicles/L2_comparative_regimes_welfare_and_rule_by_law.md`
- **原文行号**：`L71`, `L79`
- **缺陷原因**：Ginsburg & Moustafa (2008) Ch. 8（`sources/monographs/ginsburg_moustafa_2008_rule_by_law/ch14_8_the_institutional_diffusion_of_courts.md#L248-L255` Table 8.1 及 `#L1446-L1450`）明确对比 `Non-CCP members`（`90.5%`）与 `CCP members`（`94.9%`），前者含共青团员（CYL）及民主党派/无党派人士，译作“群众”属政治身份口径混同，且与上游 `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation#L36`、`CON-authoritarian-regimes#L26`、`CON-judiciary-and-prosecution#L25`、`CON-constitutionalism-and-rule-of-law#L26` 一致采用的“非党员”冲突。同时 L71 与 L79 仅挂 `CLM-ginsburg-moustafa-2008-functions-of-courts`，漏列实际承载“火警监督”与 ILRC 调查的第 2/8 章论断卡 `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation`。
- **Target -> Replacement**：
```markdown
# Target (L71)
> **核心论断依据**：`CLM-ginsburg-moustafa-2008-functions-of-courts`（`RN-ginsburg-moustafa-2008-rule-by-law`），对照中国 `CLM-wang-2015-partial-rule-of-law` 与 `CLM-ng-he-2017-embedded-courts-typology`

# Replacement (L71)
> **核心论断依据**：`CLM-ginsburg-moustafa-2008-functions-of-courts` · `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation`（`RN-ginsburg-moustafa-2008-rule-by-law`），对照中国 `CLM-wang-2015-partial-rule-of-law` 与 `CLM-ng-he-2017-embedded-courts-typology`
```
```markdown
# Target (L79)
| `1989–2004` | 时段 | **中国 1989《行政诉讼法》“火警监督”兴起与体制精英先行扩散**：1989 立法排除抽象规则与党务决定，“控下不控上”，1990s 案件年增逾 20% 至每年约 10 万件（原告胜诉率 `15%–20%`）；2003–2004 年 ILRC 全国网格调查（`N=7,714`）显示 `90.5%` 群众与 `94.9%` 党员更信任最高院而非地方法院，且政法熟人圈与党员在民事/经济案中先行充当“满意示范者”，维系诉讼扩散而未触发行政诉讼社区外溢（Ginsburg 2008；Landry 2008）。 | `CON-judiciary-and-prosecution`, `CON-constitutionalism-and-rule-of-law`, `CLM-ginsburg-moustafa-2008-functions-of-courts`, `CLM-wang-2015-partial-rule-of-law` |

# Replacement (L79)
| `1989–2004` | 时段 | **中国 1989《行政诉讼法》“火警监督”兴起与体制精英先行扩散**：1989 立法排除抽象规则与党务决定，“控下不控上”，1990s 案件年增逾 20% 至每年约 10 万件（原告胜诉率 `15%–20%`）；2003–2004 年 ILRC 全国网格调查（`N=7,714`）显示 `90.5%` 非党员与 `94.9%` 党员更信任最高院而非地方法院，且政法熟人圈与党员在民事/经济案中先行充当“满意示范者”，维系诉讼扩散而未触发行政诉讼社区外溢（Ginsburg 2008；Landry 2008）。 | `CON-judiciary-and-prosecution`, `CON-constitutionalism-and-rule-of-law`, `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation`, `CLM-wang-2015-partial-rule-of-law` |
```

### P1-2：`L2` 专题时间线第二节“核心论断依据”漏列 3 张 Wave 4 论断主卡
- **Exact Path**：`/home/xlx/workspace/state/timeline/L2_chronicles/L2_comparative_regimes_welfare_and_rule_by_law.md`
- **原文行号**：`L33`（连带影响 `L38–L47` 关联列）
- **缺陷原因**：第二节（`1924–2016`）大量采信 Geddes et al. (2018) 夺权分类、初级军官建党、效忠派清洗与自然死亡危机（L34, L41, L42, L44, L45, L47）及 Svolik (2012) 军事镇压与强党“沉没投资”（L43），但 L33 仅列 `CLM-svolik-2012-power-sharing-and-control` 及未正式成卡指针的 `RN-geddes-2018-how-dictatorships-work`，漏列 `CLM-svolik-2012-military-repression-and-parties`、`CLM-geddes-2018-dictatorial-typology-and-survival` 与 `CLM-geddes-2018-personalization-coups-and-coercion`。
- **Target -> Replacement**：
```markdown
# Target (L33)
> **核心论断依据**：`CLM-svolik-2012-power-sharing-and-control`（`RN-svolik-2012-authoritarian-rule`）及 `RN-geddes-2018-how-dictatorships-work`

# Replacement (L33)
> **核心论断依据**：`CLM-svolik-2012-power-sharing-and-control` · `CLM-svolik-2012-military-repression-and-parties`（`RN-svolik-2012-authoritarian-rule`）及 `CLM-geddes-2018-dictatorial-typology-and-survival` · `CLM-geddes-2018-personalization-coups-and-coercion`（`RN-geddes-2018-how-dictatorships-work`）
```

### P1-3：`CLM-bourdieu-2014-symbolic-violence-and-official` 元数据 `local_source_path` / `original_pages` 与 `verbatim_quote` 出处错位
- **Exact Path**：`/home/xlx/workspace/state/historiography/claims/CLM-bourdieu-2014-symbolic-violence-and-official.md`
- **原文行号**：`L11–L12`（对照 `L13`, `L21`, `L55`）
- **缺陷原因**：L21 `verbatim_quote` 逐字出自 1991-12-05 讲次 `ch18_year_1991-1992_part_5.md#L637-L642`（Polity 原书 `p. 346 / PDF p. 358`），而 L11 `local_source_path` 却指向 1990-01-18 讲次 `ch03_year_1989-1990_part_1.md#L52-L59`（该处为 `"is defined by possession of..."`，即 `[T3]` #1），且 L12 `original_pages` 遗漏了 `p. 346 [PDF p. 358]` 所在章节页段。
- **Target -> Replacement**：
```yaml
# Target (L11-L12)
local_source_path: "sources/monographs/bourdieu_2014_on_the_state/ch03_year_1989-1990_part_1.md#L52-L59"
original_pages: "Polity 2014 edition, pp. 4–12, 31–37, 45–50, 162–186, 197–227 [PDF pp. 16–24, 43–49, 57–62, 174–198, 209–239]"

# Replacement (L11-L12)
local_source_path: "sources/monographs/bourdieu_2014_on_the_state/ch18_year_1991-1992_part_5.md#L637-L642"
original_pages: "Polity 2014 edition, pp. 4–12, 31–37, 45–50, 162–186, 197–227, 345–347 [PDF pp. 16–24, 43–49, 57–62, 174–198, 209–239, 357–359]"
```

### P1-4：`CON-state-apparatuses-branches` 未随 Wave 4 修订且错误保留 `Jessop (W-015)` 为“待精读”
- **Exact Path**：`/home/xlx/workspace/state/cards/concepts/CON-state-apparatuses-branches.md`
- **原文行号**：`L15`, `L51`
- **缺陷原因**：`CLM-jessop-2016-strategic-relational-approach#L15` 与 `CLM-bourdieu-2014-dynastic-to-bureaucratic-field#L14` 均以本卡为 `targets_cards`，但本卡停留在 `2026-12-12`，既未并入杰索普（SRA“国家诸权力”非中性激活机制）与布尔迪厄（官僚场域“国家右手/左手”分化），且 L51 仍误称 `Jessop (W-015)` 为“待精读”，与 `LITERATURE_CATALOG.md#L29` 及 `BIBLIOGRAPHY_WISHLIST.md#L32` 直接冲突。
- **Target -> Replacement**：
```markdown
# Target (L15)
updated_at: "2026-12-12"

# Replacement (L15)
related_claims: ["CLM-jessop-2016-strategic-relational-approach", "CLM-bourdieu-2014-dynastic-to-bureaucratic-field", "CLM-naughton-tsai-2015-sasac-and-party-governance", "CLM-naughton-tsai-2015-tiered-state-capitalism", "CLM-zhou-lian-2017-administrative-subcontracting", "CLM-ng-he-2017-embedded-courts-typology", "CLM-ng-he-2017-administrative-and-political-control", "CLM-ang-2016-directed-improvisation", "CLM-lieberthal-lampton-1992-fragmented-authoritarianism", "CLM-mertha-2008-fragmented-authoritarianism-2", "CLM-zhou-2003-bounded-rationality-and-incomplete-contracts", "CLM-marx-1871-centralized-state-machinery-smash"]
updated_at: "2026-12-15"
```
```markdown
# Target (L50-L51)
- 已入库精读：Naughton & Tsai (2015) `W-065`（`CLM-naughton-tsai-2015-sasac-and-party-governance`、`CLM-naughton-tsai-2015-tiered-state-capitalism`）、周黎安（2017）`W-023`（`CLM-zhou-lian-2017-administrative-subcontracting`）、Ng & He (2017) `W-066`（`CLM-ng-he-2017-administrative-and-political-control`）、Ang (2016) `W-068`（`CLM-ang-2016-directed-improvisation`）、Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`）、周雪光（2003）`W-074`（`RN-zhou-2003-ten-lectures`、`CLM-zhou-2003-bounded-rationality-and-incomplete-contracts`）、Lieberthal & Lampton (1992) `W-077`（`RN-lieberthal-lampton-1992-fragmented-authoritarianism`、`CLM-lieberthal-lampton-1992-fragmented-authoritarianism`）、Mertha (2008) `W-082`（`RN-mertha-2008-chinas-water-warriors`、`CLM-mertha-2008-fragmented-authoritarianism-2`）。
- 待精读：Weber (`W-006`)、Poulantzas (`W-012`)、Jessop (`W-015`)。

# Replacement (L50-L51)
- 已入库精读：Jessop (2016) `W-015`（`CLM-jessop-2016-strategic-relational-approach`）、Bourdieu (2014) `W-056`（`CLM-bourdieu-2014-dynastic-to-bureaucratic-field`）、Naughton & Tsai (2015) `W-065`（`CLM-naughton-tsai-2015-sasac-and-party-governance`、`CLM-naughton-tsai-2015-tiered-state-capitalism`）、周黎安（2017）`W-023`（`CLM-zhou-lian-2017-administrative-subcontracting`）、Ng & He (2017) `W-066`（`CLM-ng-he-2017-administrative-and-political-control`）、Ang (2016) `W-068`（`CLM-ang-2016-directed-improvisation`）、Xu (2011) `W-024`（`RN-xu-2011-fundamental-institutions-china`、`CLM-xu-2011-rda-and-personnel-control`）、周雪光（2003）`W-074`（`RN-zhou-2003-ten-lectures`、`CLM-zhou-2003-bounded-rationality-and-incomplete-contracts`）、Lieberthal & Lampton (1992) `W-077`（`RN-lieberthal-lampton-1992-fragmented-authoritarianism`、`CLM-lieberthal-lampton-1992-fragmented-authoritarianism`）、Mertha (2008) `W-082`（`RN-mertha-2008-chinas-water-warriors`、`CLM-mertha-2008-fragmented-authoritarianism-2`）。
- 待精读：Weber (`W-006`)、Poulantzas (`W-012`)。
```

### P1-5：`DEB-corporatism-corruption-and-technocracy` 未随 Wave 4 同步更新且错误保留 `布尔迪厄 W-056` 为“待精读”
- **Exact Path**：`/home/xlx/workspace/state/historiography/debates/DEB-corporatism-corruption-and-technocracy.md`
- **原文行号**：`L10`, `L22`, `L26`
- **缺陷原因**：`SCH-bourdieu-pierre#L18` 与 `CON-symbolic-power-and-state-rituals#L14, L41` 均将布尔迪厄象征暴力研究指向本争鸣卡，但本卡停留在 `2026-12-12`，L22 与 L26 仍标注“布尔迪厄 `W-056` 已入库待精读”，漏挂已入库的 `CLM-bourdieu-2014-symbolic-violence-and-official` 与 `CLM-bourdieu-2014-dynastic-to-bureaucratic-field`。
- **Target -> Replacement**：
```markdown
# Target (L10)
updated_at: "2026-12-12"

# Replacement (L10)
updated_at: "2026-12-15"
```
```markdown
# Target (L22)
| 反政治机器与国家象征暴力 | 弗格森 (1990)、布尔迪厄 (2014) `SCH-ferguson-james`, `SCH-bourdieu-pierre` | 技术官僚把土地占有与阶级冲突包装为待专家求解的“技术工程/国标问题”以实现去政治化（反政治机器）；布尔迪厄则进一步指出国家垄断文凭、户籍分类与法定头衔的“象征暴力”，使社会等级看似客观自然 | `CLM-scott-1998-high-modernism-and-metis`（极端现代主义批判关联；弗格森 `W-055` 待入库；布尔迪厄 `W-056` 已入库待精读） | 过度强调“专家话语去政治化”易掩盖现实中各行业技术标准制定委员会内部激烈的部门与企业利益角力 |

# Replacement (L22)
| 反政治机器与国家象征暴力 | 弗格森 (1990)、布尔迪厄 (2014) `SCH-ferguson-james`, `SCH-bourdieu-pierre` | 技术官僚把土地占有与阶级冲突包装为待专家求解的“技术工程/国标问题”以实现去政治化（反政治机器）；布尔迪厄则进一步指出国家垄断合法物理与象征暴力（*nomos* 分类权及文凭勋衔“元资本银行”），将历史建构转化为不问自答的 *doxa* 默从，并在官僚场域内部衍生“国家右手 vs 左手”之争 | `CLM-bourdieu-2014-symbolic-violence-and-official`, `CLM-bourdieu-2014-dynastic-to-bureaucratic-field`, `CLM-scott-1998-high-modernism-and-metis`（弗格森 `W-055` 待入库） | 过度强调“专家话语去政治化”与 *doxa* 默从易掩盖技术标准委员会内部的部门利益角力，且国家解体期（如 1991 苏东）亦会骤然撕裂象征信念 |
```
```markdown
# Target (L26)
2. **已入库精读与待检验材料**：周雪光《组织社会学十讲》（`W-074`，`CLM-zhou-2003-institutional-isomorphism-and-legitimacy`）、Ang (2020) `W-054` 及 Scott (1998) `W-005` 极端现代主义批判已精读入库；布尔迪厄 *On the State* (`W-056`) 已入库待精读；待入库 Schmitter (1974) `W-053`、Ferguson (1990) `W-055`。

# Replacement (L26)
2. **已入库精读与待检验材料**：布尔迪厄《论国家》（`W-056`，`CLM-bourdieu-2014-symbolic-violence-and-official`、`CLM-bourdieu-2014-dynastic-to-bureaucratic-field`）、周雪光《组织社会学十讲》（`W-074`，`CLM-zhou-2003-institutional-isomorphism-and-legitimacy`）、Ang (2020) `W-054` 及 Scott (1998) `W-005` 极端现代主义批判已精读入库；待入库 Schmitter (1974) `W-053`、Ferguson (1990) `W-055`。
```

### P1-6：`DEB-digital-state-surveillance-and-biopolitics` 未随 Wave 4 同步更新且错误保留 `Scott (W-005)` 为“待专著入库”
- **Exact Path**：`/home/xlx/workspace/state/historiography/debates/DEB-digital-state-surveillance-and-biopolitics.md`
- **原文行号**：`L10`, `L20`, `L25`
- **缺陷原因**：`CLM-anderson-1991-census-map-museum#L24` 与 `SCH-anderson-benedict#L18` 显式指向本争鸣卡，但本卡仍停留在 `2026-12-09`：未纳入安德森第 10 章“玻璃屋”总体分类网格、序列化治理与注 37 印尼政治身份证谱系，且 L20 仍误标 `—（待专著入库 W-005, W-058）`（忽略早已精读入库的 `Scott (1998) W-005` 论断卡及 Wave 4 的 `CLM-anderson-1991-census-map-museum`）。
- **Target -> Replacement**：
```markdown
# Target (L10)
updated_at: "2026-12-09"

# Replacement (L10)
updated_at: "2026-12-15"
```
```markdown
# Target (L20)
| 超清晰化与社会信用祛魅 | 斯科特 (1998)、当代中国数字治理研究 `SCH-scott-james` | 数字国家将传统户籍、土地与税号升级为实时可计算的“超清晰化”网络；严肃研究须严防西方媒体对所谓单一全国集中“社会信用打分黑镜”的夸张误读，实证拆解各地红黑名单、司法失信与防疫健康码的分权碎片化现实 | —（待专著入库 `W-005`, `W-058`） | 易陷入“技术全能自动化统治”幻觉，忽视地方数据孤岛、系统割据及基层执行者形式化打卡规避 |

# Replacement (L20)
| 超清晰化、殖民序列化网格与社会信用祛魅 | 斯科特 (1998)、安德森 (1991)、当代中国数字治理研究 `SCH-scott-james`, `SCH-anderson-benedict` | 斯科特揭示户籍、地籍与永久姓氏清晰化工程之赋能与致盲两面性；安德森则溯源 1870s 后殖民“玻璃屋”人口普查（排他非分数序列）、徽标地图至后殖民政治身份证的总体分类网格，提醒在当代实证拆解各地红黑名单与数据孤岛的分权碎片化现实 | `CLM-scott-1998-legibility-and-cadastral-mapping`, `CLM-scott-1998-high-modernism-and-metis`, `CLM-anderson-1991-census-map-museum`（`W-058` 待入库） | 易陷入“技术全能自动化统治”幻觉，且安德森第 10 章经验限于东南亚及殖民史，不能直接替代当代数据孤岛与基层形式化规避的实证检验 |
```
```markdown
# Target (L25)
2. **待检验关键材料**：Foucault *Security, Territory, Population* (`W-057`)、数字治理与公民身份/户籍改革核心文献 (`W-058`, `W-059`)。

# Replacement (L25)
2. **已入库精读与待检验材料**：Scott (1998) `W-005`（`CLM-scott-1998-legibility-and-cadastral-mapping`）与 Anderson (1991) `W-046`（`CLM-anderson-1991-census-map-museum`）已精读入库；待入库 Foucault *Security, Territory, Population* (`W-057`)、数字治理与公民身份/户籍改革核心文献 (`W-058`, `W-059`)。
```

### P1-7：Wave 4 其余次级 `targets_cards`（11 张实/理卡）与 `related_debates`（5 篇争鸣卡）跨卡织网同步缺口
- **Exact Paths & 原文行号**：
  - 未修订的 `targets_cards`（11 张，含显式 `qualifies` 目标 `THE-bellicist-state-formation`）：
    1. `/home/xlx/workspace/state/cards/theories/THE-bellicist-state-formation.md` (`L15` `updated_at: "2026-12-10"` — `CLM-easter-2012-coercive-vs-contractual-tax-states#L12, L22` 显式标注 `qualifies: ["THE-bellicist-state-formation"]`)
    2. `/home/xlx/workspace/state/cards/concepts/CON-ideological-state-apparatus.md` (`L15` `updated_at: "2026-12-12"` — `CLM-anderson-1991-print-capitalism-and-official-nationalism#L16`、`CLM-bourdieu-2014-symbolic-violence-and-official#L14` 目标卡)
    3. `/home/xlx/workspace/state/cards/concepts/CON-empire-and-frontier-governance.md` (`L15` `updated_at: "2026-12-09"` — `CLM-anderson-1991-print-capitalism-and-official-nationalism#L15` 目标卡)
    4. `/home/xlx/workspace/state/cards/concepts/CON-production-regime.md` (`L15` `updated_at: "2026-12-12"` — `CLM-esping-andersen-1990-decommodification-and-three-worlds#L18` 目标卡)
    5. `/home/xlx/workspace/state/cards/concepts/CON-democratic-institutions.md` (`L15` `updated_at: "2026-12-10"` — `CLM-esping-andersen-1990-decommodification-and-three-worlds#L17` 目标卡)
    6. `/home/xlx/workspace/state/cards/concepts/CON-corporatism-and-state-society-mediation.md` (`L15` `updated_at: "2026-12-12"` — `CLM-esping-andersen-1990-welfare-stratification-and-coalitions#L17` 目标卡)
    7. `/home/xlx/workspace/state/cards/concepts/CON-citizenship-hukou-and-demography.md` (`L15` `updated_at: "2026-12-12"` — `CLM-esping-andersen-1990-welfare-stratification-and-coalitions#L18` 目标卡)
    8. `/home/xlx/workspace/state/cards/concepts/CON-central-local-relations.md` (`L15` `updated_at: "2026-12-12"` — `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation#L14` 目标卡)
    9. `/home/xlx/workspace/state/cards/concepts/CON-regulatory-state-and-antitrust.md` (`L15` `updated_at: "2026-12-10"` — `CLM-jessop-2016-metagovernance-and-variegated-capitalism#L15` 目标卡)
    10. `/home/xlx/workspace/state/cards/concepts/CON-emergency-state-and-crisis-governance.md` (`L15` `updated_at: "2026-12-09"` — `CLM-jessop-2016-metagovernance-and-variegated-capitalism#L15` 目标卡)
    11. `/home/xlx/workspace/state/cards/institutions/INS-party-state-nomenklatura-and-committees.md` (`L15` `updated_at: "2026-12-10"` — `CLM-svolik-2012-military-repression-and-parties#L14` 目标卡)
  - 未修订的 `related_debates`（5 篇，均在对应 `CLM-*` 的 `related_debates` 列表中但尚未写入对应 Wave 4 论断）：
    1. `/home/xlx/workspace/state/historiography/debates/DEB-party-state-vs-fascism-and-transformation.md` (`L10` `updated_at: "2026-12-12"`)
    2. `/home/xlx/workspace/state/historiography/debates/DEB-central-local-governance-paradox.md` (`L10` `updated_at: "2026-12-12"`)
    3. `/home/xlx/workspace/state/historiography/debates/DEB-production-regime-and-state-mediation.md` (`L10` `updated_at: "2026-12-12"`)
    4. `/home/xlx/workspace/state/historiography/debates/DEB-democratic-institutions-and-capitalism.md` (`L10` `updated_at: "2026-12-09"`)
    5. `/home/xlx/workspace/state/historiography/debates/DEB-state-collapse-revolution-and-reconstruction.md` (`L10` `updated_at: "2026-12-10"`)
- **缺陷原因**：Wave 4 仅完成 16 张主卡与 10 篇主争鸣卡（`debate:` 单值字段）的修订，导致上述 11 张 `targets_cards`（其中 `THE-bellicist-state-formation` 更承担 Easter“逆向蒂利命题”直接修正落点，`CON-ideological-state-apparatus` 承担 Bourdieu 对 Althusser ISA 的直接批驳）与 5 篇 `related_debates` 未回写对应 Wave 4 论断与 `[T3]` 入库索引，形成“论断声明已挂载、目标卡未接收”的半边脱节。
- **Target -> Replacement**（以直接承担理论修正与直接批驳的两张关键卡为例给出示范修补块；其余 9 卡与 5 篇争鸣卡须按同口径补入 `[T2]` 机制、`[T3]` 文献锚点并更新 `updated_at: "2026-12-15"`）：
```markdown
# Target (/home/xlx/workspace/state/cards/theories/THE-bellicist-state-formation.md, L45-L46)
- 已入库精读：Tilly (1990/1992) `W-001`（`RN-tilly-1990-coercion-capital`、`CLM-tilly-1990-coercion-capital-paths`、`CLM-tilly-1990-war-extraction-bargaining`）、Hui (2005) `W-004`（`RN-hui-2005-war-and-state-formation`、`CLM-hui-2005-self-strengthening-vs-balancing`、`CLM-hui-2005-state-formation-divergence`）。
- 待精读：Spruyt (1994) `W-008`。

# Replacement (/home/xlx/workspace/state/cards/theories/THE-bellicist-state-formation.md, L45-L46；并同步更新 L15 updated_at: "2026-12-15" 及 [T2] 补入“逆向蒂利命题”）
- 已入库精读：Tilly (1990/1992) `W-001`（`RN-tilly-1990-coercion-capital`、`CLM-tilly-1990-coercion-capital-paths`、`CLM-tilly-1990-war-extraction-bargaining`）、Hui (2005) `W-004`（`RN-hui-2005-war-and-state-formation`、`CLM-hui-2005-self-strengthening-vs-balancing`、`CLM-hui-2005-state-formation-divergence`）、Easter (2012) `W-062`（`CLM-easter-2012-coercive-vs-contractual-tax-states` 对后共产主义“从国向社再分配”的逆向蒂利修正）。
- 待精读：Spruyt (1994) `W-008`。
```
```markdown
# Target (/home/xlx/workspace/state/cards/concepts/CON-ideological-state-apparatus.md, L48-L49)
- 已入库精读：Dickson (2021) `W-069`（`CLM-dickson-2021-public-support-and-recentralization`、`CLM-dickson-2021-responsive-authoritarianism`）、Ong (2022) `W-067`（`CLM-ong-2022-brokers-control-and-backfire`）、O'Brien & Li (2006) `W-040`（`CLM-obrien-li-2006-rightful-resistance-mechanism`、`CLM-obrien-li-2006-selective-implementation`）、Mertha (2008) `W-082`（`RN-mertha-2008-chinas-water-warriors`、`CLM-mertha-2008-issue-framing-and-hydro-politics`、`CLM-mertha-2008-fragmented-authoritarianism-2`）、Heilmann & Perry (2011) `W-080`（`RN-heilmann-perry-2011-maos-invisible-hand`、`CLM-heilmann-perry-2011-guerrilla-policy-style`）。
- 待精读：Althusser (1970) & Gramsci (1971) `W-016`、Wedeen (1999) & Kuran (1995) `W-017`。

# Replacement (/home/xlx/workspace/state/cards/concepts/CON-ideological-state-apparatus.md, L48-L49；并同步更新 L15 updated_at: "2026-12-15" 及 [T2] 补入布尔迪厄对“悲观功能主义/ISA”的批判与安德森官方民族主义）
- 已入库精读：Bourdieu (2014) `W-056`（`CLM-bourdieu-2014-symbolic-violence-and-official` 批驳 ISA 式“悲观功能主义”与虚假意识论）、Anderson (1991) `W-046`（`CLM-anderson-1991-print-capitalism-and-official-nationalism` 官方民族主义教育—印刷吸纳）、Dickson (2021) `W-069`（`CLM-dickson-2021-public-support-and-recentralization`、`CLM-dickson-2021-responsive-authoritarianism`）、Ong (2022) `W-067`（`CLM-ong-2022-brokers-control-and-backfire`）、O'Brien & Li (2006) `W-040`（`CLM-obrien-li-2006-rightful-resistance-mechanism`、`CLM-obrien-li-2006-selective-implementation`）、Mertha (2008) `W-082`（`RN-mertha-2008-chinas-water-warriors`、`CLM-mertha-2008-issue-framing-and-hydro-politics`、`CLM-mertha-2008-fragmented-authoritarianism-2`）、Heilmann & Perry (2011) `W-080`（`RN-heilmann-perry-2011-maos-invisible-hand`、`CLM-heilmann-perry-2011-guerrilla-policy-style`）。
- 待精读：Althusser (1970) & Gramsci (1971) `W-016`、Wedeen (1999) & Kuran (1995) `W-017`。
```

---

## 三、P2 微瑕（共 4 项）

### P2-1：`RN-esping-andersen-1990-three-worlds` 表 2.1/2.2 页码偏后且未注美国原书加和出入
- **Exact Path**：`/home/xlx/workspace/state/reading-notes/RN-esping-andersen-1990-three-worlds.md`
- **原文行号**：`L45`
- **缺陷原因**：原书 Table 2.2（`ch06#L901-L902`, `p. 52`）确印美国总分为 `13.8`，而 Table 2.1（`ch06#L775, L796, L817`, `p. 50`）三项分别印为养老 `7.0`、病假 `0.0`、失业 `7.2`（相加为 `14.2`），属于原书著名内部排印/舍入差异；本行并列引用却未加注提示，且末尾页码仅标 `pp. 53–54`（实为表后分析页，表格本身在 `pp. 50, 52`）。
- **Target -> Replacement**：
```markdown
# Target (L45)
    - **低去商品化集群（自由主义/盎格鲁-撒克逊）**：澳大利亚 `13.0`、美国 `13.8`、新西兰 `17.1`、加拿大 `22.0`、爱尔兰 `23.3`、英国 `23.4`（其中美国无联邦病假立法计 `0.0`，养老 `7.0`、失业 `7.2`；英国 1950 年因贝弗里奇改革曾居首，后因工党执政断续而滑落，`pp. 53–54`）。

# Replacement (L45)
    - **低去商品化集群（自由主义/盎格鲁-撒克逊）**：澳大利亚 `13.0`、美国 `13.8`、新西兰 `17.1`、加拿大 `22.0`、爱尔兰 `23.3`、英国 `23.4`（其中 Table 2.1 记美国无联邦病假立法计 `0.0`、养老 `7.0`、失业 `7.2`，三项直加为 `14.2` 而原书 Table 2.2 总分径印作 `13.8`；英国 1950 年因贝弗里奇改革曾居首，后因工党执政断续而滑落，`pp. 50, 52–54`）。
```

### P2-2：`CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation` `[T3]` #4 标题行号范围偏晚 1 行
- **Exact Path**：`/home/xlx/workspace/state/historiography/claims/CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation.md`
- **原文行号**：`L50`（对照 `L51`）
- **缺陷原因**：L50 题注写 `#L1451-L1468`，但引文首句 `"Instead,"` 始于 `ch14_8_the_institutional_diffusion_of_courts.md#L1450` 行尾（如 L51 末尾所标 `#L1450-L1454`），且未引用 `L1465-L1468`。
- **Target -> Replacement**：
```markdown
# Target (L50)
4. **党内体制资本驱动扩散的悖论**（`sources/monographs/ginsburg_moustafa_2008_rule_by_law/ch14_8_the_institutional_diffusion_of_courts.md#L1451-L1468`，原书 `p. 234` / `PDF p. 246`）：

# Replacement (L50)
4. **党内体制资本驱动扩散的悖论**（`sources/monographs/ginsburg_moustafa_2008_rule_by_law/ch14_8_the_institutional_diffusion_of_courts.md#L1450-L1464`，原书 `p. 234` / `PDF p. 246`）：
```

### P2-3：`CLM-bourdieu-2014-symbolic-violence-and-official` `[T3]` #4 末段行号多框 2 行
- **Exact Path**：`/home/xlx/workspace/state/historiography/claims/CLM-bourdieu-2014-symbolic-violence-and-official.md`
- **原文行号**：`L55`（对照 `L59`）
- **缺陷原因**：L59 引文止于 `"what I call the state nobility."`（对应 `ch18_year_1991-1992_part_5.md#L642`），L643–L644 已进入 `"I published The State Nobility in 1989..."` 新句。
- **Target -> Replacement**：
```markdown
# Target (L55)
4. **国家 1 制造国家 2、元资本与象征资本中央银行（1990-01-25, 1991-02-21, 1991-03-07, 1991-12-05，`ch04_year_1989-1990_part_2.md` [p. 32 / PDF p. 44] `#L341-L347`；`ch11_year_1990-1991_part_4.md` [p. 197 / PDF p. 209] `#L932-L936`；`ch12_year_1990-1991_part_5.md` [p. 217 / PDF p. 229] `#L648-L652`；`ch18_year_1991-1992_part_5.md` [p. 346 / PDF p. 358] `#L637-L644`）**：

# Replacement (L55)
4. **国家 1 制造国家 2、元资本与象征资本中央银行（1990-01-25, 1991-02-21, 1991-03-07, 1991-12-05，`ch04_year_1989-1990_part_2.md` [p. 32 / PDF p. 44] `#L341-L347`；`ch11_year_1990-1991_part_4.md` [p. 197 / PDF p. 209] `#L932-L936`；`ch12_year_1990-1991_part_5.md` [p. 217 / PDF p. 229] `#L648-L652`；`ch18_year_1991-1992_part_5.md` [p. 346 / PDF p. 358] `#L637-L642`）**：
```

### P2-4：Geddes et al. (2018) 政体崩溃率/干预概率绝对百分点变化简写为 `%`
- **Exact Paths & 原文行号**：
  - `/home/xlx/workspace/state/historiography/claims/CLM-geddes-2018-dictatorial-typology-and-survival.md#L26`
  - `/home/xlx/workspace/state/historiography/debates/DEB-authoritarian-resilience-and-breakdown.md#L19`
  - `/home/xlx/workspace/state/glossary/CONCEPT_GENEALOGY_INDEX.md#L138`
- **缺陷原因**：原书 Figure 8.5（`ch08#L801-L812`）与 Figure 7.2（`ch07#L708-L710`）给出的是绝对概率差（`+4.6 / -3.0 / -9.3 / +0.6` 与 `+5.7 / +1.7` 个百分点，如 `CLM-geddes-2018-dictatorial-typology-and-survival.md#L45-L46` 及 `CLM-geddes-2018-personalization-coups-and-coercion.md#L37` 所严守），但上述三处简写为 `%`，易与相对比例变化混淆。
- **Target -> Replacement**：
```markdown
# Target (/home/xlx/workspace/state/historiography/claims/CLM-geddes-2018-dictatorial-typology-and-survival.md, L26)
作者以1946–2010年280个独裁政体数据，用夺权前外生特征（继承政党与军方主导）及逐年个人化指数修正静态三分法：集体军事政体最脆弱（年垮台率较文人政体高4.6%），继承政党集体统治最稳固（年垮台率低9.3%），个人集权延长军政权寿命却削弱政党政体韧性。

# Replacement
作者以1946–2010年280个独裁政体数据，用夺权前外生特征（继承政党与军方主导）及逐年个人化指数修正静态三分法：集体军事政体最脆弱（年垮台率较文人政体高4.6个百分点），继承政党集体统治最稳固（年垮台率低9.3个百分点），个人集权延长军政权寿命却削弱政党政体韧性。
```
```markdown
# Target (/home/xlx/workspace/state/historiography/debates/DEB-authoritarian-resilience-and-breakdown.md, L19 局部)
降低军政权崩溃率（+4.6%→-3.0%），却摧毁继承政党接班使优势归零（-9.3%→+0.6%）

# Replacement
降低军政权崩溃率（+4.6→-3.0 个百分点），却摧毁继承政党接班使优势归零（-9.3→+0.6 个百分点）
```
```markdown
# Target (/home/xlx/workspace/state/glossary/CONCEPT_GENEALOGY_INDEX.md, L138 局部)
揭示个人化在军政权延寿（`+4.6%→-3.0%`）而在继承政党毁灭接班韧性（`-9.3%→+0.6%`）；证明**效忠派准军事力量（35%）**凭“命运捆绑”推高干预晋升（`+5.7%`）与清洗（`+1.7%`）。

# Replacement
揭示个人化在军政权延寿（`+4.6→-3.0` 百分点）而在继承政党毁灭接班韧性（`-9.3→+0.6` 百分点）；证明**效忠派准军事力量（35%）**凭“命运捆绑”推高干预晋升（`+5.7` 百分点）与清洗（`+1.7` 百分点）。
```

---

## 四、已核验无缺陷维度清单（`0 缺陷`）

- **14 张 Wave 4 论断卡**：`0 缺陷`（已核验范围：Anderson 2 卡、Bourdieu `dynastic-to-bureaucratic-field`、Easter 2 卡、Esping-Andersen 2 卡、Geddes `personalization-coups-and-coercion`、Ginsburg & Moustafa `functions-of-courts`、Jessop 2 卡、Svolik 2 卡之 `[T1]` 字数、原典直引、行号锚点及核心数字/样本边界；另 `CLM-geddes-2018-dictatorial-typology-and-survival` 与 `CLM-ginsburg-moustafa-2008-administrative-control-and-fragmentation` 除上述 P2 外其余核验项 `0 缺陷`）。
- **7 份 Wave 4 精读札记**：`0 缺陷`（已核验范围：`RN-anderson-1991-imagined-communities`、`RN-bourdieu-2014-on-the-state`、`RN-easter-2012-capital-coercion-postcommunist`、`RN-geddes-2018-how-dictatorships-work`、`RN-ginsburg-moustafa-2008-rule-by-law`、`RN-jessop-2016-the-state`、`RN-svolik-2012-authoritarian-rule` 之章节页码、原典引用与边界提示）。
- **8 张 Wave 4 学者卡**：`0 缺陷`（已核验范围：全部 8 位/组学者卡之 `[T1]` 字数、`status: grounded`、`updated_at: "2026-12-15"` 与对应论断卡索引）。
- **2 张 Wave 4 新事件卡**：`0 缺陷`（已核验范围：`EVT-1979-authoritarian-courts-turning-points` 与 `EVT-1993-postcommunist-tax-divergence` 之多时点粒度精度、`[T1]` 字数及 `updated_at: "2026-12-15"`）。
- **16 张 Wave 4 已修订实体/理论卡**：`0 缺陷`（已核验范围：`CON-authoritarian-regimes`、`THE-comparative-authoritarianism`、`CON-party-state-system`、`CON-coercive-state-apparatus`、`INS-military-police-security-organs`、`CON-welfare-state-and-social-reproduction`、`CON-fiscal-taxation-system`、`CON-judiciary-and-prosecution`、`CON-constitutionalism-and-rule-of-law`、`CON-modern-state`、`CON-state-formation`、`THE-state-autonomy-and-capacity`、`CON-macroeconomic-regulation`、`CON-nationalism-and-state-identity`、`CON-colonial-and-postcolonial-state`、`CON-symbolic-power-and-state-rituals` 之 `[T1]` 字数、样本口径隔离、`updated_at: "2026-12-15"` 及跨学派平衡）。
- **9 篇 Wave 4 已修订争鸣卡**：`0 缺陷`（已核验范围：`DEB-sovereignty-empire-and-postcolonial-state`、`DEB-ideology-belief-vs-compliance`、`DEB-state-formation-war-vs-class`、`DEB-capitalist-state-autonomy-and-class`、`DEB-fiscal-extraction-state-capacity`、`DEB-coercion-civil-military-and-repression`、`DEB-law-courts-and-state-of-exception`、`DEB-monetary-welfare-land-and-regulation`、`DEB-state-intervention-developmental-vs-neoliberal`；另 `DEB-authoritarian-resilience-and-breakdown` 除 P2-4 外其余核验项 `0 缺陷`）。
- **骨干时间线与事件台账**：`0 缺陷`（已核验范围：`timeline/L1_milestones/L1_state_evolution_backbone.md` 与 `timeline/events_ledger.jsonl` 全 44 条日历粒度、ISO 序列与 Wave 4 事件锚点；`L2_comparative_regimes_welfare_and_rule_by_law.md` 第一、三、五节 `0 缺陷`）。
- **术语谱系第 7 节（`CONCEPT_GENEALOGY_INDEX.md`）**：除 P2-4（第 6 组百分点简写）外，`0 缺陷`（已核验范围：第 1–7 组核心概念辨析、Jessop 2016 vs 2002 用语防混及样本分母标注）。
