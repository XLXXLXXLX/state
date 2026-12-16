# 精读札记：Wynne Godley & Marc Lavoie (2007) *Monetary Economics: An Integrated Approach to Credit, Money, Income, Production and Wealth*

- **文献来源**：`sources/monographs/godley_lavoie_2007_monetary_economics/`（信源分级：`A级` Palgrave Macmillan 学术专著，经 `manifest.yaml` 与 `toc.md` 核验 `needs_ocr: false`，`empty_page_ratio: 0.0`）
- **实读覆盖章节**：
  - `ch05_preface.md`（Preface，`[p. xxxiv–xliii]` / `[PDF p. 35–45]`）
  - `ch06_1_introduction.md`（Ch. 1 Introduction，`[p. 1–22]` / `[PDF p. 46–67]`）
  - `ch07_2_balance_sheets_transaction_matrices_an.md`（Ch. 2 Balance Sheets, Transaction Matrices and the Monetary Circuit，`[p. 23–56]` / `[PDF p. 68–101]`）
  - `ch08_3_the_simplest_model_with_government_mon.md`（Ch. 3 The Simplest Model with Government Money，`[p. 57–98]` / `[PDF p. 102–143]`）
  - `ch09_4_government_money_with_portfolio_choice.md`（Ch. 4 Government Money with Portfolio Choice，`[p. 99–130]` / `[PDF p. 144–175]`）
  - `ch10_5_long-term_bonds_capital_gains_and_liqu.md`（Ch. 5 Long-term Bonds, Capital Gains and Liquidity Preference，`[p. 131–169]` / `[PDF p. 176–214]`）
  - `ch11_6_introducing_the_open_economy.md`（Ch. 6 Introducing the Open Economy，`[p. 170–216]` / `[PDF p. 215–261]`）
  - `ch12_7_a_simple_model_with_private_bank_money.md`（Ch. 7 A Simple Model with Private Bank Money，`[p. 217–249]` / `[PDF p. 262–294]`）
  - `ch15_10_a_model_with_both_inside_and_outside.md`、`ch16_10_a_model_with_both_inside_and_outside.md`、`ch17_10_a_model_with_both_inside_and_outside.md`（Ch. 10 A Model with both Inside and Outside Money，`[p. 314–377]` / `[PDF p. 359–422]`）
  - `ch22_13_general_conclusion.md`（Ch. 13 General Conclusion，`[p. 493–500]` / `[PDF p. 538–545]`）
- **核心问题意识**：针对新古典范式混淆存量与流量、将银行与企业简化为“面纱”、将货币设为与实体账户脱节的外生“直升机撒钱”，以及传统后凯恩斯主义各分支（货币回路学派、卡莱茨基/剑桥增长模型、明斯基金融脆弱性）缺乏全系统会计闭合的碎片化困境，全书以**存量—流量一致（Stock-Flow Consistent, SFC）**动态模型群，逐步把国家货币（Chartalism）、财政—央行协调、多资产组合选择、商业银行内生信贷创造、生产时间与存货融资、通胀会计及开放经济国际清算整合为无“黑洞”的完整宏观体系。

---

## 一、论证结构图（全书模型演进与制度机制）

### 1.1 理论范式对垒与新剑桥—新纽黑文合流（Preface, Ch. 1, Ch. 13）
1. **批判两大对立靶子**：
   - **新古典综合与代表性主体范式**：依赖微观效用最大化与新古典生产函数（Appendix 1.1 引述 Shaikh 1974, 2005 与 Felipe & McCombie 2006 证明去通胀货币值回归仅重现国民账户分配恒等式而非技术弹性），生产瞬时完成、市场价格出清、无银行与债务存在之必要，货币往往缺乏对应负债方（`ch06#L17-L48, L1030-L1070`，`[p. 1–2, 20–21]`）。
   - **IS/LM 与早期新古典凯恩斯模型（及部分 Tobin 理论模型）**：Hicks (1937) 的 IS/LM 仅切取单一时间切片（one slice of time），忽视流量储蓄对期末财富/债务存量的反馈；Tobin 理论模型把企业与银行当作居民偏好的“面纱”、令消费成为资产配置后的剩余且假定固定比例 $\gamma_H$ 货币化政府赤字（实为变相外生货币，Appendix 4.4 亦批评 Backus et al. 1980, Ott & Ott 1965, Dalziel 2001 与 Moudud 1999）（`ch06#L617-L806`，`ch09#L1607-L1628`，`ch22#L27-L308`，`[p. 12–16, 130, 493–499]`）。
