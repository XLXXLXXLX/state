# 精读札记：迈克尔·罗斯《石油诅咒：石油财富如何塑造国家发展》（Michael L. Ross, *The Oil Curse*, 2012）

- **书目信息**：Michael L. Ross, *The Oil Curse: How Petroleum Wealth Shapes the Development of Nations*, Princeton & Oxford: Princeton University Press, 2012（全书 7 章 + 4 个统计/方法附录）。
- **本土信源目录**：`sources/monographs/ross_2012_oil_curse/`（`epistemic_tier: A`；`needs_ocr: false`；`source_file: Ross_2012_The_Oil_Curse.epub`）。
- **全书核心定位**：作者在导论与序言中公开自我修正（*mea culpa*）其早期研究，重新构建 1960–2008 年（核心回归集中于 1960–2006/2004）覆盖全球 170 个主权国家（2000 年主权且人口 >20 万）的跨国面板，提出**“石油诅咒是 1970s 国有化与油价震荡后才显现的晚近历史现象”**；石油并非通过“毁坏国家官僚质量或拉低长期平均增速”发挥作用，而是通过石油岁入的**四大独特属性（规模大 Scale、非税源 Source、剧烈波动 Stability/Instability、隐蔽性 Secrecy）**重塑政治激励，在特定制度与收入边界内催生威权耐久、女性边缘化与陆上分离/掠夺性内战。

---

## 一、全书量化样本、核心指标与操作化口径总表

| 维度 | 核心变量与操作化定义 | 样本口径与时间窗口 | 数据来源与关键统计警示 |
| :--- | :--- | :--- | :--- |
| **自变量：人均石油收入** | `oil income per capita`（常年产油国/产油国二分门槛：`≥ 100` 美元/人，按 2000 年不变美元计；含石油与天然气总产值/年中人口）；回归中第 3、5 章取自然对数 `oil income (log)`，第 4 章取线性值（以千美元计） | 170 个 2000 年主权且人口 >20 万国家，1960（或独立首年）–2006/2008（排除南越、南也门、东德；德/越/也/俄分别承继西德/北越/北也门/苏联） | 克服旧指标“石油出口/GDP”的双重内生性偏误（贫困国自用少致分子大、GDP小致分母小）；外资勘探更偏好富强民主国，故该指标反偏保守（向零/反向偏误）`[ch09#L178-L242, #L481]` |
| **长期产油国界定** | `long-term petroleum producer`：1960–2006 年（或独立后）至少 2/3 年份达到 `≥ $100/人`（2000 不变美元），共 35 国（非欧美共 28 国） | 35 国横跨中东、拉美、撒哈拉以南非洲、前苏联与东南亚（`Table 1.1` 星标） | 第 6 章排除北美与欧洲后集中检验 28 国增长记录；1960–1980s 非欧美产油前 13 大国以均超 `$1,000/人` 另列 `Figure 6.1` `[ch09#L256-L380, ch11#L925, ch14#L146, #L436]` |
| **政体与转型** | 二分民主转型/失败（Cheibub, Gandhi, and Vreeland 2010 四条件）；连续民主度 `polity`（Polity IV `-10~10` 重标定为 `1~10`） | Logit 转型/失败：`1960–2006`（114 个初始威权国追踪民主化）；OLS `polity`：`1960–2004`（每 5 年间隔点 + AR1） | 1980 年前后存在显著结构断点；固定效应因 `polity` 滞缓而失效，Aslaksen 用 Blundell-Bond system GMM 证实长期负效应，反驳 Haber-Menaldo Arellano-Bond 弱工具结论 `[ch11#L476-L645]` |
| **透明度与媒体审查** | 预算透明度 `Open Budget Index`（0–100，85 国 91 项指标，回归反向编码）；新闻自由指数（Freedom House 1–100 反向编码）；政府消费支出/岁入比 | Open Budget Index 仅覆盖 83–85 国（2006/2008 横截面）；媒体自由覆盖 168 国 `1990–2004` 年度面板；WDI 支出/岁入仅 111 国（2000–04 均值） | 产油国报告支出的比例与非油国相近（90% vs 89%），但公开岁入的比例显著更低且样本非随机缺失 `[ch11#L260-L304, #L770-L862]` |
| **女性地位** | `female labor force participation`（正规劳动力女性占比，第 4 章附录 cross-section 扣除农业与外籍劳工）；`female seats`（下院女性席位占比） | 一阶差分固定效应面板 `1960–2002`；跨国均值 `between` 检验 `1993–2002`；女性席位 `2002` 横截面（1995 前缺失） | 对数油收入与女性席位不显著，线性油收入在 MENA 极强显著；剔除 MENA 全样本后显著性消失，验证条件边界 `[ch12#L316-L686]` |
| **国内武装冲突** | UCDP/PRIO Armed Conflict Dataset v4（2007）：Type 3/4 国内冲突，单日历年战斗死亡 `≥ 25` 人（大型内战 `≥ 1,000` 人），且须间隔 `≥ 2` 年和平方计新爆发 `civil war onset` | 1960–2006 年约 6,200 国年、193 次新内战爆发；区分政府争夺型（70%）与分离主义型（30%）；另配 Lujala 等陆上/海上油田二分编码 | 1992–2006 大型内战由 17 降至 5，减量全部发生在非油国（14→2），产油国稳定约 3 起/年；仅海上油田冲突率略低于无油国 `[ch13#L34-L524]` |

