# Wave 1 专著摄入全维度辩证审计报告（Defect-Only）

- **审计对象**：Wave 1 专著摄入全套产物（9 册已精读专著所涉 18 张 `CLM-*` 卡、7 张新建 `EVT-*` 卡、`timeline/L2_chronicles/L2_state_extraction_and_governance_cycles.md`、`timeline/L1_milestones/L1_state_evolution_backbone.md`、`timeline/events_ledger.jsonl`、3 张新建 `SCH-*` 卡、7 篇更新 `DEB-*` 争鸣卡、`glossary/CONCEPT_GENEALOGY_INDEX.md` 第四节、18 张更新 `CON-*/THE-*/POL-*` 卡片、全库未精读 8 册专著状态诚实性，以及 `graph/edges.jsonl` 与 `[T1]` 长度门禁）
- **审计模式与同源受限声明**：**Phase 1 异构 `codex/gpt-6.1-terra` + Phase 2 同源受限（无其他异构可用模型接续）`gemini-4-hydrogen` 独立上下文补全审计**（因 OpenAI/Codex 与 Claude 均达配额上限中断，Phase 2 由同属 Gemini 家族之独立上下文接续完成全量原文核验与补全；Phase 1 检出之 P1 已在 Phase 2 逐行复核原文并确认其向实体卡扩散之连带缺陷）
- **审计基准日**：`2026-12-10`
- **结论汇总**：**P0 = 3 项**（涉及 3 处位置） · **P1 = 4 项**（涉及 15 处具体路径） · **P2 = 5 项**；其余全部已核查维度明确标注 `0 缺陷`。

---

## 一、P0 级缺陷清单（致命事实 / 统计口径 / 年份时序硬伤）

### P0-1：`L2` 专题卷混淆“两税占全国财政收入 53.6%”与“中央收入比重”，并将“1993 年基数部分占比 16%”误写为“基数返还与 1:0.3 增量返还合计占比”

- **Exact Path**：`timeline/L2_chronicles/L2_state_extraction_and_governance_cycles.md:50`
- **核验依据**：
  - `sources/monographs/zhou_feizhou_2012_yi_li_wei_li/ch04_第四章_分税制改革及其影响.md:44`：“1994年这两项税收总计3089.7亿元，占当年财政收入的53.6%”（该 53.6% 为增值税+消费税两税全额占全国财政收入之比，其中增值税 25% 仍属地方收入，非纯“中央收入比重”）。
  - `ch04_第四章_分税制改革及其影响.md:66, 69`：“从总量上看，时间越长，该省所得的返还数占该省税收数的比重越小。1994年这个比重为88%，五年之后到1998年将会迅速减小到54%，十年之后则会下降到29%……假如按照20%的增长率计算，十年之后**基数部分**只在税收总量约占16%”（29% 为基数返还+1:0.3增量返还合计占比，16% 仅为其中 1993 年基数部分占比）。
- **Target → Replacement**：
  - **Target**：`尽管中央收入比重迅速跃升（1994 年两税占全国财政收入 53.6%），但中央支出约 30%、地方约 70% 的支出责任格局并未同步上移，且 1993 年基数返还与 1:0.3 增量返还在十年后稀释至约 16%（\`CLM-zhou-feizhou-2012-tax-sharing-and-suspension\`）。`
  - **Replacement**：`尽管中央收入比重迅速跃升（1994 年增值税与消费税两税合计占全国财政收入 53.6%，其中消费税全归中央、增值税央地按 75:25 共享），但中央支出约 30%、地方约 70% 的支出责任格局并未同步上移；按周飞舟以 20% 年均增速所作测算，1993 年基数返还与 1:0.3 增量返还合计占该省税收比重在十年后降至 29%，其中 1993 年基数部分仅占约 16%（\`CLM-zhou-feizhou-2012-tax-sharing-and-suspension\`）。`

### P0-2：`EVT-2008` 与 `L2` 专题卷错置周雪光（2017）环保考核田野年份与控制权转换时序（将 2008 年省厅收紧与 CL 县调名误置为 2009–2010 年）