2. **SFC 方法论五大支柱**：
   - 继承 Copeland (1949) 资金流量表（Z.1 账户）、Denizet (1969) 与 Tobin/Backus et al. (1980) “陷阱法”的会计闭合，但以**后凯恩斯主义闭合（closure）**取代价格出清（`ch06#L669-L778`，`ch07#L12-L108`，`[p. 13–15, 23–25]`）；
   - **四式记账原则（Quadruple-entry principle）**：任何跨部门金融交易在交易矩阵中至少改动四个单元格（收付双方各占两格），保障“一切皆有所来，一切皆有所去（everything comes from somewhere and everything goes somewhere）”与“没有黑洞（no black holes）”（`ch07#L857-L867, L1387-L1439`，`[p. 38, 47–48]`）；
   - **非遍历历史时间与过程理性（Procedural/Reasonable rationality）**：经济主体不作全局最优化，而是依据存量—流量规范（stock-flow norms）对上期失衡做出部分调整；$n$ 部门完全闭合模型必然存在 1 条由其余 $n-1$ 条逻辑蕴含的**冗余/隐藏方程（redundant equation）**（`ch06#L479-L591, L808-L848`，`ch08#L549-L592`，`[p. 9–11, 16, 67–68]`）。

### 1.2 核心制度账户与货币回路序列（Ch. 2）
1. **部门拆分的必要性**：绝不能把住户与生产企业合并为“私人部门”，也不能把商业银行合并进非金融企业；政府部门需拆分为**纯政府（财政部）**与**中央银行**（后者将所持国库券利息利润 $F_{cb}$ 全额上缴财政，故政府净付息仅针对私人持有债务 $B_h$）（`ch07#L121-L146, L540-L553, L1048-L1060`，`[p. 25–26, 32, 41]`）。
2. **股票作负债与市场价重估（Tables 2.2–2.4, 2.7）**：尽管法律上股权非企业负债，为保持全经济矩阵行和为零，企业与银行发行股份按市价计入发行方负债；当托宾 $q>1$ 时企业账面净值为负，全经济净值精确等于有形资本存量 $K$。从期初存量经交易流量矩阵（Table 2.6，资金来源为正、资金运用为负）与重估/资本利得账户（Table 2.7），严格衔接期末存量（`ch07#L222-L433, L1138-L1344`，`[p. 27–31, 43–46]`）。
3. **私人信贷回路 vs 国家货币回路（Tables 2.8–2.11）**：
   - **私人货币三步回路**（Graziani 1990）：（1）企业向银行借贷支薪，银行**凭空创造（*ex nihilo*）**等额贷款与企业存款（驳斥可贷资金论“先存款后放贷”）；（2）支薪后存款转入家庭且未售产品形成按成本计价的存货 $I=WB=L_f=M_h$（初始融资 initial finance）；（3）家庭消费与购股使存款回流企业偿还贷款，完成货币的创造、流通与毁灭（流出 efflux 与回流 reflux）（`ch07#L1350-L1596`，`[p. 47–51]`）。
   - **国家支出与银行体系制度分岔**：政府赤字无论最初向央行发债还是向商行发债，**在第一瞬都必然先“货币化”**；在央行钉住目标利率下，商业银行或家庭不愿持有的超额准备金最终必经央行公开市场卖券吸收。全书据此区分 Hicks (1974) 的**资产本位体系（asset-based / auto-economy，英美模式，靠国库券缓冲流动性）**与**透支体系（overdraft economy，欧陆与多数国家模式，商行长期负债于央行再贷款 $A$）**（`ch07#L1598-L1978`，`[p. 51–56]`）。