---

## 二、逐章精读四维提炼

### Chapter 1（`ch09`）：The Paradoxical Wealth of Nations 与 Appendix 1.1
1. **论证结构图**：
   - **问题提出**：1980 年以来发展中国家总体更富裕、更民主、更和平，唯独产油国停滞或倒退（1980–2006 年人均收入在委内瑞拉降 6%、加蓬降 45%、伊拉克降 85%）。资源诅咒本质上是矿物诅咒，其中石油占世界矿物贸易逾 90%（2009 年油气产值 2.3 万亿美元，占商品贸易 14.2%）。
   - **破除旧说**：既非西方军事干预（英美法对非油国干预频率同等，且伊朗、委内瑞拉、俄国、苏丹、缅甸等反美产油国同样受困），亦非单纯跨国石油公司掠夺（1970s 国有化后诅咒反而恶化）；同时也反驳早期“石油必然导致低增长和弱制度”的流行论断。
   - **核心机制预览**：归因于石油岁入的四大特质（规模、来源、波动、隐蔽性）以及 1960s–1970s 国有化、OPEC 崛起、布雷顿森林崩溃与油价暴涨的历史合流；且石油前沿正由富国转向穷国（1998–2006 产油国从 38 增至 57，中位人均收入由 5,200 美元跌至 3,000 美元），引发“石油财富的悖论（irony of oil wealth）”——越贫困、制度越脆弱的新兴产油国越易受诅咒。
2. **一字不差直引**：
   - > "Before 1980 there was little evidence of a resource curse. In the developing world, the oil states were just as likely as the non-oil states to have authoritarian governments and suffer from civil wars. Today, the oil states are 50 percent more likely to be ruled by autocrats and more than twice as likely to have civil wars as the non-oil states." (`ch09#L17`)
   - > "Petroleum revenues have four distinctive qualities: their scale, source, stability, and secrecy." (`ch09#L64`)
   - > "Not all states with oil are susceptible to the curse. Countries like Norway, Canada, and Great Britain, which have high incomes, diversified economies, and strong democratic institutions, have extracted lots of oil and had few ill effects." (`ch09#L19`)
3. **经验与时间锚点**：1857–2009 年共 103 国开始产油，其中 58 国高于当年世界收入中位数、41 国低于中位数（2000 年后穷国占比陡增）。

---