- **Exact Path**：
  - `cards/events/EVT-2008-environmental-midterm-collusion.md:24`
  - `timeline/L2_chronicles/L2_state_extraction_and_governance_cycles.md:57`
- **核验依据**：
  - `sources/monographs/zhou_xueguang_2017_institutional_logic/ch01_section.md:83, 275-278`：2007 年是**国家环保部**突然收紧对省环保厅考核，**2008 年**是省环保厅突然采取严格验收步骤拒绝市局大部分减排量。
  - `ch01_section.md:90-95`：“图3-5和图3-6呈现了**2008年**根据省环保厅认可的各县COD和SO2减排的排名序列，以及市环保局重新调整后的排名序列……根据省环保厅的检查结果，‘CL’县环保局的COD减排，远远未能达到年度目标的要求，但是经过市环保局的重新调整，该县环保局在全市排名第一”（非“2009–2010 年”）。
  - `ch02_section.md:183-199`：2008 年因市局总体已达 60% 中期目标，市局已转向政治联合体逻辑帮落后县（CK、CM）调配污水减排量；2009–2010 年“终局博弈”则先单方面提高县局认可度保全部门达标，随后才在压缩分差前提下引入绩效排序。
- **Target → Replacement**：
  - **Target (`EVT-2008-environmental-midterm-collusion.md:24`)**：`- **控制权收放与运动式收紧**：2007 年环保部/省厅突击削减认定率、2008 年中期考核纳入政绩，显著压缩地方谈判空间并激发“运动型”威慑；2009–2010 年市局又在行使“激励分配权”时人为调高落后县（如 CL 县）排名以保全政治联合体过关，在行政发包制、高度关联型与松散关联型之间周期切换（Zhou Xueguang 2017）。`
  - **Replacement (`EVT-2008-environmental-midterm-collusion.md:24`)**：`- **控制权收放与运动式收紧**：2007 年环保部突击削减省厅认定率、2008 年省厅对市局转向严格验收且中期考核正式纳入县级政绩，显著压缩市局谈判空间；同时市局在 2008 年行使“激励分配权”时人为调高落后县（如 CL 县、CK/CM 县）完成量与排名，并在 2009–2010 年终局博弈中保全部县局过关后再有限引入排序，在行政发包制、高度关联型与松散关联型之间动态切换（Zhou Xueguang 2017）。`
  - **Target (`L2_state_extraction_and_governance_cycles.md:57`)**：`  - **2008 年环保“十一五”中期考核周期**（\`EVT-2008-environmental-midterm-collusion\`）：2006–2010 年减排周期中，2007 年省厅/环保部突击削减认定、2008 年中期考核纳入政绩触发运动式收紧，压缩上下级谈判空间；但 2009–2010 年市环保局又在行使激励分配权时人为调高落后县（CL 县）排名以保全政治联合体过关，推动治理模式在行政发包制、高度关联与松散关联间动态摆动。`
  - **Replacement (`L2_state_extraction_and_governance_cycles.md:57`)**：`  - **2008 年环保“十一五”中期考核周期**（\`EVT-2008-environmental-midterm-collusion\`）：2006–2010 年减排周期中，2007 年环保部收紧省厅认定、2008 年省厅对市局实施严格验收且中期考核纳入县级政绩，压缩上下级谈判空间；同时市环保局在 2008 年行使激励分配权时人为调高落后县（如 CL 县）排名，并于 2009–2010 年终局博弈确保全员达标以保全政治联合体，推动治理模式在行政发包制、高度关联与松散关联间动态摆动。`

### P0-3：`L2` 专题卷将成都“全国统筹城乡综合配套改革试验区”时间误标为 `2003–2008 年`