### 1.3 纯政府货币、国定货币与资产组合演化（Ch. 3–5）
1. **Model SIM / SIMEX（Ch. 3，纯劳动服务+政府纸币 $H$）**：
   - **国定货币（Chartalism）因果链**：政府印钞购买服务（$G$），立法赋予法定法偿地位（legal tender）并课征必须以该货币缴纳的税收（$T=\theta \cdot W N_s$），从而创造对国家货币的刚性需求。税收回笼即货币销毁（`ch08#L72-L88, L600-L613`，`[p. 58, 68]`）。
   - **短期乘数 vs 长期稳态**：传统乘数 $Y^*=G/[1-\alpha_1(1-\theta)]$ 仅是未达存量均衡的短期解（存在持续赤字）；引入滞后财富消费项 $\alpha_2 H_{h-1}$ 后，消费函数等价于部分财富调整方程 $\Delta H_h = \alpha_2(\alpha_3 YD - H_{h-1})$（目标财富—收入比 $\alpha_3=(1-\alpha_1)/\alpha_2$）。静止稳态下收支平衡，$Y^* = G/\theta$（**财政立场 fiscal stance**），$H^* = \alpha_3(1-\theta)G/\theta$；冗余方程 $H_h = H_s$ 靠会计逻辑自动成立，无需利率市场出清（`ch08#L475-L1033`，`[p. 66–77]`）。
   - **预期错误与货币缓冲器（SIMEX）**：当现实存在不确定性，消费基于预期可支配收入 $YD^e$，实际收入偏差完全被现金余额吸收：$H_h - H_d = YD - YD^e$。即便预期完全僵化（inert expectations），存量自动修正仍能收敛到同一稳态 $G/\theta$（仅过渡路径与稳态公债规模更大）（`ch08#L1092-L1412`，`[p. 78–83]`）。
   - **平均滞后定理与增长稳态赤字（Appendices 3.3–3.4）**：财政冲击的平均传导滞后严格由公债/税收比锁定：$ML = \alpha_3(1-\theta)/\theta$，与短期边际消费倾向 $\alpha_1$ 无关；若经济以正速率 $g_r$ 稳态增长，则维持私人部门财富/收入比必然要求政府持续运行财政赤字 $\Delta H^*/Y^* = g_r(1-\theta)(1-\alpha_1)/(g_r+\alpha_2)$，直接颠覆马斯特里赫特条约与布朗黄金规则的“零赤字/平衡预算”教条（`ch08#L1845-L2176`，`[p. 92–98]`）。
2. **Model PC（Ch. 4，政府货币+短期国库券 $B$+央行）**：
   - 家庭两阶段层级决策（先定消费与储蓄规模，再依 Brainard–Tobin 添加约束矩阵分配财富）。央行作为国库券**剩余买家**（$B_{cb} = B_s - B_h$），外生设定利率 $r$ 并按需供给现金（$H_s = H_h$ 为隐藏方程），彻底反转“外生货币决定均衡利率”的新古典闭合（Appendices 4.3–4.4）（`ch09#L255-L462, L1467-L1628`，`[p. 103–107, 127–130]`）。
   - **高利率的反直觉扩张效应与债务/GDP 比刚性**：由于债务利息支付计入家庭可支配收入并受乘数放大，稳态国民收入 $Y^* = G_{NT}/\theta$（$G_{NT} = G + r B_h^*(1-\theta)$）与利率正相关、与节俭度正相关（暂破节俭悖论）；即便加息在短期压低消费（PCEX2），长期仍推高稳态公债与产出，且短期税收萎缩叠加利息飙升反令财政赤字恶化。稳态 $V^*/YD^* = \alpha_3$ 由家庭储蓄习惯决定，政府无法靠削减支出压低公债/GDP 比，唯有加税或降息可降该比率（代价是压低稳态产出）（`ch09#L659-L1359`，`[p. 111–125]`）。
3. **Model LP（Ch. 5，长期永续公债+资本利得+内生紧缩迟滞）**：
   - 引入长债 $BL$（每张每年付息 $1$，价格 $p_{bL}=1/r_{bL}$）及**奥斯特加德几何分解**（$\Delta(p_{bL}BL) = \Delta BL \cdot p_{bL} + \Delta p_{bL} \cdot BL_{-1}$），区分常规收入 $YD_r$ 与 Haig–Simons 收入 $YD_{hs} = YD_r + CG$，并在 Tobin 垂直加总约束上增补 Godley 水平加总约束（`ch10#L20-L796`，`[p. 131–146]`）。
   - **收益率曲线控制与 1951 美联储—财政部协议**：央行与财政部完全有能力同时固定短期与长期利率（战后低利率锁债期直至 1951 Treasury-Fed Accord）；现实中长端利率受市场流动偏好驱动（Model LP2），源自财政部自我设定的长短债目标比例区间 $TP$（`ch10#L934-L1401`，`[p. 149–159]`）。
   - **加息滞后紧缩与马斯特里赫特紧缩迟滞（Model LP3）**：长债价格暴跌造成家庭财富资本损失，滞后压低消费；若政府遵循“财政部观点”在 $PSBR/Y > 3\%$ 时自动削减 $G$，系统便丧失外生锚、陷入**路径依赖与深度内生性（hysteresis）**，长期衰退无法自动修复（`ch10#L1012-L1088, L1407-L1652`，`[p. 151–153, 160–165]`）。