### Chapter 2（`ch10`）：The Trouble with Oil Revenues（石油岁入的四大特质）
1. **论证结构图**：
   - **规模（Scale）**：134 国 IMF 第四条磋商数据显示，产油国政府规模占 GDP 均值高出非油国约 45%（阿塞拜疆 2001–09 实际财政支出增 600%，赤道几内亚增 800%，尼日利亚 1969–77 财政占 GDP 由 10% 升至逾 25%）。三大结构原因造成“政府膨胀而私营萎缩”：① 地下矿产国家主权所有制（源自罗马法与欧洲王室特权，美国 1849 淘金热自下而上私有产权属全球唯一例外）；② 极度资本密集的“飞地效应（enclave effect）”（美国海外油企人均资本达 320 万美元 vs 纺织业 1.3 万美元；沙特油气占 GDP 90% 却仅吸纳 1.6% 劳动力）；③ “荷兰病（Dutch Disease）”资源转移与支出效应抬高实际汇率，挤压私营制造/农业并壮大依附政府合同的服务业（OPEC 劳动力 56% 在服务业 vs 非 OPEC 40%）。
   - **来源（Source）与租税脱钩**：31 个主要产油国中油气平均只占经济 19%，却贡献国家预算的 54%（`Figure 2.4`）；产油国对商品与服务税的依赖度比非油国低约 30%（`Table 2.2`）。**关键历史转折**：1950 年“七姊妹”控制美苏阵营外全球贸易油 98%，借纵向一体化转移定价攫取中东投资 60%–90% 净利；1960 年 OPEC 成立、独立油企与油服崛起、西方军事干预意愿下降及沉没成本“过时议价（obsolescing bargain）”促使 1971–1976 年国有化浪潮爆发，政府占石油利润份额由 1960s 初的 50% 飙升至 1974 年的 98%。至 2003 年国家石油公司（NOCs）控制全球约 80% 储量与 75% 产量（按探明储量计前十大油企占 9 席）。
   - **不稳定性（Instability）**：三大来源——① 价格短期供需极度缺乏弹性（1935–69 真实油价年均波动仅 5.9%，1970 年后骤升至 26.5%，归因于国有化打破七姊妹稳价垄断与现货市场兴起、1971 布雷顿森林固定汇率解体、1970 年 10 月美国本土产量见顶）；② 不可再生“自然资本”耗竭压力；③ 1970s 国有化将价格风险合约反转（1948 盖蒂石油给沙特固定每桶 55 美分特许权费，今则油企拿固定份额、政府承受剧烈变动残差，如安哥拉合约显示油价涨 50% 则政府岁入涨 82%）。
   - **隐蔽性（Secrecy）**：依托保密契约与 NOC 账外账户（off-budget accounts）：喀麦隆 1977–2006 仅 46% 石油收入进入预算，54% 去向不明；萨达姆时期伊拉克逾半数预算经由保密的伊拉克国家石油公司流转；苏哈托时期印尼 Pertamina 控制约 1/3 预算；安哥拉 Sonangol 约占 40% 支出；阿塞拜疆 SOCAR 约占一半；墨西哥 PRI 通过 PEMEX 工会向 2000 年大选秘密输血逾 1 亿美元；伊朗通过半公营基金会 *bonyads*、委内瑞拉查韦斯接管 PDVSA（2004 年 2/3 预算转投政治化社会项目后披露骤降），乃至民主法国 Elf Aquitaine 4 亿欧元黑金丑闻。
2. **一字不差直引**：
   - > "As a result, the governments of oil-producing countries are not merely dependent on petroleum revenues; they are disproportionately dependent on them, and disproportionately liberated from taxes." (`ch10#L80`)
   - > "According to one study, expropriations raised the government’s share of oil profits from 50 percent in the early 1960s to 98 percent by 1974." (`ch10#L156`)
   - > "The exceptional secrecy of the oil states can be traced in part to their use of unreported off-budget accounts. Oil-funded governments often use these accounts to keep a large fraction of their spending off the books, sometimes hidden in the crevices of national oil companies, whose finances are withheld from public scrutiny." (`ch10#L401`)

---

