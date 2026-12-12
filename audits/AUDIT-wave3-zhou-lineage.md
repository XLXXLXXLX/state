# Wave 3 辩证审计全维度收官报告（周雪光学术谱系与 13 部核心文献入库）

> **审计署名与模型溯源声明**：`Phase 1 异构 codex/gpt-6.1-terra + Phase 2 同源受限（无其他异构可用模型接续）gemini-4-hydrogen 独立上下文补全审计`
> **审计范围**：Wave 3 新增 26 张 `CLM-*`、10 份 `SCH-*`、8 份 `DEB-*`、`glossary/CONCEPT_GENEALOGY_INDEX.md` §六、`timeline/L2_chronicles/L2_organizational_sociology_and_governance_lineage.md`、`timeline/L1_milestones/L1_state_evolution_backbone.md`、`timeline/events_ledger.jsonl`、26 张更新 `cards/` + 3 张新增 `cards/events/`、`graph/edges.jsonl` 及对应 `RN-*` 与 `sources/` 原文核对。
> **缺陷汇总**：总计 **P0 = 3 项（含 Phase 1 两项及 Phase 2 扩展延伸一项，共 9 处修复点）**、**P1 = 10 项（Phase 1 五项 + Phase 2 新增五项）**、**P2 = 6 项（Phase 1 两项 + Phase 2 新增四项）**。

---

## 一、P0 致命缺陷（事实 / 因果倒置 / 口径混同 / 区间上限断言）

### [Phase 1 检出并完整保留]
1. **将改革后指标倒置成改革前因**
   - **Exact Path 1**：`historiography/claims/CLM-whiting-2006-cadre-evaluation-and-fiscal-contracting.md` 第 2 节第 4 点（L35）
     - `Target -> Replacement`：`预算收入/GDP 占比跌至 1994 年 12.7% 后，中央于 1994 年推行分税制` → `此前预算收入/GDP 占比长期下降，中央于 1993 年决定、1994 年推行分税制；该比重在 1994 年为 12.7%`
   - **Exact Path 2**：`timeline/L2_chronicles/L2_organizational_sociology_and_governance_lineage.md` §3.1（L57）
     - `Target -> Replacement`：`当预算内/GDP 跌至 1994 年 12.7% 倒逼出` → `面对此前预算内收入占 GDP 比重长期下降，中央决定实施`
   - **Exact Path 3**：`reading-notes/RN-whiting-2006-power-and-wealth.md` §7.1（L76）
     - `Target -> Replacement`：`从 1978 年 34% 跌至 1994 年 12.7%（...），倒逼 1993 年 11 月` → `此前持续下降促成 1993 年 11 月的改革决定；1994 年比重为 12.7%`
   - **原文依据**：`sources/monographs/whiting_2006_power_and_wealth/ch11_pages_276-300.md#L816-L857` 同时给出 1994 年值（12.7%）与 1993 年 11 月改革决定；后者不能由尚未发生的全年结果倒逼。

2. **瀑布沟估计区间上限被当作确定人数**
   - **Exact Path 1**：`cards/events/EVT-2004-fa2-hydro-policy-entrepreneurship.md` `[T1]`（L19）
   - **Exact Path 2**：`timeline/L1_milestones/L1_state_evolution_backbone.md` 2004 行（L34）
   - **Exact Path 3**：`timeline/events_ledger.jsonl` 的 `TL-2003-2004-dujiangyan-nujiang-fa2-turning-point`（L37）
   - `Target -> Replacement`（以上三处）：`十万人抗议` → `约 5–10 万人抗议（估计数不一）`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch05_3_from_policy_conflict_to_political_show.md#L216` 明言估计约五至十万并有分歧。