### 1.4 开放经济、双赤字与补偿原则（Ch. 6）
1. **Model REG（同一主权财政—货币下的南北两区）**：
   - 严守全球闭合矩阵（无孤立“国际收支列”）。北区财富变化 $\Delta V^N = (G_T^N - T^N) + (X^N - IM^N)$，静止稳态下贸易逆差区必然对应联邦财政在该区的等额逆差，且由统一财政自动转移支付平滑完成，居民毫无支付危机感。Authors 借此直指**欧洲货币联盟（EMU）制度悖论**：在缺少统一财政转移的货币同盟中，贸易逆差成员国在无增长稳态下**在数学上必然**存在预算赤字，故《马斯特里赫特条约》强制所有成员国实现预算平衡或盈余在封闭同盟内部逻辑上不可能成立（`ch11#L424-L754`，`[p. 176–183]`）。
2. **Model OPEN（两国独立主权货币+固定汇率/金本位）**：
   - 无联邦转移后，南国贸易逆差须靠央行黄金/外汇储备流出弥补（准静止稳态 $or^S = -or^N$）。作者发现：**南国储备持续流失并不会自动推高国内利率或收缩货币供给**！央行只要维持目标利率，国库券持仓就会内生上升以精准抵消黄金流出——此即**补偿原则（Compensation Thesis / 内生冲销）**。由此彻底否证休谟“价格—铸币流动机制”、金本位“游戏规则”及蒙代尔—弗莱明 IS/LM/BP 供给驱动型内生货币叙事（`ch11#L1440-L1788`，`[p. 194–201]`）；Appendix 6.3 援引 Bloomfield (1959) 对 1880–1913 年 11 国央行（60% 年份内外资产反向变动）与 Nurkse (1944) 对 1922–1938 年 26 国央行（60% 反向变动）的实证支持；Appendix 6.4 进一步证明即便在放弃国内信贷的**纯货币局（currency board）**下，政府在货币局的存款波动仍使当局保留自主设定利率的能力（`ch11#L2524-L2652`，`[p. 213–215]`）。
   - **国际调整的非对称衰退偏误**：储备耗尽迫使逆差国推行紧缩财政（World Bank/IMF 方案）或管制进口，而顺差国无扩张紧迫感，导致世界经济内生紧缩偏误；而靠自动加息应对储备流失在无资本流动下更会因推高公债利息而发散崩溃（`ch11#L1790-L2070`，`[p. 201–207]`）。

### 1.5 私人银行货币、混合货币体系与通胀会计（Ch. 7 & Ch. 10）
1. **Model BMW / BMWK（Ch. 7，纯私人银行货币、固定资本与阶级分配）**：
   - 无政府与国债时，家庭财富=存款=贷款=固定资本（$V_h = M_h = L = K$）。在此纯私人体系中，**凯恩斯节俭悖论恢复**（节俭压低稳态产出），且贷款利率 $r_l$ 与生产力 $pr$、资本产出比 $\kappa$、折旧 $\delta$ 共同刻画古典工资—利润边界 $W^* = pr[1-(r_l+\delta)\kappa]$：若消费函数按剑桥/卡莱茨基区分工资消费倾向与利息消费倾向（$\alpha_{1w} > \alpha_{1r}$，BMWK），加息便通过压低实际工资、向食利者再分配而降低稳态产出与就业（`ch12#L574-L850, L1204-L1522`，`[p. 227–233, 240–247]`）。