### Chapter 3（`ch11`）：More Petroleum, Less Democracy（财政社会契约、隐蔽性与威权固着）与 Appendix 3.1
1. **论证结构图**：
   - **理论模型（非正式财政博弈模型）**：修正传统“高税催生代表权”命题（Ross 2004a 已证单纯高税率不触发民主化，真正触发抗争的是**低“政府支出/感知岁入比（spending-to-perceived-revenue ratio）”**）。市民痛恨高税低福利、支持高福利低税。在无油国，政府受预算平衡约束，支出/税收呈 1:1，经济下行时被迫加税或削减福利从而诱发罢工/民主改革；在产油国，非税油租令统治者可长期维持“高支出+低税”，甚至借补贴（尤以汽油补贴为最——威权国比民主国补贴更狠，因取消油补如 2007 缅甸、2008 喀麦隆、2010 吉尔吉斯斯坦最易引爆推翻政权的街头抗议）与豢养军队买断忠诚。
   - **隐蔽性的关键中介**：产油国公民亦认为石油归国民所有，故真正敏感的是“支出/总岁入比”；但由于税收可见而油入不可见，威权统治者通过预算黑箱与新闻审查压低民众对真实石油岁入的估算，从而人为抬高“感知支出/岁入比”。
   - **经验结果与时间断点**：1960–2006 年无油威权国年均民主转型率 2.2% vs 产油威权国 1.2%。拆分为 1960–79 与 1980–2006 后，1980 年前两组无显著差异；1980 年后无油国转型率几乎翻三倍，产油国纹丝不动，导致全球威权国中产油国占比由 1980 年逾 25%（27/103）升至 2008 年逾 40%（30/74）。
   - **两类异质性边界**：① **拉美例外（Dunning 2008 效应 + 前期民主经验）**：拉美产油国转型民主概率反比无油国高两倍以上（1958 委内瑞拉、1982 玻利维亚、1983 阿根廷、2000 墨西哥、2002 厄瓜多尔）。引入 `prior democracy`（1946 后曾有民主经历）控制后，`oil income * Latin America` 系数下降逾半并失去显著性——证实**前期民主与自由媒体记忆削弱了统治者隐藏石油收入的能力**。② **对既有民主的侵蚀**：1980 年后且人均收入低于 5,000 美元的弱制衡民主国，石油显著提高民主崩溃（reversion to authoritarianism）风险（俄国普京 2000–06 油气收入暴增 7 倍后借收回尤科斯并国有化重建一党主导、2010 年冻结两石油基金披露；阿塞拜疆阿利耶夫、委内瑞拉查韦斯修宪取消任期限制；美国路易斯安那州 Huey Long 州级石油民粹独裁）；但富裕强制度民主国因国会与司法制衡强大而不致崩溃。
   - **苏联石油国家（Petrostate）个案**：1960s 西伯利亚油田使 1973–85 年石油贡献苏联 80% 硬通货，支撑阿富汗战争、军备与勃列日涅夫时代补贴香肠社会契约；1980–86 油价暴跌逾 70%、1986–91 产量再降 25%（人均油入由 1980 年 3,100 美元跌至 1991 年 1,050 美元），硬通货枯竭直接导致 1991 年 12 月解体，并在 1998 年油入跌至 475 美元/人时引发俄罗斯国债违约。
2. **一字不差直引**：
   - > "By hiding some of their oil revenues, rich autocrats can increase their government’s perceived spending-to-revenue ratio." (`ch11#L135-L137`, 注 `#L136` 为 `perceived`)
   - > "Before 1980, the oil states and the non-oil states were equally likely—or rather, equally unlikely—to become democracies; the difference between these two groups is not statistically significant. Since 1980, the democratization rate among non-oil producers has almost tripled; the democratization rate among oil producers has remained the same. The non-oil states are now almost three times more likely to become democracies." (`ch11#L196`)
   - > "In wealthy oil-producing democracies, checks and balances that keep incumbents from accruing too much power should counterbalance the economic power that oil brings to the incumbent. But in poor and middle-income democracies, oil wealth may help incumbents accumulate enough political influence to dismantle the checks and balances that would otherwise keep their government democratic." (`ch11#L375`)
   - > "This again implies that oil income is only linked to less democracy when it is paired with exceptional government secrecy." (`ch11#L858-L860`, `#L859` 为 `oil income`)

---

