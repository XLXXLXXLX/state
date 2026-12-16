---
id: CLM-shue-wong-2007-fiscal-dependents-and-perverse-subsidies
type: claim
title: "县级补贴的“供养人员扩编勒索”与分税制逆向再分配因果检验"
scholar: "SCH-shue-vivienne"
scholar_id: "SCH-shue-vivienne"
chapter_authors: ["Victor Shih", "Zhang Qi"]
work_title: "Paying for Progress in China: Public Finance, Human Welfare and Changing Patterns of Inequality (Ch. 7: Who receives subsidies? A look at the county level in two time periods)"
publication_year: 2007
source_tier: A
epistemic_tier: A
source_slug: "shue_wong_2007_paying_for_progress"
source_file: "Paying for Progress in China Public Finance, Human Welfare and Changing Patterns of Inequality (Vivienne Shue, Christine Wong (Eds.)).pdf"
local_source_path: "sources/monographs/shue_wong_2007_paying_for_progress/ch14_7_who_receives_subsidies_a_look_at_the_c.md#L12-L967"
original_pages: "Routledge 2007, Ch. 7 pp. 145–165"
page_anchor: "book pp. 145–160 (PDF pp. 158–173)"
targets_cards:
  - "CON-fiscal-taxation-system"
  - "CON-central-local-relations"
  - "CON-grassroots-governance"
  - "POL-tax-sharing-reform-1994"
  - "THE-soft-budget-constraint-and-shortage"
supports_concepts:
  - "CON-fiscal-taxation-system"
  - "CON-central-local-relations"
  - "CON-grassroots-governance"
  - "POL-tax-sharing-reform-1994"
  - "THE-soft-budget-constraint-and-shortage"
debate: "DEB-fiscal-extraction-state-capacity"
related_debates:
  - "DEB-fiscal-extraction-state-capacity"
  - "DEB-central-local-governance-paradox"
supports: ["CLM-zhou-feizhou-2012-tax-sharing-and-suspension"]
rebuts: []
qualifies: []
verbatim_quote: "Because we use the 2SLS procedure, we can say more confidently that the relationship between fiscal dependents and subsidies is a causal one. In other words, rising numbers of fiscal dependents indeed drove the allocation of subsidies at the county level. Politically, this suggests a curious process of subsidies remittance. While higher-level governments were less willing or unwilling to allocate subsidies based on criteria of income and structural inequality, they were more than willing to remit subsidies to county governments to pay for rising wage bills."
updated_at: "2026-12-15"
---

## [T1]
史宗瀚与张奇（2007）基于1995与2000年全国逾两千县财政数据，以GLS与2SLS证伪分税制均等化宣称：产出越高县获补贴越多且省级偏向城市；财政供养人员规模（FISDEP）方为补贴最强因果推手，诱使县乡藉扩编倒逼上级拨款维稳。

## [T2] 机制与理论语境 + 引文出处精析
1. **分税后县级四类补贴结构与均等化失效（`ch14#L73-L285`, `[book pp. 146–150]`）**：
   - 1994 年分税制后，县级补贴由原来的定额补贴与专项补贴扩展为原体制补贴（含原定额补贴）、专项补贴、税收返还（VAT 与消费税增量 0.3 倍）、转移支付补贴（1995 年引入按“标准支出—标准收入”测算的均等化转移）以及增发国债与增发工资补助。
   - 财政部《全国地市县财政统计资料》全口径均值显示，**2000 年人均县级总补贴 40.14 元中，均等化“转移支付补贴”人均仅 3.67 元**（2001 年仅占中央全部转移支付 3.1%），而原体制补贴（14.08 元）、专项补贴（14.3 元）与税收返还（8.04 元）仍占绝对主干（Table 7.1）。且专项补贴几乎普遍要求县级**配套资金（*peitao zijin*）**并经省、部两级繁琐报批，使财力充裕和具“跑部”关系的工业县占据天然优势。
2. **两级政府再分配悖论：全国 GLS 与省级固定效应分岔（`ch14#L335-L708`, `[book pp. 151–156]`）**：
   - 针对全国逾 2,000 个县及县级市（1995 年 `N=2,104`、2000 年 `N=1,991`，剔除大城市城区但保留直辖市郊县）的标准化 GLS 回归（Table 7.2）显示：**人均产出（`OUTPUT`）**在 1995 年（`+0.211***`，含省固定效应 `+0.140***`）与 2000 年（`+0.138***` / `+0.090***`）均显著正向预测人均补贴——经济越富裕的县获得的补贴反而越多，分税制并未扭转累退分配格局。
   - **省级“城市偏向”截留**：农业产出占比（`ECONSTR`）在无省虚拟变量时显著为正（`+0.114***` / `+0.182***`），反映中央向农业大省拨款；但 1995 年加入省级固定效应后 `ECONSTR` 竟反转为**显著为负（`-0.051**`）**（2000 年为 `0.010` 不显著），证明**省级政府在省内二次分配时系统性歧视农业县**，亦印证两步制公式转移支付极易被省厅截留并凭汇总数据信息优势操控（`#L240-L254, #L640-L654, #L699-L702`）。至于转移前收支缺口（`FISSHORT` 为负向显著）反映的是约 99% 县均存在预算前赤字时上级为遵守法定平衡底线而被动“补窟窿”，非扶贫均等化。