2. **Model INSOUT（Ch. 10，内外部货币合一、活跃商行与通胀会计）**：
   - **银行与央行运行机制**：家庭持五类资产（现金 $H$、无息活期存款 $M1$、定期存款 $M2$、国库券 $B$、长债 $BL$），$M1$ 充当家庭预算缓冲器；企业存货按历史成本估值并由商行透支贷款一对一即时融资（$L_d = IN$），使未售利润得以兑现分红；商行是**国库券利率的接受者、存贷款利率的制定者**，以国库券持仓为流动性缓冲（净流动性比率 $BLRN$ 下限触发央行再贷款 $A_d$ 并推动银行上调存款利率 $r_m$ 吸储；银行利润率 $BPM$ 上下限调节贷款利率 $r_l$）。央行控制短/长基准利率、充当国库券剩余买家并按需提供再贷款；**冗余方程为商业银行准备金供求相等（$H_{bs} = H_{bd}$）**（`ch15#L246-L288, L1079-L1526`，`ch16#L1-L130`，`[p. 317, 331–341]`）。
   - **四大关键政策反直觉推论（Simulations 1–6）**：
     1. 经济扩张与银行流动性偏好上升不会自动造成高利率或信用失控；即使零法定准备金（如加拿大、瑞士），央行依然完全掌控隔夜拆借利率（`ch16#L805-L848, L114-L129`，`[p. 341, 356–357]`）。
     2. **彻底驳倒货币乘数（Simulation 3）**：法定准备金率 $\rho$ 从 10% 翻倍至 20%，不会让货币供给减半；银行先向央行借款补足准备金，继而调高存款利率吸引家庭抛券存钱、提高贷款利率转嫁“准备金税”，最终稳态银行存款反而不降反升（`ch16#L850-L1006`，`[p. 357–360]`）。
     3. **持久通胀下的真实财政立场与“第22条军规”（Simulation 6 & §10.7.8）**：持续通胀侵蚀公债实际价值，故在零实际赤字稳态下政府必须呈现正的名义赤字（$PSBR/p > 0$）。若名义利率未能随通胀同步上调，政府实际财政立场会因通胀收益而被动紧缩并压低稳态产出 $y^*$；若央行与政府同步加息保实际利率，短期长债资本损失又会引发衰退、推高名义赤字进而诱发政治紧缩——作者以此解释 **1970 年代末至 1980 年代初的滞胀困境**（`ch17#L50-L489`，`[p. 365–373]`）。

---

## 二、核心论断与一字不差直引（精选核心锚点）

1. **国定货币（Chartalism）与征税驱动货币接受度**（Ch. 3，`ch08#L72-L80`，`[p. 58]` / `[PDF p. 103]`）：
   > "The government buys services and pays for them with money, which consists of pieces of paper which it prints. Money is made acceptable as a means of payment because there is a law which makes it legal tender, which means that creditors are legally obliged to accept money in settlement of debts. The government also levies taxes and ordains that these be paid in money, which people therefore have to obtain by selling their services for it. In other words, all transactions occur in government money, that is, banknotes issued by government. This government money is the vehicle via which people receive income, settle their debts, pay their taxes, and store their wealth."
2. **财政赤字与公债内生性（反马斯特里赫特/黄金规则）**（Ch. 3 Appendix 3.4，`ch08#L2085-L2097`，`[p. 97]` / `[PDF p. 142]`）：
   > "Given the level of activity, the quantity of private wealth and the rate at which it accumulates are determined entirely by the propensities of the private sector, which the government cannot change. But this is to imply (again given the level of activity) that government deficits and debts (being identically equal to, respectively, private saving and wealth) are endogenous variables which cannot be controlled by governments. This conclusion totally contradicts many influential, or even statutory, proposals regarding the regulation of fiscal policy which are made in abstraction from any consideration of how economies actually work – for instance the European Maastricht rules, Gordon Brown’s Golden Rule in the United Kingdom and, most important, the view widely held by ignorant politicians and members of the public that government budgets should be balanced."
3. **公共支出初始必然货币化与央行利率锚定**（Ch. 2，`ch07#L1746-L1764`，`[p. 53]` / `[PDF p. 98]`）：
   > "As a consequence, the deficit cannot but be ‘monetized’ initially, in line with what neo-chartalist post-Keynesians have been recently arguing (Wray 1998: ch. 4–5; Mosler and Forstater 1999). The matrices of Tables 2.9B and 2.9C also show the standard result, so often underlined in mainstream textbooks, that private banks now wind up with additional reserves, the Hb entry in the capital account of banks. These extra reserves do not mean however that a multiple amount of money deposits will be created, as the standard money multiplier has it. ... As we shall see more formally in Chapter 4, if the central bank is to keep the interest rate at its target level, the central bank must sell to the banks (and to households) the bills that they look for, and by so doing, the central bank will absorb the money balances that neither the banks nor the households wish to hold."