### Chapter 4（`ch12`）：Petroleum Perpetuates Patriarchy（石油强化父权制）与 Appendix 4.1
1. **论证结构图**：
   - **核心理论机制**：女性赋权的关键梯级是进入非农正规部门（尤其是低薪、出口导向型血汗/纺织成衣工厂：无需高体力、可中断、外企歧视少且国际价格竞争逼迫雇佣廉价女性，如 1960–80 韩国女性占劳动力升 50%、1975 年女性主导产业占韩出口 70%，进而催生 1987 年平权立法与 30% 政党女性配额）。石油在两个维度反向掐断该通道（`Figure 4.1`）：
     1. **供给侧（家庭转移支付效应）**：巨额石油财政通过公职、福利与免税补贴流向家庭（主要由男性户主获取），降低家庭对“第二份工资”的迫切性，抑制女性求职供给。
     2. **需求侧（荷兰病挤出效应）**：汇率升值与工资成本抬高摧毁低薪出口制造业（非油低收入国人均纺织服装出口约为产油国 3 倍，`Table 4.2`），而石油繁荣扩张的是建筑业、零售业与政府服务业。
   - **条件性边界**：若女性可自由进入服务业与公共部门（如挪威、澳洲、新西兰等西方国家，或叙利亚、墨西哥等世俗左翼/美墨边境加工区与前苏联中亚五国），石油不伤及女性平权；反之，**在法律或文化限制女性从事公共接触性服务业的地区（集中于中东和北非 MENA 17 国：14 国设职业/工时法律限制，6 国限制无男性监护人陪同出行）**，石油将彻底将女性锁死在家庭内，进而压低议会女性代表率。
   - **批驳“伊斯兰文化决定论” + 马格里布三邻国对照**：1993–2002 年 MENA 内部差异剧烈（产油国比非油国女性就业低约 23%、非油国女议员多逾 3 倍）。**阿尔及利亚 vs 摩洛哥、突尼斯**三法属穆斯林邻国自然实验：摩洛哥（宗教更保守）与突尼斯自 1970 年左右依托低工资发展对欧出口纺织业（1980 摩洛哥纺织业 75% 为女性，1990s 贡献女性就业增量 3/4），催生百万签名请愿与 2002 年突尼斯 22.8%/2003 摩洛哥 10.8% 女议员；阿尔及利亚（约 50% GDP 来自石油，荷兰病使其纺织工人工资为突尼斯 2–3 倍）无法出口，女性就业与议会席位全面落后。此外，埃及、约旦、也门（接收海湾侨汇占 GDP 高达 22%–69%）因“侨汇荷兰病”呈现类似偏低特征。
2. **一字不差直引**：
   - > "The size of oil revenues, in short, will boost government budgets and hence household transfers, which will discourage women from seeking work, and oil will lead to the loss of a key part of the private sector—low-wage, export-oriented manufacturing—that would otherwise draw women into the workforce. More oil leads to fewer paychecks for women. And because entering the workforce is a critical route to political power, oil wealth can also diminish female influence in government." (`ch12#L113`)
   - > "The correlation loses statistical significance only when all countries in the Middle East and North Africa are dropped from the sample. This could indicate that the conditions under which oil income affects female labor force participation—in societies where women face strong discrimination in the nontraded sector—are mostly found in the Middle East and North Africa." (`ch12#L644-L648`, `#L645/#L647` 为变量名斜体换行)

---

### Chapter 5（`ch13`）：Oil-Based Violence（石油内战与陆上/海上检验）与 Appendix 5.1
1. **论证结构图**：
   - **总体经验事实**：1960–2006 年全球产油国年均新爆发内战概率 3.9% vs 非油国 2.8%（高约 40%）；低中收入国家（人均 `<$5,000`）中产油国冲突率高出近 80%（冷战后 1990s 以来更翻倍以上）。1960–2006 年全球正在进行的内战中产油国占比从不足 10% 飙升至近 40%（因产油国数目增至 57 且向穷国扩散、非油国冷战后冲突骤减）。
   - **理论机制（公民/反叛者成本-收益模型）**：石油作用于潜在反叛者而非“国家能力本身”。两条主导路径：
     1. **目标导向型分离主义（Goal-oriented Separatism）**：集中分布于产油边疆且叠加既有族群/宗教裂痕的穷国（1960–2010 年 16 起产油区分离冲突全部爆发于人均收入 `<$2,100` 国家，其中 11 起 `<$1,000`，且 15/16 位于少数族裔区；拉美因百年无分离主义传统而例外）。含两条子路径：**地方起义型**（印尼**亚齐 GAM**，1976 年天然气投产前夕成立，“爪哇殖民掠夺”动员，直至 2004 海啸与气田近枯竭后 2005 年协议分得 70% 收益）与**中央先发镇压型**（**南苏丹** 1983 年 Numeiry 划转油田管辖与炼厂北移引爆内战，1999–2000 瑞典 Lundin 油田未投产即先清场屠村）。财政黑箱使中央无法作出可信的“收益分享承诺”（改进 Fearon 2004 波动论，Ross 强调**隐蔽性**才是承诺不可信之根源）。
     2. **贪婪型掠夺与敲诈（Greed-based Looting & Extortion）**：油企因地理锁定、高沉没成本不愿撤离及丰厚租金可支付赎金/保安费，成为“极易被敲诈”靶标——① **盗油（bunkering）**（尼日利亚三角洲 1967–70 比夫拉、1990–95 莫索普/萨罗-维瓦、1997 后 MEND 日盗 4 万–30 万桶，年值约 8.76 亿美元，且与政府检查站共谋）；② **管道爆破与绑架勒索**（哥伦比亚 ELN 1983 年 Arauca 发现油田后敲诈德企 Mannesmann，1986–2001 炸管 911 次、战线由 3 扩至 11、兵力由 40 暴增至 3,000）；③ **战利品期货（Booty Futures）**（1997 刚果布萨苏向法国 Elf Aquitaine 预售未来开采权换取 1.5 亿美元/军火推翻利苏巴；2004 赤道几内亚英国雇佣兵 Simon Mann 与撒切尔之子筹资 300–1,400 万美元预售油田特许权未遂政变）。
   - **关键证伪检定（陆上 vs 海上石油）**：批驳“蜜罐效应（honeypot）”、“弱国家行政能力（Fearon 2005）”与“外国干涉论”，因为三者皆无法解释位置差异。利用 Lujala 等陆上/海上油田数据回归（`Table 5.4 Col.7` & `Figure 5.6`）：**唯陆上油田显著推高内战概率（系数逾海上十倍且统计显著）；纯海上产油国冲突率甚至略低于无油国。**同时存在倒 U 型收入门槛：极富产油国（如沙特）通过高国民收入大幅抬高反叛机会成本，反而抑制内战。