- **Exact Path**：`timeline/L2_chronicles/L2_state_extraction_and_governance_cycles.md:53`
- **核验依据**：`sources/monographs/zhou_feizhou_2012_yi_li_wei_li/ch14_第十四章_土地金融和城市化_三位一体_的发展模式.md:53, 79, 82` 明确写明 2003–2008 年是成都市财政收入高增长统计区间，而“**2007年**，成都市正式成立了全国统筹城乡综合配套改革试验区”，进而推行“农民上楼、资本下乡”与“增减挂钩周转指标”。
- **Target → Replacement**：
  - **Target**：`2003–2008 年成都借“统筹城乡”与宅基地“增减挂钩周转指标”（邛崃成本 26 万/亩 vs 大成都交易价 50–100+ 万/亩），进一步在耕地红线约束下将该模式扩展至中西部纯农区，塑成不以工业化和人口市民化为前提的“半城市化”。`
  - **Replacement**：`2003–2008 年成都市一般预算税收与土地出让快速扩张（2008 年本级可用财力 55% 来自土地与城建），2007 年获批全国统筹城乡综合配套改革试验区后更借宅基地复垦“增减挂钩周转指标”（邛崃成本约 26 万/亩 vs 大成都卖价 50–100+ 万/亩），进一步在耕地红线约束下将该模式扩展至中西部纯农区，塑成不以工业化和人口市民化为前提的“半城市化”。`

---

## 二、P1 级缺陷清单（时序混同、机制简并、个案范畴越界、学派缺席）

### P1-1 [Phase 1 保留复核 + 发现扩散至实体卡]：将 `Ang (2020)` 1998 年改革起点与 2005 年通过 / 2006 年施行的《公务员法》混同

- **Exact Paths**：
  1. `historiography/claims/CLM-ang-2020-evolution-of-chinese-corruption.md:25`
  2. `historiography/claims/CLM-ang-2020-unbundled-corruption-access-money.md:28`
  3. `cards/concepts/CON-corruption-rent-seeking-and-anticorruption.md:25`（**Phase 2 扫库新检出向实体卡传染**）
  *(附：`reading-notes/RN-ang-2020-chinas-gilded-age.md:23, 35` 存在同源表述，建议主控官安排 `close-reader` 一并校准)*
- **核验依据**：`sources/monographs/ang_2020_chinas_gilded_age/ch36_from_1993_to_2000_building_a_socialist_m.md:77-78` 与 `ch14_explaining_the_paradox.md:125-128` 概述自 1998 年启动并持续推进（“began in 1998 under Premier Zhu Rongji and is still being expanded”）的能力建设清单；而同书第 4 章 `ch59_conclusion.md:157` 亦明载“The passing of the Civil Service Law in 2006 gave these bureaucrats the formal title of ‘civil servants’”（法定 2005 年 4 月通过、2006 年 1 月施行）。
- **Target → Replacement**：
  1. **`CLM-ang-2020-evolution-of-chinese-corruption.md:25`**：
     - **Target**：`1998 年朱镕基在 1997 亚洲金融危机催化下推行标准预算、国库单一账户、政府采购、会计脱钩与《公务员法》`
     - **Replacement**：`1998 年起朱镕基在 1997 亚洲金融危机催化下启动行政与财政能力建设（标准预算、国库单一账户、政府采购、会计脱钩及后续于 2005 年通过、2006 年施行的《公务员法》等）`
  2. **`CLM-ang-2020-unbundled-corruption-access-money.md:28`**：
     - **Target**：`1998 年起朱镕基推行《公务员法》、国库统一与电子缴款等改革抑制盗窃与疏通费`
     - **Replacement**：`1998 年起朱镕基启动并持续扩展的国家能力建设（国库统一、电子缴款及后续于 2005 年通过、2006 年施行的《公务员法》等）抑制盗窃与疏通费`
  3. **`cards/concepts/CON-corruption-rent-seeking-and-anticorruption.md:25`**：
     - **Target**：`1998 年国库统一、《公务员法》等能力建设因与地方主官优化营商环境**激励相容**而压降了非交易性盗窃与基层“三乱”`
     - **Replacement**：`1998 年起启动的国库统一、预算监管及后续《公务员法》（2005 年通过、2006 年施行）等能力建设因与地方主官优化营商环境**激励相容**而压降了非交易性盗窃与基层“三乱”`

### P1-2：违背周飞舟（2012）原文明确辨析，将“以县为主”事权上移与工资基数回流简并为“县级截留逾八成转移支付”