### [Phase 2 扩展检出（同源漏改与口径混同）]
3. **1994 年 12.7% 因果倒置延伸至政策卡、事件卡与争鸣卡，且争鸣卡将“全国预算收入/GDP 比重”混同为“中央汲取率”**
   - **Exact Path 1**：`cards/policies/POL-tax-sharing-reform-1994.md` §2.1（L25）
     - `Target -> Replacement`：`在预算收入/GDP 跌至 1994 年 12.7% 后` → `因预算收入占 GDP 比重自 1978 年 34% 持续下滑（至 1994 年达 12.7%），中央遂于 1993 年 11 月决定推行分税制，改革后`
   - **Exact Path 2**：`cards/events/EVT-1980-fiscal-contracting-fenzao-chifan.md` §2.1（L25）
     - `Target -> Replacement`：`全国预算收入占 GDP 比重跌至 1994 年 12.7%，最终倒逼 1994 年分税制与 1996 年预算外整顿` → `全国预算收入占 GDP 比重长期下滑（1978 年 34%，至 1994 年达 12.7%），此前持续下降促成 1993 年 11 月决定并于 1994 年实施分税制，随后推行 1996 年预算外整顿`
   - **Exact Path 3**：`cards/events/EVT-1980-fiscal-contracting-fenzao-chifan.md` §2.2 边表（L34）
     - `Target -> Replacement`：`长期共谋避税与预算比重跌至 12.7% 倒逼中央推行 1994 分税制与国地税分设` → `长期共谋避税与预算比重自 1978 年 34% 持续下滑促成中央推行 1994 分税制与国地税分设（1994 年预算收入/GDP 比重为 12.7%）`
   - **Exact Path 4（双重 P0：因果倒置 + 分子分母口径混同）**：`historiography/debates/DEB-fiscal-extraction-state-capacity.md` §[T2] 表格第 2 行（L20）
     - `Target -> Replacement`：`终致中央汲取率跌至 12.7% 并倒逼 1994 分税制` → `伴随全国预算内收入占 GDP 比重长期下降（1978 年 34%，至 1994 年达 12.7%），促成 1993 年决定并于 1994 年推行分税制`
   - **原文依据**：`sources/monographs/whiting_2006_power_and_wealth/ch11_pages_276-300.md#L816-L862` 明确区分“两个比重”——`budgetary revenue as a share of GDP fell from 34 percent in 1978 to 12.7 percent in 1994` 是**全口径预算内收入占 GDP 比重**，而非“中央汲取率”（`central government revenue as a share of total budgetary revenue` 为另一独立比率）。

---

## 二、P1 重要缺陷（学派/情态越界、过度外推、口径/样本边界失准）

### [Phase 1 检出并完整保留]
1. **将决定性胜利的条件扩大为任何政策改变的必要条件**
   - **Exact Path**：`historiography/debates/DEB-grassroots-state-penetration-vs-autonomy.md`（L22），依法抗争与政策扩域一行
   - `Target -> Replacement`：`指出非物质公共品框架与体制内政策企业家结盟方可改写宏观政策` → `指出政策企业家在所研究案例中似乎是政策改变的必要条件；要取得决定性胜利，还需动员新群体并以议题框架压倒官方框架，政策改变也可能妥协或不持久`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch03_1_china_s_hydraulic_society.md#L256`，作者区分 policy change 与 decisive victory，且未将非物质公共品框架表述为所有政策改变的必要条件。

2. **单次抗争的组织情况被写成无条件的历史事实**
   - **Exact Path**：`cards/events/EVT-1989-unorganized-interests-and-retrenchment.md` §2.1（L24）
   - `Target -> Replacement`：`既无自主地下组织发起亦无统一蓝图` → `周雪光认为，既有证据不足以证明少数非正式异议团体发起或有能力组织如此大规模的公开抗争；抗议过程中仍成立了学生自治组织`
   - **原文依据**：`sources/articles/zhou_1993_unorganized_interests/ch12_p_65.md#L55-L78` 明确提到抗议前非正式异议小组及抗议中成立的独立学生联盟，并以“无证据”限定起动与组织能力。

3. **Mertha 论断卡将解释变量写成政策结果的决定论**
   - **Exact Path**：`historiography/claims/CLM-mertha-2008-issue-framing-and-hydro-politics.md` `[T1]`（L27）
   - `Target -> Replacement`：`政策企业家能否凭非物质公共品议题压倒官方发展话语，决定政策成败` → `政策企业家及议题框架影响所研究水电案例的政策结果；作者认为前者似为政策改变的必要条件，而决定性胜利还需压倒官方框架并扩大参与`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch03_1_china_s_hydraulic_society.md#L256` 将政策改变、决定性胜利和改变能否持久区分。