2. **一字不差直引**：
   - > "By contrast, if oil is harmful because it encourages secession or finances rebels, then it should only lead to conflict when it is found onshore. If it is offshore, it can be neither claimed by local separatists nor attacked by cash-hungry rebels." (`ch13#L243`)
   - > "Countries with only onshore oil, or both onshore and offshore oil, had similarly high conflict rates. But countries with only offshore oil had relatively few conflicts—in fact, slightly fewer than countries with no oil at all." (`ch13#L255`)
   - > "All sixteen conflicts broke out in countries with incomes below twenty-one hundred dollars per capita, while eleven occurred in countries with less than a thousand dollars per capita." (`ch13#L274`)

---

### Chapter 6（`ch14`）：Oil, Economic Growth, and Political Institutions
1. **论证结构图**：
   - **翻案经典增长诅咒论**：Sachs & Warner (1995) 等仅截取 1971–1989 衰退窗口。全期 `1960–2006` 产油国与非油国人均 GDP 增速几乎相等（发展中国家均略超 1.5%/年）：1960–73 产油国显著更快，1974–89 剧跌（13 大产油国人均降 47%），1990–2006 又快于非油国 40%（发展中国家快 55%）。儿童死亡率（1970–2003）改善总体亦快于非油国（由中东驱动；非洲深陷内战者最差）。唯一突出的宏观特征是**高波动性**（增长标准差高 40%–60%）与**“平庸增长之谜”**（本该靠巨额资本更快却只持平）。
   - **批驳两大方法论谬误**：基于 World Bank（Kaufman & Kraay 2008）1996–2006 政府效能与腐败控制数据，产油国与非油国无显著差异。所谓“石油摧毁官僚制度（Karl、Chaudhry、Besley & Persson）”源于：
     1. **《比佛利山庄》谬误（Beverly Hillbillies fallacy）**：即处理后控制偏差（post-treatment bias）——石油迅速抬升国家人均收入，把原先穷国拉入中等/高收入参照组，控制收入后看似“官僚质量异常低”，实则是石油抬高了收入而未同步拉高官僚质量（Alexeev & Conrad 2009 同理）。
     2. **未观测负担谬误（fallacy of unobserved burdens）**：将产油国未能稳健执行逆周期政策归咎于“制度异常脆弱”，实则犹如忽略助教背包里的投影仪与教科书——石油财政极度庞大与剧烈波动使逆周期调控任务本身异常艰巨（产油国拥有正常制度，但需要**异常强大的制度**才能应付）。
   - **真正拖累人均增长的双因**：① 排斥女性就业推高生育率并引致外劳涌入，致使**总 GDP 增速显著高于非油国（`Table 6.3`）但被人口暴增摊薄**（如科威特 1950–2006 总 GDP 增 760%、人口却增 1,660%，人均反降逾半）；② **跨期政策失败四重政治激励**（统治者任期不确定性如汉密尔顿《联邦党人文集》第 72 篇所述、逆向选拔如 1920s 美国茶壶顶丑闻 Teapot Dome、分裂选民与腐败预期触发即期分肥、银行晴天送伞雨天收伞的顺周期信贷在 1980s 引爆 8 大产油国求援 IMF；且稳定基金普遍遭政客规避破坏）。此外阿曼、马来西亚 1980s 逆势成功系因非 OPEC 成员趁油价跌时增产逾 110%–130% 对冲，印尼则因人均产油量远低于他国（峰值仅 333 美元/人）。