- **Exact Paths**（共 8 处，11 行）：
  1. `cards/events/EVT-2002-rural-tax-fee-and-income-tax-sharing.md:19, 24`
  2. `timeline/L2_chronicles/L2_state_extraction_and_governance_cycles.md:52`
  3. `cards/concepts/CON-central-local-relations.md:25, 34`
  4. `cards/policies/POL-tax-sharing-reform-1994.md:25, 32`
  5. `cards/concepts/CON-fiscal-taxation-system.md:26`
  6. `cards/concepts/CON-grassroots-governance.md:24`
  7. `historiography/debates/DEB-central-local-governance-paradox.md:21`
  8. `glossary/CONCEPT_GENEALOGY_INDEX.md:87`
- **核验依据**：`sources/monographs/zhou_feizhou_2012_yi_li_wei_li/ch07_第七章_基层政权的_悬浮_状态.md:83` 明确纠偏：“**首先需要说明的是，这并不能算是县政府截留了对乡村的转移支付补助。**因为根据我们介绍的‘以县为主’的教育改革情况，农村乡村两级义务教育是县财政的主要责任”；`ch07:121, 126-129` 更明确核算湘潭县逾 80% 转移支付未下拨乡镇的原因：“**从表面上看，县级政府截取了大部分的税费改革转移支付，但实际上这些转移支付资金中许多被用来提高乡镇的支出基数**……68%归县财政统筹用于教育；13%直接补乡村；19%用于提高乡镇政府人员的工资和公用经费”（`CLM-zhou-feizhou-2012-tax-sharing-and-suspension.md:22` 本身表述准确，但下游事件卡/实体卡/争鸣卡/L2/索引表普遍退化为“截留”）。
- **Target → Replacement**：
  1. **`EVT-2002-rural-tax-fee-and-income-tax-sharing.md:19`**：
     - **Target**：`在“双重挤压效应”下，中西部乡镇随县级截留转移支付与工资统发逐步“空壳化/悬浮化”`
     - **Replacement**：`在“双重挤压效应”下，中西部乡镇随“以县为主”教育上收、县级留用及工资基数统发逐步“空壳化/悬浮化”`
  2. **`EVT-2002-rural-tax-fee-and-income-tax-sharing.md:24`**：
     - **Target**：`县级留存绝大部分转移支付（如湘潭县留逾 80%），乡镇预算退化为“吃饭财政”`
     - **Replacement**：`县级因教育事权上收与重算支出标准留存大部分转移支付（如湘潭县逾 80%，其中 68% 归县教育统筹、19% 以提高乡镇工资与公用经费基数回流），乡镇预算退化为“吃饭财政”`
  3. **`L2_state_extraction_and_governance_cycles.md:52`**：
     - **Target**：`且县级截留大量转移支付（如湖南南县龙头乡 177.8 万仅实发 55.7 万，湘潭县留逾 80% 转为“半专项紧箍咒”）`
     - **Replacement**：`且县级因“以县为主”教育与人武事权上移留用大量转移支付（如湖南南县龙头乡 177.8 万仅实发 55.7 万；湘潭县表面留用逾 80%，实系 68% 归县教育、19% 转为乡镇工资基数并带“半专项紧箍咒”）`
  4. **`CON-central-local-relations.md:25`**：
     - **Target**：`后续税费改革借“以县为主”截留逾八成转移支付及带“紧箍咒”工资统发导致乡镇财政空壳化与“悬浮化”`
     - **Replacement**：`后续税费改革伴随“以县为主”事权上收与重算基数留用逾八成转移支付（含以工资统发回流与“半专项紧箍咒”化）导致乡镇财政空壳化与“悬浮化”`
  5. **`CON-central-local-relations.md:34`**：
     - **Target**：`一统考核压力与“以县为主”转移支付截留制造基层共谋、负债与悬浮化`
     - **Replacement**：`一统考核压力与“以县为主”转移支付县级留用/统发制造基层共谋、负债与悬浮化`
  6. **`POL-tax-sharing-reform-1994.md:25`**：
     - **Target**：`却伴随“以县为主”截留逾八成转移支付及带“紧箍咒”工资统发`
     - **Replacement**：`却伴随“以县为主”事权上收、县级留用逾八成转移支付并以“紧箍咒”工资统发回流`
  7. **`POL-tax-sharing-reform-1994.md:32`**：
     - **Target**：`财权上收与事权下沉深刻改写地方逐利逻辑，诱发县级截留与土地金融竞赛`
     - **Replacement**：`财权上收与事权失衡深刻改写地方逐利逻辑，诱发县乡转移支付紧缩与土地金融竞赛`
  8. **`CON-fiscal-taxation-system.md:26`**：
     - **Target**：`税费改革后伴随“以县为主”截留与工资统发“紧箍咒”，中西部乡镇沦为“有财无政”的空壳财政`
     - **Replacement**：`税费改革后伴随“以县为主”事权上收与工资统发“紧箍咒”，中西部乡镇沦为“有财无政”的空壳财政`
  9. **`CON-grassroots-governance.md:24`**：
     - **Target**：`配套“以县为主”教育与工资统发使县级留存逾八成转移支付，乡镇预算沦为带隐性约束的“吃饭财政”（有财无政）`
     - **Replacement**：`配套“以县为主”教育上收与重算支出标准使县级留用逾八成转移支付（部分再经工资统发与公用经费基数回流），乡镇预算沦为带隐性约束的“吃饭财政”（有财无政）`
  10. **`DEB-central-local-governance-paradox.md:21`**：
      - **Target**：`税费改革后转移支付县级截留致乡镇财政“空壳化”与基层政权“悬浮”`
      - **Replacement**：`税费改革后“以县为主”事权上收与工资统发重塑县乡财力，致乡镇财政“空壳化”与基层政权“悬浮”`
  11. **`glossary/CONCEPT_GENEALOGY_INDEX.md:87`**：
      - **Target**：`1994 分税制“收入集权、支出分权”叠加税费改革、工资统发与转移支付县级截留`
      - **Replacement**：`1994 分税制“收入集权、支出分权”叠加税费改革、“以县为主”留用及带“紧箍咒”工资统发`

