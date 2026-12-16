---
id: CLM-bdm-2003-selectorate-winning-coalition-and-loyalty
type: claim
scholar: "SCH-bueno-de-mesquita-et-al"
scholar_id: "SCH-bueno-de-mesquita-et-al"
work_title: "The Logic of Political Survival"
publication_year: 2003
source_slug: "bdm_2003_logic_of_political_survival"
source_file: "The Logic of Political Survival (Mesquita, Bruce Bueno de).pdf"
epistemic_tier: A
source_tier: A
local_source_path: "sources/monographs/bdm_2003_logic_of_political_survival/ch08_chapter_3_-_a_model_of_the_selectorate_t.md#L271-L274"
page_anchor: "PDF pp. 53–94, 100–129, 156–249"
original_pages: "Ch. 2–5 (PDF pp. 52–249)"
targets_cards: ["CON-authoritarian-regimes", "CON-democratic-institutions", "CON-fiscal-taxation-system", "CON-corruption-rent-seeking-and-anticorruption", "THE-comparative-authoritarianism"]
supports_concepts: ["CON-authoritarian-regimes", "CON-democratic-institutions", "CON-fiscal-taxation-system", "CON-corruption-rent-seeking-and-anticorruption", "THE-comparative-authoritarianism"]
debate: "DEB-authoritarian-resilience-and-breakdown"
related_debates: ["DEB-authoritarian-resilience-and-breakdown", "DEB-fiscal-extraction-state-capacity", "DEB-corporatism-corruption-and-technocracy"]
supports: []
rebuts: []
qualifies: []
verbatim_quote: "Specifically, the larger the risk of future exclusion following a defection to the challenger (1 - W/S), the more loyal a member of the winning coalition is inclined to be. This is what we call the loyalty norm."
updated_at: "2026-12-15"
---

## [T1]
选择人集团理论以选拔制度参数W与S取代静态政体标签：当W/S越小时，背叛后遭未来联盟排斥风险(1-W/S)越高，忠诚规范越强，小W领主得以高税寻租并截留庞大窃盗盈余；反之大W推高私人物品边际成本，迫使统治者转向低税率与公共品增长均衡。

## [T2] 机制、理论语境与口径精析

### 1. 选拔制度参数、承诺难题与忠诚规范 ($W/S$)
- **统一政治激励预设（Ch. 1–2）**：拒斥以“公民美德”、文化或名义政体标签外生划分统治者偏好，假定所有政体领导人首要追求在位存续，其次最大化自由裁量盈余（`R - M_L`）。制度被压缩为嵌套人口中的两项连续参数：**选择人集团 $S$**（具选拔领导人及进入分肥池资格者）与**致胜联盟 $W$**（维持执政所必需的 $S$ 核心子集）（`ch07#L53-L63`, `[PDF p. 53]`）。
- **挑战者承诺难题与排斥风险 $(1 - W/S)$（Ch. 3）**：挑战者 $C$ 在过渡期虽可高价收买倒戈者，但掌权并揭示亲和度排序（$B_C$）后会重组联盟。现任成员跟随 $C$ 后仍留任长期联盟的概率仅为 $W/S$，丧失私人物品供应的风险为 $(1 - W/S)$；而效忠在位者 $L$ 可获确定性私利承诺（`ch08#L211-L274`, `[PDF pp. 101–103]`）。
- **双轨定价效应**：
  1. **$W$ 决定公私物品配置比**：私人物品总成本为 $|W_L|g_L$，即 **$W$ 充当私人物品的相对价格**。$W$ 扩大后私利被摊薄，在位者与挑战者均转以相对低廉的公共品（$x$）维系支持（`ch09#L567-L578`, `[PDF p. 113]`）。
  2. **$W/S$ 决定窃盗盈余与税率**：在“小 $W$ 配大 $S$”（伪选举一党独裁）下忠诚规范最强，在位者以极低花费即可匹配挑战者报价，并有动力将税率推向税收最大化极限（$r = 2 - \sqrt{2} \approx 0.5858$）以供私分与自肥（仅受居民退回闲暇或自然资源租金取代税基的约束）（`ch09#L680-L725`, `[PDF pp. 115–116]`；`ch10#L121-L124`, `[PDF p. 149]`）。
  3. **联盟福祉的对勾型（Swoosh）非单调曲线**：人均财政支出先随 $W$ 从极小值扩大而被稀释下降，跨越拐点（实证 $W=0.37$）后因忠诚规范削弱迫使政府大幅增支与转向公共品而单调回升（`ch12#L1464-L1489`, `[PDF pp. 198–199]`）。