4. **政府无法控制准备金数量，仅能定价利率**（Ch. 10，`ch16#L106-L113`，`[p. 341]` / `[PDF p. 386]`）：
   > "Still the amount supplied will necessarily be equal to the amount demanded. It is our belief that this is a finding which confirms the imaginative insights of some post-Keynesian monetary economists, such as Le Bourva, Kaldor and Moore, who did not use formal methods of exposition. The quantity of reserves supplied by the government to banks cannot be directly controlled. All that the government can control is the rate of interest it charges when it finds itself making funds available."
5. **货币局与固定汇率下的补偿原则（Compensation Thesis）**（Ch. 6，`ch11#L1635-L1653`，`[p. 198]` / `[PDF p. 243]`；另见 Appendix 6.4 `ch11#L2637-L2652`，`[p. 215]` / `[PDF p. 260]`）：
   > "Although there is no deliberate ‘sterilization’ of falling reserves by the central bank, the fall in foreign reserves is nonetheless continuously offset by the increase in the amount of bills held by the central bank, as is shown in Figure 6.10. This increase is entirely endogenous to the behaviour of the central bank and of the entire economic system. One could say that it arises as a consequence of the decision by the central bank to keep the rate of interest on bills constant."
6. **欧元区“双赤字”数学必然性**（Ch. 6，`ch11#L720-L729, L742-L754`，`[p. 182–183]` / `[PDF p. 227–228]`）：
   > "In the steady state, or rather, in a stationary steady state without growth, and excluding any third party, it is impossible for both regions of a country, or for both countries of a monetary union, to simultaneously enjoy government budget surpluses or balanced budgets." / "the laws of accounting are such that the country running a trade deficit must be running a government budget deficit as well once the steady-state position is reached. ... Taking all the countries of the eurozone as a whole, equation (6.32) shows that a rule forbidding all countries to run a budget deficit in the long run, and hence in the stationary state, makes no economic sense."
7. **四式记账与全系统一致性定律**（Ch. 1 & Ch. 2，`ch06#L739-L743`，`[p. 14]`；`ch07#L859-L867`，`[p. 38]`）：
   > "In the words of Godley and Cripps (1983: 18), ‘the fact that money stocks and flows must satisfy accounting identities in individual budgets and in an economy as a whole provides a fundamental law of macroeconomics analogous to the principle of conservation of energy in physics’."

---

## 三、核心概念、统计口径与方法论界定

- **Outside money（政府/高能货币 $H$）vs Inside money（私人银行存款货币 $M$）**：前者为中央银行或财政部负债（初始由公共支出创造、税收销毁，分居民持现 $H_h$ 与商行储备 $H_b$），后者由商业银行发放贷款时同步创造、偿贷时销毁（`ch08#L12-L24`，`ch15#L1151-L1191`，`[p. 57, 332]`）。
- **国民账户 NIPA vs 资金流量 Z.1 / 1968 SNA 口径警示**：
  - 标准 NIPA 将自住房视为虚构房地产企业，把家用耐用消费品计入当期消费，且未把未分配利润明确转入资本账户与金融交易耦合；Fed Z.1（1952 起）将股票市值排除在企业负债之外以维持“股东权益”为正，但在 SFC 宏观矩阵中必须把股票市值计入发行企业负债，否则跨部门资产行无法加总归零（`ch07#L208-L433, L645-L664`，`[p. 27–31, 34]`）。
  - 政府利息支出属转移支付，不计入 GDP（$Y$），但计入家庭可支配收入（$YD$）与税基（`ch09#L170-L174, L236-L253`，`[p. 101, 103]`）。
- **通胀会计与两种收入/预算口径**：
  - **常规可支配收入（$YD_r$）vs Haig–Simons 收入（$YD_{hs} = YD_r + CG$）**：实际常规可支配收入 $yd_r = YD_r/p - \pi \cdot V_{-1}/p$，必须扣除通胀对期初财富的购买力侵蚀（`ch10#L318-L497`，`ch15#L598-L652`，`[p. 137–140, 323]`）。
  - **名义财政赤字（$PSBR$）vs 通胀调整实际财政余额**：后者扣除通胀对期初公债存量的侵蚀收益 $\Delta p/p \cdot (B_{s-1}+BL_{s-1}p_{bL-1})$；正通胀稳态下实际财政余额为零，而名义赤字必然为正（`ch17#L126-L170, L241-L263`，`[p. 366–369]`）。