### P1-3：`EVT-2008`、`L1` 与 `events_ledger.jsonl` 将周雪光匿名田野分析个案（`Y市`/`某市`）直接升格为通用一级历史事件而未作方法论界定

- **Exact Paths**：
  - `cards/events/EVT-2008-environmental-midterm-collusion.md:4, 19, 41`
  - `timeline/L1_milestones/L1_state_evolution_backbone.md:31`
  - `timeline/events_ledger.jsonl:31`
- **核验依据**：`sources/monographs/zhou_xueguang_2017_institutional_logic/ch01_section.md:64, 107` 与 `ch02_section.md:70, 158` 明确交代“北方某省的一个市环保局（Y市）”“12个下属县局”“CL县”系经过**技术匿名化处理的研究个案**，并非可与《1994 分税制》《2006 废止农业税》等同列编年的实名公共史实；唯“2008 年‘十一五’环保减排中期考核及首次将环保业绩纳入地方政府政绩”（`ch02_section.md:181`）属全国制度事件。
- **Target → Replacement**：
  1. **`EVT-2008-environmental-midterm-collusion.md:4, 19, 41`**：
     - **Target (`:4`)**：`title: 2008 年某市环保“十一五”中期考核与地方共谋/拼凑应对周期`
     - **Replacement (`:4`)**：`title: 2008 年环保“十一五”中期考核纳入政绩与地方共谋分析个案`
     - **Target (`:19`)**：`2006–2010年“十一五”环保减排计划期间，2008年中期考核把COD与SO₂指标正式纳入县级政绩并叠加环保部/省厅突击抽查；北方某市环保局与12县局由此形成动态“控制权转换—上下共谋—拼凑应对”完整周期（周雪光2017）。`
     - **Replacement (`:19`)**：`2008年“十一五”环保中期考核首次将COD与SO₂减排正式纳入地方政府政绩；周雪光（2017）据此跟踪匿名“北方Y市”环保局与12县局（分析性个案），揭示一统体制下控制权转换、上下共谋与拼凑应对周期。`
     - **Target (`:41`)**：`- 已入库精读锚点：周雪光（2017）\`sources/monographs/zhou_xueguang_2017_institutional_logic/ch01_section.md#L63-L102, #L257-L318\`（第3、5章）、\`ch02_section.md#L65-L95, #L155-L209\`（第6、7章）。`
     - **Replacement (`:41`)**：`- 方法论界定：本卡以 2008 年全国“十一五”环保减排中期考核纳入地方政绩为制度节点，所涉“Y市/某市”“CL/CM/CK县”均为周雪光团队经技术匿名化处理的参与观察分析个案（\`ch01_section.md#L107\`），不可误作实名地方志史实。\n- 已入库精读锚点：周雪光（2017）\`sources/monographs/zhou_xueguang_2017_institutional_logic/ch01_section.md#L63-L102, #L257-L318\`（第3、5章）、\`ch02_section.md#L65-L95, #L155-L209\`（第6、7章）。`
  2. **`timeline/L1_milestones/L1_state_evolution_backbone.md:31`**：
     - **Target**：`| \`2008\` | \`E05\` | **某市环保“十一五”中期考核与地方共谋/拼凑应对周期**：减排考核纳入政绩并收紧验收，揭示一统体制下控制权动态切换与上下共谋、拼凑过关机制（周雪光 2017）。 | \`EVT-2008-environmental-midterm-collusion\`, \`CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns\` |`
     - **Replacement**：`| \`2008\` | \`E05\` | **环保“十一五”中期考核纳入地方政绩（附匿名 Y 市共谋分析个案）**：减排指标首次纳入地方政府政绩并收紧验收，周雪光（2017）基于匿名北方“Y市”田野个案揭示控制权动态切换与共谋机制。 | \`EVT-2008-environmental-midterm-collusion\`, \`CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns\` |`
  3. **`timeline/events_ledger.jsonl:31`**：
     - **Target**：`"title": "某市环保“十一五”中期考核与地方政府间共谋/拼凑应对周期", "summary": "2008年环保减排中期考核纳入政绩并收紧抽查，北方某市环保局与12县局在行政发包、高度关联与松散关联间动态切换，通过重排绩效与数据调适保全员过关（周雪光2017）。"`
     - **Replacement**：`"title": "2008年环保“十一五”中期考核纳入政绩（附匿名Y市共谋个案）", "summary": "2008年环保减排中期考核首次纳入地方政绩并收紧验收；周雪光（2017）以匿名“北方Y市”环保局与12县局作为分析性个案，揭示控制权动态切换、重排绩效与上下共谋过关机制。"`