2. **一字不差直引**：
   - > "Most oil states seem to have relatively normal institutions. The problem is that the oil states need exceptionally strong ones to cope with the volume and volatility of their revenues." (`ch14#L430`)
   - > "Just because oil quickly lifts a country’s income without producing an equally fast increase in the effectiveness of its government does not mean that oil has harmed the government—only that it has not helped it in the way scholars had naively assumed." (`ch14#L346-L348`, `#L347` 为 `harmed`)

---

### Chapter 7（`ch15`）：Good News and Bad News about Oil（全书综合结论、边界与改革菜单）
1. **论证结构图**：
   - **区分“石油收入”与“非油收入”的理论红利**：Przeworski 等（2000）称收入提升不促进威权向民主转型，实因混同了石油与非油收入；一旦控制反民主的石油收入，非油收入对民主转型、女性就业与内战减少均呈现更强的正向效应。反之，经济学家认为良性的“荷兰病”在政治上却是真病害，因其用政治外部性恶劣的油租替代了外部性良性的制造业与农业。
   - **条件性边界与中东再解释**：反驳简单化“伊斯兰决定论”——2008 年穆斯林多数国占世界国家 23%，却占世界石油出口 51% 与储量 62%；在 17 个 MENA 国家内部，石油丰度与 Polity 民主分及 Nazir-Tomppert 性别权利指数呈高度负相关，6 个穆斯林民主国（土耳其、马里、塞内加尔、孟加拉、科摩罗、1998 转型时人均仅 69 美元油入的印尼）均属贫油国。
   - **改革菜单（产油国与消费国双端介入）**：
     - **缩减规模**：穷国暂缓开采/放慢节奏；资源换基建易货（barter contracts，评析中国等亚洲 NOCs 在安哥拉、尼日利亚合同，指出捆绑与不透明风险）；直接向公民分红（阿拉斯加永久基金 1977 年起）；财政分权（警惕把威权或低效复制到地方如路易斯安那、阿/巴/俄教训）。
     - **改变来源**：质疑全盘私有化（仅英 1985、罗 1992、波 1999、阿 1999 实行过且阿部分回转；IOCs 同样难以监管如 2010 深水地平线事故），更推崇**部分私有化公开上市**借资本市场审计强制披露（巴西、哥伦比亚、马、挪）。
     - **平稳波动**：稳定基金因政治自杀激励易败，提出**石油计价逆周期贷款（oil-denominated stabilization loans）**——仅在低油价时由世行/外资授信，按月固定桶数石油收益还贷（安哥拉已实践）。
     - **破除隐蔽性（核心低成本良药）**：推动 EITI（2010 年 30 国中仅阿、东帝汶、利比里亚完全合规）、Natural Resource Charter、支出侧透明与民间审计；消费国端推进美国 2010《多德-弗兰克法案》强制披露向东道国付款、禁止购买叛军“战利品期货”及盗油、修订 IASB 会计准则。
2. **一字不差直引**：
   - > "My claim is more limited: there is a sharp cleavage between the income that flows from a state-owned petroleum sector, which places a large, opaque, and volatile flow of revenues in the hands of the state, and the income generated by most other sources, which is widely diffused through the private sector." (`ch15#L43`)
   - > "Since the oil nationalizations of the 1970s, oil-producing countries have had less democracy, fewer opportunities for women, more frequent civil wars, and more volatile economic growth than the rest of the world, especially in the developing world. But geology is not destiny." (`ch15#L392`)