4. **把乡镇财收挤压与改革效果表述为预算约束已彻底硬化**
   - **Exact Path 1**：`cards/concepts/CON-fiscal-taxation-system.md` §2.1（L26）
     - `Target -> Replacement`：`才彻底硬化预算约束并逼出` → `加大地方财政压力、削弱其继续支持部分亏损集体企业的能力，并推动`
   - **Exact Path 2**：`timeline/L2_chronicles/L2_organizational_sociology_and_governance_lineage.md` §3.1（L57）
     - `Target -> Replacement`：`地方预算才真正硬化` → `地方预算收入承压、支持边际企业的能力和意愿下降`
   - **Exact Path 3**：`timeline/L2_chronicles/L2_organizational_sociology_and_governance_lineage.md` 跨期矩阵（L74）
     - `Target -> Replacement`：`1996 预算外整顿硬化预算` → `1996 预算外整顿意图收紧资金使用，实施仍有障碍`
   - **Exact Path 4**：`glossary/CONCEPT_GENEALOGY_INDEX.md` §六第 4 行（L121）
     - `Target -> Replacement`：`真正硬化预算` → `加大地方财政压力并削弱部分支持机会`
   - **原文依据**：`sources/monographs/whiting_2006_power_and_wealth/ch12_pages_301-325.md#L1-L20, #L49-L59` 指出收入挤压，同时强调 1994、1996 改革面临重大执行障碍，并称预算外收入继续增长；不能据此断言彻底硬化。

5. **将个案比较误作政策变迁普遍定律**
   - **Exact Path**：`cards/events/EVT-2004-fa2-hydro-policy-entrepreneurship.md` §2.3（L41）
   - `Target -> Replacement`：`主张政策变迁不靠街头对抗而靠嵌入条块过程与文化民族主义/依法行政公共品框架` → `在所研究水电案例中，体制内政策企业家和议题框架为政策改变提供渠道；瀑布沟大规模抗争遭遇强制，不能据此概括所有政策变迁`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch08_6_a_kinder_gentler_fragmented_authoritar.md#L49-L52` 限于作者所研究案例；`ch03_1_china_s_hydraulic_society.md#L256` 亦限定企业家条件及胜利程度。

### [Phase 2 新增检出]
6. **梅安德学者卡仍将“政策改变”与“决定性胜利”条件混同**
   - **Exact Path**：`historiography/scholars/SCH-mertha-andrew.md` `[T2]`（L18）
   - `Target -> Replacement`：`政策改变必须仰赖体制内盟友与非物质公共品框架压倒发展话语` → `政策企业家在所研究案例中似乎是政策改变的必要条件，而要取得决定性胜利还需非物质公共品框架压倒官方发展话语并扩大参与`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch03_1_china_s_hydraulic_society.md#L256`（同 Phase 1 P1 #1/#3 漏检波及）。

7. **“彻底硬化 / 真正硬化”预算约束断言仍在政策卡、概念索引与精读札记遗留**
   - **Exact Path 1**：`cards/policies/POL-tax-sharing-reform-1994.md` §2.1（L25）
     - `Target -> Replacement`：`配合 1996 年整顿自筹资金与遏制乱收费考核彻底硬化了集体预算约束` → `配合 1996 年整顿自筹资金与遏制乱收费考核加大地方财政压力并削弱其继续支持边际集体企业的能力与意愿（1994、1996 改革执行仍有障碍且预算外资金一度续增`
   - **Exact Path 2**：`glossary/CONCEPT_GENEALOGY_INDEX.md` §六第 4 行（L121，Phase 1 漏网之另一表述）
     - `Target -> Replacement`：`直到 1994 分税制、1996 预算外整顿与银行商业化真正硬化预算` → `直到 1994 分税制、1996 预算外整顿与银行商业化加大地方财政压力、削弱庇护与软信贷支持机会`
   - **Exact Path 3**：`reading-notes/RN-whiting-2006-power-and-wealth.md` §7.2（L81）
     - `Target -> Replacement`：`正是 1994–1996 年宏观气候剧变（类比恐龙灭绝的小行星撞击）真正硬化了乡镇预算约束` → `正是 1994–1996 年宏观气候剧变（类比恐龙灭绝的小行星撞击）加大了地方财政压力并削弱其继续庇护亏损集体企业的能力与意愿`
   - **原文依据**：`sources/monographs/whiting_2006_power_and_wealth/ch12_pages_301-325.md#L1-L20, #L57-L60`。

8. **将松江个案“1994 年后首次把地方税种列入乡镇长考核”外推为全国普遍起点**
   - **Exact Path**：`cards/concepts/CON-grassroots-governance.md` §2.1（L24）
   - `Target -> Replacement`：`直至 1994 分税制后方把地方征税正式写入乡镇长考核` → `而在松江等集体主导县，1994 分税制后方首次把地方税种征收正式写入乡镇长考核细则`
   - **原文依据**：`sources/monographs/whiting_2006_power_and_wealth/ch05_pages_126-150.md#L342`（p. 112）明言 1994 年前已有部分县使用税收作为绩效指标；`ch11_pages_276-300.md#L1005-L1009`（p. 283 fn. 30）将该“首次单列”明确限定于松江（`in Songjiang`）。