- **存量—流量规范与平均滞后**：家庭财富/可支配收入目标比 $\alpha_3 = (1-\alpha_1)/\alpha_2$；模型 SIM 财政乘数平均滞后 $ML = \alpha_3(1-\theta)/\theta$；银行净流动性比率 $BLRN = (B_{bd} - A_d)/(M1_s + M2_s)$（`ch08#L952-L968, L1890-L1900`，`ch15#L1416-L1459`，`[p. 75, 93, 337]`）。

---

## 四、经验事实与历史制度锚点收获

- **1946–2005 年美国非农非金融企业内部资金/总投资比（Fig. 2.1, Fed Z.1）**：几乎每一年均高于 `1.0`（2001/2005 资产负债表见 Table 2.2，2005 年家庭净值 $52,100bn，企业有形资本 $11,750bn、金融资产 $11,975bn、贷款 $10,125bn、股票 $10,925bn），证实保留盈余而非外部借贷是美国企业投资主要“最终融资”来源（`ch07#L273-L343, L703-L733`，`[p. 28–29, 35–36]`）。
- **1951 年美国《财政部—美联储协议》（Treasury-Fed Accord）**：二战后为压低巨额战债付息成本，货币当局长期同时钉住短端与长端利率；1951 年协议免除美联储钉住长债义务，此后各国央行才逐步退守仅控短端隔夜/国库券利率（`ch10#L942-L975`，`[p. 149–150]`）。另见 2005 年初加拿大央行国内资产近 75% 为长期债券（非仅有短期票据，fn. 2），且加拿大与瑞士实行零法定准备金率仍有效控制隔夜利率（`ch10#L260-L267`，`ch16#L114-L129`，`[p. 136, 341]`）。
- **1974–1976 年英国 CEPG“新剑桥”预测与通胀会计修正史**：1974 年 1 月 Godley & Cripps 凭跨部门余额恒等式准确预测 Heath–Barber 繁荣破产与 20%+ 通胀（实际达 26%）；1975 年高通胀下因未扣除家庭财富实际贬值导致 CEPG 与 NIESR、Richard Stone 同陷储蓄率预测偏差（NIESR 低估个人储蓄率 6 个百分点），直至 Godley & Cripps (1983) 与 Coutts, Godley & Gudgin (1985) 完成通胀会计整合；1979–1992 撒切尔货币主义实验期间英国增速为战后最低，计入威尔士与北方转领伤残津贴的工业工人后失业人数升至至少 400 万（`ch05#L123-L214`，`[p. xxxvi–xxxviii]`）。
- **1880–1913 与 1922–1938 年金本位“补偿”实证 & 货币局案例**：Bloomfield (1959) 对 1880–1913 年 11 国央行检验显示 60% 年份国际资产与国内资产反向变动（同向仅 34%）；Nurkse (1944) 对 1922–1938 年 26 国检验显示 60% 反向（同向仅 32%），证明所谓金本位“自动调节游戏规则”实为历史神话；1931 年英国脱金本位系外汇储备按小时分钟耗尽触发；1991 年阿根廷与保加利亚、立陶宛重启殖民时代式货币局（currency board），但保加利亚国家银行实务上仍宣布基准利率，印证通过政府存款缓冲仍可施行利率自主（`ch11#L2079-L2091, L2524-L2652`，`[p. 208–209, 213–215]`）。
- **20 世纪末主要国家高利率—财政紧缩经验**：引述 Atul Sood (1999) 对美、加、法、德及印度近 30 年数据的格兰杰因果检验：实际高利率在短期推高整体赤字/GDP，随后倒逼政府削减科教卫支出、制造基本财政盈余；另引述 1980 年代意大利公债/GDP 超 100% 且主要由本国居民持有时，高利率反而向居民注入巨额利息收入形成扩张效应（`ch09#L951-L955 fn. 12`，`ch10#L1435-L1462`，`[p. 116, 160–161]`）。

---

## 五、关联论断卡
- `CLM-godley-lavoie-2007-stock-flow-consistent-state-money`
- `CLM-godley-lavoie-2007-fiscal-monetary-nexus-and-central-bank`