3. **2SLS 因果确证：“供养人员扩编”的逆向软预算勒索机制（`ch14#L709-L967`, `[book pp. 157–161]`）**：
   - 为剔除“高补贴促使扩编” vs “扩编迫使发补贴”的内生性，作者合并 1995–2000 县级面板（因行政区划撤并删除约 5% 样本，`N=1,798`），以 1995 年 `FISSHORT95` 与 `FISDEP95` 作为 2000 年财政供养人员比 `FISDEP00` 的工具变量（Table 7.3）。
   - 结果显示预测供养人员比（`PFISDEP00`）仍具压倒性正向因果效应（无省固定效应 **`+0.456***`**、含省固定效应 **`+0.290***`**，意即供养人员比每增 1 个标准差，百万人县即增约 45 万元补贴）。作者揭示其政治经济逻辑：尽管中央在公式中引入“标准财政供养人数”试图封顶，但因极度畏惧基层欠薪引发社会动荡，且依赖县乡执行计生、普九等“脏活（dirty work）”与垂直条条部门（工商、税务、质监等）扩编指令，**中央与省级政府冻结工资补贴的承诺缺乏可信度**。县乡政府遂理性地**通过激进扩编（1994–1999 县级供养人员年均增 4.5%）和制造显性收支缺口“挟持/勒索（blackmail）”上级财政以套取更多补贴**，而 2002 年所得税央地六四分享与费改税进一步深化了地方对中央补贴的依赖并放大了扩编寻租冲动。
4. **引文出处精析**：目标引文出自第 7 章“Clarifying the causal role of fiscal dependents”一节（`ch14#L751-L757`, `[book p. 158 / PDF p. 171]`），紧承 Table 7.3 的 2SLS 第二阶段估计结果，精确标明了财政供养人员规模驱动转移支付而非扶贫公平的因果判定。

## [T3] 精确直引与行号锚点
> "Because we use the 2SLS procedure, we can say more confidently that the relationship between fiscal dependents and subsidies is a causal one. In other words, rising numbers of fiscal dependents indeed drove the allocation of subsidies at the county level. Politically, this suggests a curious process of subsidies remittance. While higher-level governments were less willing or unwilling to allocate subsidies based on criteria of income and structural inequality, they were more than willing to remit subsidies to county governments to pay for rising wage bills." `[sources/monographs/shue_wong_2007_paying_for_progress/ch14_7_who_receives_subsidies_a_look_at_the_c.md#L751-L757, book p. 158 / PDF p. 171]`

> "When we consider both local deficits and fiscal dependents, a coherent strategy of bargaining with, if not blackmailing, higher levels of government emerges. Although grassroots government officials are at the mercy of their superiors at the provincial and central level, they can threaten higher authorities with the prospects for social instability." `[sources/monographs/shue_wong_2007_paying_for_progress/ch14_7_who_receives_subsidies_a_look_at_the_c.md#L772-L776, book p. 158 / PDF p. 171]`

> "In other words, the expansion of local government only serves to increase the thirst and the capacities for rent-seeking at the grassroots level (Bernstein and Lu 2003; Yao and Yang 2003; Yu 2003a). While local officials everywhere are tempted to prey on the resources in their territories, Chinese officials are further free from bottom-up accountability mechanisms like elections." `[sources/monographs/shue_wong_2007_paying_for_progress/ch14_7_who_receives_subsidies_a_look_at_the_c.md#L963-L967, book p. 161 / PDF p. 174]`

### 语境与口径局限提示
1. 本章因变量人均补贴未单独计入“增发国债补助”与 1999 年刚起步的“增发工资补助”（Table 7.1 注：2000 年前仅少数县适用），且 `FISDEP` 仅统计编制委员会核准的正式财政供养人员（国家干部、教师、转业军人、离退休人员），**未包含庞大编外聘用人员、村组干部及预算外奖金津贴**（`ch14#L206-L207, #L224-L227, #L1002-L1005`）。
2. 作者自承 1995 年工具变量（`FISSHORT95`、`FISDEP95`）与 2000 年补贴仍存在微弱相关性，并非完美外生工具，但系现有全县级面板中最具外生性的统计策略（`ch14#L1006-L1008`, n. 10）。