9. **事件卡边表遗漏瀑布沟“十万人”上限断言及非原文“依法抗争”归类**
   - **Exact Path**：`cards/events/EVT-2004-fa2-hydro-policy-entrepreneurship.md` §2.2 边表第 4 行（L35）
   - `Target -> Replacement`：`都江堰/怒江嵌入式议题重构胜于瀑布沟十万人街头“依法抗争”，暴露维稳红线约束` → `都江堰/怒江嵌入式议题重构胜于瀑布沟约 5–10 万人街头抗议，暴露维稳红线约束`
   - **原文依据**：`sources/monographs/mertha_2008_chinas_water_warriors/ch05_3_from_policy_conflict_to_political_show.md#L216`。

10. **“彻底锁死城乡与跨厂流动”与同段临时工/返城知青定量证据自我矛盾**
    - **Exact Path**：`cards/concepts/CON-citizenship-hukou-and-demography.md` §2.1（L27）
    - `Target -> Replacement`：`彻底锁死城乡与跨厂流动` → `严格限制城乡迁徙与跨厂调动`
    - **原文依据**：`sources/monographs/walder_1988_communist_neo_traditionalism/ch07_2_the_factory_as_an_institution_life_cha.md#L592-L597, #L676-L702` 记录 1965 年后 1,600 万人下乡与 1,100 万人返城（净迁出 500 万），且 1981 年工业劳动力中仍存在 16% 城乡临时工（约 1,300 万人），故属“严格限制”而非“彻底锁死”。

---

## 三、P2 轻度与规范性缺陷

### [Phase 1 检出并完整保留]
1. **缺少版本日期**
   - **Exact Path**：`historiography/claims/CLM-zhou-2003-bounded-rationality-and-incomplete-contracts.md`、`historiography/claims/CLM-zhou-2003-institutional-isomorphism-and-legitimacy.md`（均位于 front matter 第 14 行后）。
   - `Target -> Replacement`：在 front matter 的 `qualifies: []` 后添加 `updated_at: "2026-12-12"`。

2. **跨页引文锚点缺前半句**
   - **Exact Path**：`historiography/claims/CLM-ying-xing-2001-problematicization-and-pacification.md` 原文直引首条（L47）。
   - `Target -> Replacement`：`#L131-L135, PDF p. 340 / book p. 318` → `#L109-L133, PDF pp. 339–340 / book pp. 317–318`
   - **原文依据**：`sources/monographs/ying_xing_2001_dahe_migrants/ch17_目录_part_14.md#L109` 为句首起行，在第 131 行之后跨页接续。

### [Phase 2 新增检出]
3. **周雪光 1993 论文“五四运动误植为 1911”校勘注漏标**
   - **Exact Path**：`historiography/claims/CLM-zhou-1993-collective-inaction-and-policy-cycles.md` §2.1 第 2 点（L32）
   - `Target -> Replacement`：`并动用国家自身长期维系的五四爱国象征与文革式大字报、跨城串联、单位横幅等抗争剧目` → `并动用国家自身长期维系的五四爱国象征（原文 p. 66, p. 69 误植年份为 1911）与文革式大字报、跨城串联、单位横幅等抗争剧目`
   - **原文依据**：`sources/articles/zhou_1993_unorganized_interests/ch13_p_66.md#L18-L19` 与 `ch16_p_69.md#L27-L28` 均误印为 `May Fourth movement of 1911`（`RN-zhou-1993` L68 已标，论断卡遗漏校勘注）。

4. **事件卡 `EVT-1989` 使用截断 `RN-*` 外键名**
   - **Exact Path**：`cards/events/EVT-1989-unorganized-interests-and-retrenchment.md` `[T3]`（L43）
   - `Target -> Replacement`：`` `RN-zhou-1993`, `RN-oi-1999`, `RN-whiting-2006`, `RN-lieberthal-lampton-1992` `` → `` `RN-zhou-1993-unorganized-interests`, `RN-oi-1999-rural-china-takes-off`, `RN-whiting-2006-power-and-wealth`, `RN-lieberthal-lampton-1992-fragmented-authoritarianism` ``