### P1-4：`CON-sovereignty-and-interstate-system` 与 `DEB-sovereignty-empire-and-postcolonial-state` 遗漏克拉斯纳“有组织的虚伪”之建构主义与英国学派构成性规范批判

- **Exact Paths**：
  - `cards/concepts/CON-sovereignty-and-interstate-system.md:40-43`
  - `historiography/debates/DEB-sovereignty-empire-and-postcolonial-state.md:20-22`
- **核验依据**：`sources/monographs/krasner_1999_sovereignty/ch01_001_chapter_1.md:183-192, 306-311` 明确以英国学派（English School）及社会学建构主义（主张主权规范构成国家行为体身份、深层生成语法与“适当性逻辑”）为主要论战对手；而当前两份卡片在整合 `CLM-krasner-1999-*` 后，争鸣谱系中仅列了现实主义制度派（克拉斯纳）、历史比较/世界体系派（许田波/沃勒斯坦）及反殖法权辩护派，完全缺席建构主义“构成性规范（constitutive norms）”对立视角。
- **Target → Replacement**：
  1. **`CON-sovereignty-and-interstate-system.md:43`（在其后追加一行）**：
     - **Target**：`  - **[反殖与多边法权辩护派]**：提醒即使国际法主权常遭强权践踏，主权平等规范仍是中小后殖民国家抵御直接殖民兼并的重要法理盾牌。`
     - **Replacement**：`  - **[反殖与多边法权辩护派]**：提醒即使国际法主权常遭强权践踏，主权平等规范仍是中小后殖民国家抵御直接殖民兼并的重要法理盾牌。\n  - **[建构主义与英国学派构成性规范论 / 温特、鲁吉、布尔]**：反驳克拉斯纳将主权简化为可被统治者工具性绕开的外在规则，指出主权承认本身先在地“构成”了合法国家行为体身份、外交正当性语法与长期内化约束，规范并非单向被结果逻辑碾压的虚伪饰物。`
  2. **`DEB-sovereignty-empire-and-postcolonial-state.md:20`**：
     - **Target**：`| 帝国比较史与主权去神话派 | 伯班克 & 库珀 (2010)、克拉斯纳 (1999) \`SCH-burbank-jane-cooper-frederick\`, \`SCH-krasner-stephen\` | 帝国不是民族国家落后的前身，而是靠“差异统治”与边疆代理维持超大规模整合的常态政治体；现代主权则是强国随时突破不干涉原则的“有组织的伪善” | \`CLM-krasner-1999-four-meanings-of-sovereignty\`, \`CLM-krasner-1999-organized-hypocrisy\`（伯班克 & 库珀 \`W-044\` 待入库） | 过度解构法理主权可能低估反殖独立主权法权对限制赤裸直接吞并的真实屏障作用 |`
     - **Replacement**：`| 帝国比较史与主权去神话派 | 伯班克 & 库珀 (2010)、克拉斯纳 (1999) \`SCH-burbank-jane-cooper-frederick\`, \`SCH-krasner-stephen\` | 帝国不是民族国家落后的前身，而是靠“差异统治”与边疆代理维持超大规模整合的常态政治体；现代主权则是强国随时突破不干涉原则的“有组织的伪善” | \`CLM-krasner-1999-four-meanings-of-sovereignty\`, \`CLM-krasner-1999-organized-hypocrisy\`（伯班克 & 库珀 \`W-044\` 待入库） | 过度解构法理主权既可能低估反殖独立主权的屏障作用，也遭建构主义与英国学派批评忽视主权作为“构成性规范”对行为体身份与合法性语法的先在塑形力 |`