### 2. 操作化口径与跨国定量检验（Ch. 4–5）
- **核心指标与去混淆构造**：以 POLITY IV `LEGSELEC / 2` 构造 $S \in [0, 1]$，以 `REGTYPE`（非军政）+ `XRCOMP >= 2` + `XROPEN > 2` + `PARCOMP == 5` 构成五档 $W \in \{0, 0.25, 0.50, 0.75, 1.00\}$；计算 `W/S` 时对分母作对数平滑变换（与原 $S$ 相关 `0.9989`，`ch29_notes.md#L287-L288`）。另以 $W, S$ 分别对 POLITY `Democracy` 及人均收入回归取残差 `WS:DemRes` 与 `WS:IncomeRes`，剥离非选拔制度性民主特征与纯财富效应（`ch12#L190-L364`, `[PDF pp. 162–166]`）。
- **经验结果（含区域×年份固定效应）**：
  - **增长与窃盗（Ch. 4）**：$W$ 从 0 增至 1 带来人均 GDP 逾 10 倍水平跃升与年均 `2.4%–2.9%` 增长优势、储蓄率 `+12.6%`、私人消费占比 `-23%`；且**滞后 4 年增长对未来 $W$ 扩张无显著影响（$p=0.479, N=4,597$）**。窃盗缺口 `|TaxGDP - Expenditure|` 随 $W$ 趋零，而外援与债务反而显著放大窃盗空间（Tables 4.1, 4.4–4.8）。
  - **公共品 vs 私人物品（Ch. 5）**：21 项公共品（公民自由、政治权利、税入/GDP 报告透明度、和平、4 项教育、11 项医疗社保、贸易开放度）在含 $W$ 的 63 项标准检验中 **98% 以上（62/63）** 显著符合预期，**$W/S$ 100% 显著**；而 `WS:DemRes` 在 19% 检验中不显著、24% 呈负向显著（`ch13#L943-L973`, `[PDF pp. 230–231]`）。私人物品指标（黑市汇率溢价、透明国际腐败排名、建筑业占比）均随 $W$ 增大显著下降（Table 5.8）。
  - **自然实验对照**：利奥波德二世同期统治受大 $W$ 约束的比利时（推进工权与减税）与私产小 $W$ 刚果自由邦（橡胶奴工致死高达千万人），以及伯罗奔尼撒战后斯巴达 *syssitia* 萎缩导致的私利化衰落（`ch13#L27-L223, L1317-L1504`, `[PDF pp. 202–206, 243–247]`）。

### 3. 引文出处精析与适用边界
`verbatim_quote` 出自第 3 章正文阐释忠诚规范的核心段落（`ch08#L271-L274`, `[PDF p. 103]`）。**适用边界与自陈局限**：（1）基本模型抽离了官僚执行代理成本、三权分立内耗与意识形态偏好差异（`ch07#L1440-L1493`）；（2）印度（庇护网）或美国选举人团等**群体整票（bloc voting）**会把名义大 $W$ 压缩为实质小联盟（`ch07#L1046-L1084`; `ch28#L328-L451`）；（3）Svolik (2012) 与 Geddes et al. (2018) 批评以执政后竞争制度编码 $W, S$ 存在内生性隐患。

## [T3] 精确直引与本地行号锚点

1. **忠诚规范的定义与排斥风险机制**（`ch08_chapter_3_-_a_model_of_the_selectorate_t.md#L271-L274`, `[PDF p. 103]`）：
> "Specifically, the larger the risk of future exclusion following a defection to the challenger (1 - W/S), the more loyal a member of the winning coalition is inclined to be. This is what we call the loyalty norm."

2. **联盟规模决定私人物品成本与公私物品替代**（`ch09_chapter_3_-_a_model_of_the_selectorate_t.md#L569-L578`, `[PDF p. 113]`）：
> "The size of the incumbent’s coalition (W) effectively determines the price the leader must pay for private goods. Hence, as coalition size increases, so does the effective cost of private goods. In response, leaders switch to more publicly oriented policies—that is, as the size of the winning coalition increases, leaders reduce their provision of private goods in favor of the now relatively cheaper public goods."

3. **小 $W$ 大 $S$ 构成窃盗政体制度基础**（`ch12_chapter_4_-_institutions_for_kleptocracy.md#L46-L53`, `[PDF p. 157]`）：
> "The smaller the ratio W/S, the greater the degree of loyalty to the incumbent that is induced and, consequently, the less the incumbent must spend to stay in power. Therefore, a small coalition combined with a large selectorate provides the foundation for kleptocracy. Conversely, a large ratio of W/S provides a weak basis for leaders to be corrupt, especially when W is large."

4. **公共品检验与增长反向因果的经验口径**（`ch12_chapter_4_-_institutions_for_kleptocracy.md#L1079-L1083`, `[PDF p. 186]`；`ch13_chapter_5_-_institutions_peace_and_prosp.md#L949-L955`, `[PDF p. 230]`）：
> "With or without additional control variables, lagged growth does not significantly influence subsequent changes in the size of the winning coalition. Growth apparently does not cause consistent institutional changes, at least with regard to the institutions on which we focus."
> "More than 98 percent of the associations between W and the twenty-one public-goods measures (that is, sixty-two out of sixty-three associations) are statistically significant and in the predicted direction, based on the three standard models that include W as an independent variable. One hundred percent of the associations between the public-goods indicators and W/S, our indicator of the strength of the loyalty norm, are significant and in the predicted direction."