5. **学者姓名误译（Benjamin L. Liebman 误作“利普曼”）**
   - **Exact Path**：`cards/concepts/CON-constitutionalism-and-rule-of-law.md` §2.3（L42）
   - `Target -> Replacement`：`海尔曼—裴宜理—利普曼` → `海尔曼—裴宜理—利布曼`；且同句 `而利普曼（Ch. 6）` → `而利布曼（Liebman, Ch. 6）`
   - **原文依据**：`reading-notes/RN-heilmann-perry-2011-maos-invisible-hand.md#L17, #L48` 原书第 6 章作者为 `Benjamin L. Liebman`。

6. **三处次级行号锚点微偏 / 跨页起行截断**
   - **Exact Path 1**：`historiography/claims/CLM-oi-1999-local-state-corporatism.md` `[T3]`（L57）
     - `Target -> Replacement`：`ch04_chapter_4_local_state_corporatism_the_or.md#L91-L95` → `ch04_chapter_4_local_state_corporatism_the_or.md#L81-L95`（`Local officials acted as the` 始于 `L81` / p. 94，跨页脚注后接 `L92`）。
   - **Exact Path 2**：`historiography/claims/CLM-lieberthal-lampton-1992-bureaucratic-bargaining.md` `[T3]`（L70）
     - `Target -> Replacement`：`ch12_pages_301_325.md#L259` → `ch12_pages_301_325.md#L258`（`The bargaining that we see...` 位于 `L258`）。
   - **Exact Path 3**：`reading-notes/RN-ying-xing-2001-dahe-migrants.md` 四、核心直引库第 2 条（L149）
     - `Target -> Replacement`：`ch17#L132-L133` → `ch17#L109-L133`（同 Phase 1 P2 #2 跨页前半句始于 `L109`）。

---

## 四、已核查且确认为 `0 缺陷` 的维度

1. **其余新建 `CLM-*` 原文数值、机制与引文逐条核对：0 缺陷**
   - `Zhou 2022`×2（`550,000` 右派、25 次运动、4.3%/7.5%/13.0%、`quasi-exit`、韦伯“官僚君主制—党国支配”、`2010s`“大逆转”与三大极限）：0 缺陷（`CLM-zhou-2022-*` 原文锚点与数字全部吻合）。
   - `Zhou 2004`×2（`N=5,112` 主样本与 `p. 50` 误印 `5,512` 校勘注、1,700 万知青与 760 万返城待业、1994 劳保 25.5% / 住宅投资 25.2%、450% 超利润福利、`-1.450** / -1.458** / -0.795**`、1949–65/1966–79/1980–94 队列流动率）：0 缺陷。
   - `Zhou 2003`×2（有限理性/垃圾箱/平衡激励与煤矿瞒报/不完备契约/松散耦合/斯宾塞信号与符号资源集中度、京穗 600 余家企业合同调查及各直引行号）：0 缺陷（唯缺 `updated_at` 已列 P2 #1）。
   - `Zhou 1993`×2（1957 广东 13 起/万户退社/40 万右派、1988.1.4 全总 21 万工人仅 12%、1989 山西 15 万煤工日减产 40 万吨、200 人企业配额、波兰 1976 年 6 月逾百家工厂一日罢工）：实质数据 0 缺陷（仅补 `1911` 五四误植校勘注列 P2 #3）。
   - `Walder 1988`×2（42% / 18% / 16% / 24% 四级身份、1957–1977 国营工业实际工资 `-19.4%`、54% 城镇住房、105 工种 vs 2 万种、香港 80 人样本方法论边界）：0 缺陷。
   - `Lieberthal & Lampton 1992`×2（`ch00` 六大官僚群组、部长=省长平行秩等、Shirk 十二大 36.8%/十三大 39.4%、Walder 61 家市政访谈、Zweig 江苏 190 镇、武汉机械局 1,141 厂、1986 江苏 12% 减免税、丹江口 175–152–162 米与 35.6 万 vs 39 万移民）：实质数据 0 缺陷（仅 `#L259->#L258` 微偏列 P2 #6）。
   - `Shue 1988`×2（束鹿县自主资金 1.2%→>30% 及 `fn. 21–23` 溯源、省外进口 70%→省内 80%、5%–15% 瞒产、周雪光 1993/2017 与 O'Brien & Li 2006 修正）：0 缺陷。
   - `Oi 1999`×2（1987 预算外占预算内 89.66%、1995 年 8 万集体企亏损、1986–1996 年 333 次访谈含山东 198/天津 26、1986 底 91.4% 设财政所、1989 年 15.9% 增幅、1990–95 私企贷年增 40.78%）：实质数据 0 缺陷（仅 `#L91-L95->#L81-L95` 截断列 P2 #6）。
   - `Heilmann & Perry 2011`×2（俄语 *opytnyi punkt* 借词考据、陈云 1980 首创“摸着石子过河”、王绍光 Ch.4 2002.10 新农合决定 vs 2003 SARS 误归、Chung Ch.10 毛时代“假分权真顺从”产业同构 `-0.16→0.75` 及本省籍主官 `41%→18%` 与许成钢 RDA 争论）：0 缺陷。
   - `Whiting 2006` 产权税收卡（`CLM-whiting-2006-property-rights-and-tax-extraction`，`-0.062` vs `Table 5.3` 印刷误植 `-0.62a`、1990 年 2 月农业部《农民股份合作企业暂行规定》、乐清 46.1% / 民资合计 ~90%、4,370 家）：0 缺陷。
   - `Zhang Jing 2019`×2（1992 全国 274 村 80% 调地、干部户 47.4% vs 非干部户 31.2%、霍家店 37 次会、2003–05 迁西高峪村 3,300 亩/54 户 77 人外嫁女、西村 79%/51%/5%）：0 缺陷。
   - `Ying Xing 2001`×2（大河 1969–1999 编年、11 万/1200 米消能区/39 号文/1987.08 吃馒头/1990.04.21 切断直通车与谭时道 8 个月刑期、新德治/摆平边界及 1998 三峡雇黑社会砍伤案边界）：核心史实与边界 0 缺陷（引文起行锚点问题已列 Phase 1 P2 #2 与 Phase 2 P2 #6）。