---

## 三、P2 级轻度改进清单

1. **P2-1（错别字）**：`historiography/claims/CLM-ang-2020-unbundled-corruption-access-money.md:25` `"如杨州、南京季建业案"` → 应改 `"如扬州、南京季建业案"`（原文 `ch37:72` 为 `Yangzhou`）。
2. **P2-2（外部补日历未注出处）**：`cards/events/EVT-1799-britain-pitt-income-tax.md:10` `end_ns: "1816-03-18"` 虽符合英国下院 1816 年 3 月 18 日投票废除所得税之史实，但所引 `tilly_1990/ch06#L328` 仅纪年 `1816`，建议于 `[T3]` 注明该精确日期系据英国议会史料补标。
3. **P2-3（约数年与寓言定性）**：`cards/events/EVT-1765-prussia-scientific-forestry.md:4, 19` 建议补注“**约** 1765–1800 年（斯科特用作国家简化‘寓言’的演进估算时段，非单一颁令日）”，与 `scott_1998/ch09#L20-24, #L101`（`"about 1765 to 1800"` / `"A Parable"`）严丝合缝。
4. **P2-4（模态用词微瑕）**：`cards/concepts/CON-sovereignty-and-interstate-system.md:25` `"炮舰强加如 1878 柏林条约/1901 普拉特修正案"` → 1878 柏林条约系列强以国际承认作筹码的强加，建议改为 `"强加（如 1878 柏林条约以承认换少数族裔条款、1901 普拉特修正案）"`。
5. **P2-5（旧事件卡 `[T3]` 索引滞后）**：`cards/events/EVT-1648-westphalia-fiscal-military-shift.md:42`（本轮未修改的旧卡）仍写 `待入库精读：Tilly (1990) W-001`，建议后续波次顺手改为已精读并关联 `CLM-krasner-1999-four-meanings-of-sovereignty`。

---

## 四、明确核查为 `0 缺陷` 之全维度清单

1. **未精读 8 册专著状态诚实性全扫**（`anderson_1991_imagined_communities`, `bourdieu_2014_on_the_state`, `easter_2012_capital_coercion_postcommunist`, `esping_andersen_1990_three_worlds`, `geddes_2018_how_dictatorships_work`, `jessop_2016_the_state`, `svolik_2012_authoritarian_rule`, `zhou_lian_2017_local_governments`）：全库 `cards/`、`historiography/`、`timeline/`、`glossary/` 检索核验 **0 缺陷**；所有对应条目均诚实标为 `待入库精读` / `原书已规整待精读`，未见任何“已精读/已入库精读”误标。
2. **3 张新建学者卡**：`SCH-jessop-bob.md`、`SCH-svolik-milan.md`、`SCH-easter-gerald.md` 全读核验 **0 缺陷**（`[T1]` 长度、`updated_at`、分析机制及未精读诚实边界均合规）。
3. **16 张其余新建 `CLM-*.md` 原文及数值/行号逐一核查**：
   - `CLM-scott-1998-legibility-and-cadastral-mapping.md`：**0 缺陷**
   - `CLM-scott-1998-high-modernism-and-metis.md`：**0 缺陷**
   - `CLM-hui-2005-self-strengthening-vs-balancing.md`：**0 缺陷**
   - `CLM-hui-2005-state-formation-divergence.md`：**0 缺陷**
   - `CLM-zhou-xueguang-2017-empire-logic-and-effective-governance.md`：**0 缺陷**
   - `CLM-zhou-xueguang-2017-bureaucratic-collusion-and-campaigns.md`：**0 缺陷**
   - `CLM-tilly-1990-coercion-capital-paths.md`：**0 缺陷**
   - `CLM-tilly-1990-war-extraction-bargaining.md`：**0 缺陷**
   - `CLM-zhou-feizhou-2012-tax-sharing-and-suspension.md`：**0 缺陷**
   - `CLM-zhou-feizhou-2012-land-finance-and-trinity.md`：**0 缺陷**
   - `CLM-lipsky-1980-discretion-and-policy-making.md`：**0 缺陷**
   - `CLM-lipsky-1980-rationing-and-client-processing.md`：**0 缺陷**
   - `CLM-skocpol-1979-state-autonomy-and-breakdown.md`：**0 缺陷**
   - `CLM-skocpol-1979-revolutionary-state-building.md`：**0 缺陷**
   - `CLM-krasner-1999-four-meanings-of-sovereignty.md`：**0 缺陷**
   - `CLM-krasner-1999-organized-hypocrisy.md`：**0 缺陷**
4. **其余新建事件卡**：`EVT-1494-italian-wars-state-system.md`、`EVT-1667-britain-public-credit.md`、`EVT-1849-11-21-claveria-surname-decree.md` **0 缺陷**（`EVT-1765`、`EVT-1799` 无 P0/P1，仅见上列 P2 提示）。
5. **其余更新实体/理论卡（12 张）与争鸣卡（5 篇）及工程门禁**：
   - `CON-state-formation.md`、`CON-state-breakdown-and-collapse.md`、`CON-land-regime-and-resource-rent.md`、`CON-citizenship-hukou-and-demography.md`、`CON-modern-state.md`、`CON-revolution-and-state-reconstruction.md`、`CON-street-level-bureaucracy.md`、`THE-bellicist-state-formation.md`、`THE-state-autonomy-and-capacity.md`、`THE-administrative-subcontracting-and-collusion.md`、`THE-infrastructural-vs-despotic-power.md`、`THE-lipsky-street-level-bureaucracy.md`：**0 缺陷**（含 Tilly/Hui 反单一决定论边界及周雪光 vs 周黎安理论边界区分清晰）。
   - `DEB-corporatism-corruption-and-technocracy.md`、`DEB-fiscal-extraction-state-capacity.md`、`DEB-grassroots-state-penetration-vs-autonomy.md`、`DEB-state-collapse-revolution-and-reconstruction.md`、`DEB-state-formation-war-vs-class.md`：**0 缺陷**。
   - 全库 114 张卡 `[T1] ≤ 150` 非空白字符核验、34 个改动文件 `updated_at: "2026-12-10"`、`timeline/events_ledger.jsonl` 与 `graph/edges.jsonl` 外键引用及 `benchmarks/run_benchmarks.py check-health`：**0 缺陷**。