2. **结构化元数据、`[T1]` 长度、`graph/edges.jsonl` 与全库外键：0 缺陷**
   - `SCH-*`（10 份）、`DEB-*`（8 篇）、26 张修改 `cards/`、3 张新增 `EVT-*` 与其余 24 张 `CLM-*` 均具备 `updated_at: "2026-12-12"`（除 Phase 1 P2 #1 所列 2 份 `CLM-zhou-2003-*` 补录项外）。
   - 全库 `cards/`、`SCH-*`、`DEB-*` 共计全部 `[T1]` 段落非空白字符均严格落于 `1–150` 区间（0 缺失、0 超长；`CLM-*` 依 `framework/docs/TEMPLATES.md` §五模板执行，部分沿用 `## 核心论断命题（Thesis）` 属模板兼容形态）。
   - `cards/` 全库 `### 2.2` 边表（437 条）与 `graph/edges.jsonl`（437 条）集合完全一致（差集为空）。
   - `RN-xu-2011-fundamental-institutions-china` 与 `CLM-xu-2011-*` 均真实存在；全库 `edges.jsonl` 与 `events_ledger.jsonl` 无任何悬空外键；`CLM-*` 通配符仅见于指南性说明正文（`L2`、`CONCEPT_GENEALOGY_INDEX` 等），未误作结构化外键；`jasic/` 跨库 ID 均在正文显式标明归属。

3. **未 OCR 扫描件隔离与反浪漫化/反时代错置检查：0 缺陷**
   - `rong_jingben_1998_pressurized_system`、`ouyang_jing_2011_strategism`、`di_jinhua_2015_trapped_governance` 三部文献在 `manifest.yaml` 与 `sources/LITERATURE_CATALOG.md` 均严格标为 `needs_ocr: true`；所有 `SCH-*`、`DEB-*`、`CONCEPT_GENEALOGY_INDEX.md` §六与更新卡片均显式标注“待 OCR / 尚未精读”，无任何越权生成 `RN-*` 或 `CLM-*` 之误标。
   - “游击式政策风格 / 可控运动 / 摆平理顺”论述均同步并置了无政治问责、“高空走钢丝不容失足”、1983 强制结扎、1990 案件制造术、2004 瀑布沟维稳清场、2008 瓮安骚乱、乡镇巨债及 2010s 后期“大逆转 / 紧耦合”收窄，无单边浪漫化偏斜，亦未将 1980s/1990s 地方主义机制错投至 2018–2026 集权期。

4. **全库自动化门禁与抽样包编译：0 缺陷**
   - `.venv/bin/python benchmarks/run_benchmarks.py check-health` 退出码 0（B1–B5 全部健康，断锚 = 0）。
   - 29 张新建与更新 `cards/` 主卡 `scripts/kb.py pack` 均以退出码 0 正常编译，无 traceback（Phase 1 已覆盖 29 卡，Phase 2 复验 3 张新增 `EVT-*` 卡亦正常编译）。
