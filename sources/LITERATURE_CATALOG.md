# 国家研究知识库：已入库文献总目 (`LITERATURE_CATALOG.md`)

> 本目录登记已入库 `sources/`（含 `sources/primary/`、`sources/monographs/`、`sources/articles/`、`sources/fieldwork/` 与 `sources/web-archive/`）的原始文献、专著与论文清单。
>
> **精读约定**：`close-reader` 须按各文献目录下 `toc.md` 连续顺读整章，严禁使用 `grep`/`shell` 跳读，并严格遵守 `needs_ocr: true` 隔离原则。统计更新至 `2026-12-15`：**已拆解可精读专著 161 册、论文/参考汇编 5 篇、公共原典归档 3 篇、纯扫描隔离待 OCR 专著 9 册**。

---

## 一、开放公共领域原典与基础文献归档 (`sources/web-archive/` & `sources/articles/`)

| Slug | 文献题名 | 类别 / 信源级 | `needs_ocr` | 归档路径与用途 |
| :--- | :--- | :---: | :---: | :--- |
| `engels_1884_origin_of_the_state_ch09` | *The Origin of the Family, Private Property and the State* — Ch. IX: Barbarism and Civilization | `web-archive` / `S` | `false` | `sources/web-archive/engels_1884_origin_of_the_state_ch09/`（另有全本 EPUB 入库） |
| `marx_1871_civil_war_in_france_ch05` | *The Civil War in France* — Section III: The Paris Commune | `web-archive` / `S` | `false` | `sources/web-archive/marx_1871_civil_war_in_france_ch05/`（国家集中官僚军事机器形成与“打碎国家机器”原典） |
| `lenin_1917_state_and_revolution_ch01` | *The State and Revolution* — Ch. I: Class Society and the State | `web-archive` / `S` | `false` | `sources/web-archive/lenin_1917_state_and_revolution_ch01/`（另有全本 EPUB 入库） |
| `linz_1990_perils_of_presidentialism` | Linz_1990_Perils_of_Presidentialism.pdf | `articles` / `A` | `false` | `sources/articles/linz_1990_perils_of_presidentialism/` |
| `lipset_rokkan_1967_cleavage_structures` | [Chapter] Cleavage Structures, Party Systems, and Voter Alignments (Lipset, Seymour Martin, Stein Rokkan).pdf | `articles` / `A` | `true` | `sources/articles/lipset_rokkan_1967_cleavage_structures/` |
| `prc_2023_party_state_nomenclature` | prc_2023_party_state_nomenclature_user_compilation.md | `articles` / `B` | `false` | `sources/articles/prc_2023_party_state_nomenclature/` |
| `xu_2011_fundamental_institutions_china` | Xu_2011_Fundamental_Institutions_Chinas_Reforms.pdf | `articles` / `A` | `false` | `sources/articles/xu_2011_fundamental_institutions_china/` |
| `zhou_1993_unorganized_interests` | Zhou_1993_Unorganized_Interests_Collective_Action.pdf | `articles` / `A` | `false` | `sources/articles/zhou_1993_unorganized_interests/` |

---

## 二、已入库拆解之可精读专著清单（共 161 册，`needs_ocr: false`）

> 均经 `extract_book.py` 规整并确认 `needs_ocr: false`，统一纳入 `sources/inbox_inventory.jsonl` 登记追踪；章节正文按 `.gitignore` 规则仅存本地工作区，目录索引 `toc.md` 与 `manifest.yaml` 纳入 Git 追踪。

| Slug | 著者与题名 | 章节数 | 字符数 | `needs_ocr` | 核心主题映射 |
| :--- | :--- | :---: | ---: | :---: | :--- |
| `acemoglu_robinson_2005_economic_origins` | Acemoglu_Robinson_2005_Economic_Origins | 14 | 1,168,019 | `false` | 已精读入库（`RN-acemoglu-robinson-2005-economic-origins`：《专制与民主的经济起源》（*Economic Origins of Dictator） |
| `acemoglu_robinson_2012_why_nations_fail` | Acemoglu_Robinson_2012_Why_Nations_Fail | 39 | 1,086,304 | `false` | 已精读入库（`RN-acemoglu-robinson-2012-why-nations-fail`：《国家为什么会失败》（*Why Nations Fail: The Origins ） |
| `acemoglu_robinson_2019_narrow_corridor` | Acemoglu_Robinson_2019_Narrow_Corridor | 29 | 1,470,199 | `false` | 已精读入库（`RN-acemoglu-robinson-2019-narrow-corridor`：《窄廊：国家、社会与自由的命运》（*The Narrow Corridor: Sta） |
| `agamben_2005_state_of_exception` | Agamben_2005_State_of_Exception | 11 | 235,978 | `false` | 已精读入库（`RN-agamben-2005-state-of-exception`：乔治·阿甘本《例外状态》（2005）） |
| `althusser_2014_reproduction_capitalism` | Althusser_2014_On_Reproduction_of_Capitalism | 23 | 798,957 | `false` | 已精读入库（`RN-althusser-2014-reproduction-capitalism`：路易·阿尔都塞《论资本主义的再生产：意识形态与意识形态国家机器》（2014 英译完整） |
| `anderson_1974_lineages_absolutist_state` | Anderson_1974_Lineages_Absolutist_State | 23 | 1,393,189 | `false` | 已精读入库（`RN-anderson-1974-lineages-of-the-absolutist-state`：佩里·安德森（Perry Anderson）*Lineages of the Abs） |
| `anderson_1991_imagined_communities` | Benedict Anderson, *Imagined Communities* (1991/2006) | 23 | 579,640 | `false` | 印刷资本主义、官方民族主义与人口普查/地图/博物馆 |
| `ang_2016_how_china_escaped` | Yuen Yuen Ang, *How China Escaped the Poverty Trap* (2016) | 20 | 814,918 | `false` | 协同演化发展、定向即兴发挥与改革期地方试错机制 |
| `ang_2020_chinas_gilded_age` | Yuen Yuen Ang, *China's Gilded Age* (2020) | 128 | 559,959 | `false` | 腐败四分（*access money*）、官僚分利与增长悖论 |
| `arendt_1951_origins_totalitarianism_zh` | Arendt_1951_Origins_of_Totalitarianism_zh | 24 | 449,174 | `false` | 已精读入库（`RN-arendt-1951-origins-of-totalitarianism`：汉娜·阿伦特《极权主义的起源》（1951/1958）） |
| `bates_1981_markets_states_africa` | Bates_1981_Markets_and_States_Africa | 21 | 391,268 | `false` | 已精读入库（`RN-bates-1981-markets-states-africa`：罗伯特·贝茨（Robert H. Bates）《热带非洲的市场与国家》（1981 /） |
| `bates_2017_development_dilemma` | The Development Dilemma Security, Prosperity, and a Return to History (Robert H. Bates) | 18 | 365,335 | `false` | 已规整拆解待精读（`The Development Dilemma Security, Prosperity,`） |
| `berman_1983_law_and_revolution` | Berman_1983_Law_and_Revolution | 27 | 1,922,045 | `false` | 已精读入库（`RN-berman-1983-law-and-revolution`：哈罗德·伯尔曼《法律与革命：西方法律传统的形成》（1983）） |
| `bernstein_lu_2003_taxation_without_representation` | Bernstein_Lu_2003_Taxation_Without_Representation_Rural_China | 19 | 779,679 | `false` | 已精读入库（`RN-bernstein-lu-2003-taxation-without-representation`：Thomas P. Bernstein & Xiaobo Lü《当代中国农村的无代表） |
| `bourdieu_2014_on_the_state` | Pierre Bourdieu, *On the State* (2014) | 24 | 1,381,104 | `false` | 国家作为合法物理与象征暴力垄断者及官方分类权 |
| `buchanan_tullock_1962_calculus_of_consent` | The Calculus of Consent (Gordon Tullock, James M. Buchanan) | 20 | 842,965 | `false` | 已规整拆解待精读（`The Calculus of Consent (Gordon Tullock, Jame`） |
| `burbank_cooper_2010_empires_world_history` | Burbank_Cooper_2010_Empires_in_World_History | 20 | 1,405,057 | `false` | 已精读入库（`RN-burbank-cooper-2010-empires-world-history`：Jane Burbank & Frederick Cooper, *Empires ） |
| `dahl_1971_polyarchy` | Dahl_1971_Polyarchy | 19 | 488,279 | `false` | 已精读入库（`RN-dahl-1971-polyarchy`：全书Robert A. Dahl, *Polyarchy: Participatio） |
| `darwin_2007_after_tamerlane` | Darwin_2007_After_Tamerlane | 30 | 1,264,420 | `false` | 已精读入库（`RN-darwin-2007-after-tamerlane`：John Darwin, *After Tamerlane: The Global ） |
| `dickson_2021_party_and_people` | Bruce J. Dickson, *The Party and the People: Chinese Politics in the 21st Century* (2021) | 16 | 743,102 | `false` | 21 世纪党国社会契约、协商适应与控制边界 |
| `downs_1957_economic_theory_democracy` | Downs_1957_Economic_Theory_of_Democracy | 24 | 677,699 | `false` | 已精读入库（`RN-downs-1957-economic-theory-democracy`：全书Anthony Downs, *An Economic Theory of De） |
| `duverger_1954_political_parties` | Political Parties Their Organization and Activity in the Modern State (Maurice Duverger) | 20 | 1,221,954 | `false` | 已规整拆解待精读（`Political Parties Their Organization and Acti`） |
| `easter_2012_capital_coercion_postcommunist` | Gerald M. Easter, *Capital, Coercion, and Postcommunist States* (2012) | 14 | 679,052 | `false` | 后共产主义转型国家税制重构与强制征税 |
| `engels_1884_origin_family_state` | Engels_1884_Origin_of_Family_Private_Property_State | 29 | 525,186 | `false` | 已精读入库（`RN-engels-1884-origin-family-state`：弗里德里希·恩格斯《家庭、私有制和国家的起源》（1884 / 1891 第四版 / ） |
| `ertman_1997_birth_of_leviathan` | Birth of the Leviathan Building States and Regimes in Medieval and Early Modern Europe (Thomas Ertman) | 16 | 1,100,141 | `false` | 已精读入库（`RN-ertman-1997-birth-of-leviathan`：托马斯·厄特曼《利维坦的诞生：中世纪与近代早期欧洲的国家与政体建构》（1997）） |
| `esping_andersen_1990_three_worlds` | Gøsta Esping-Andersen, *The Three Worlds of Welfare Capitalism* (1990) | 17 | 625,720 | `false` | 福利国家去商品化、社会分层与三大福利体制 |
| `evans_1995_embedded_autonomy` | Evans_1995_Embedded_Autonomy | 19 | 918,567 | `false` | 已精读入库（`RN-evans-1995-embedded-autonomy`：《嵌入性自主：国家与产业转型》（1995）全书精读笔记） |
| `evans_skocpol_1985_bringing_state_back_in` | Evans_Skocpol_1985_Bringing_the_State_Back_In | 17 | 1,209,844 | `false` | 已精读入库（`RN-evans-skocpol-1985-bringing-state-back-in`：全书《把国家带回来》（Evans, Rueschemeyer & Skocpol e） |
| `feaver_2003_armed_servants` | Feaver_2003_Armed_Servants | 18 | 964,304 | `false` | 已精读入库（`RN-feaver-2003-armed-servants`：全书Peter D. Feaver, *Armed Servants* (2003)） |
| `federalist_1788_papers` | Hamilton_Madison_Jay_1788_Federalist_Papers | 96 | 1,278,621 | `false` | 已精读入库（`RN-federalist-1788-papers`：全书Hamilton, Madison & Jay *The Federalist ） |
| `foucault_1975_discipline_and_punish` | Foucault_1975_Discipline_and_Punish | 18 | 792,615 | `false` | 已精读入库（`RN-foucault-1975-discipline-and-punish`：Michel Foucault, *Discipline and Punish: T） |
| `foucault_2007_security_territory_population` | Foucault_2007_Security_Territory_Population | 19 | 1,237,487 | `false` | 已精读入库（`RN-foucault-2007-security-territory-population`：Michel Foucault, *Security, Territory, Pop） |
| `foucault_2008_birth_of_biopolitics` | Foucault_2008_Birth_of_Biopolitics | 8 | 932,690 | `false` | 已精读入库（`RN-foucault-2008-birth-of-biopolitics`：Michel Foucault, *The Birth of Biopolitics） |
| `fukuyama_2011_origins_political_order` | Fukuyama_2011_Origins_of_Political_Order | 24 | 1,458,616 | `false` | 已精读入库（`RN-fukuyama-2011-origins-political-order`：福山《政治秩序的起源：从前人类时代到法国大革命》（2011）） |
| `fukuyama_2014_political_order_decay` | Fukuyama_2014_Political_Order_Political_Decay | 49 | 1,542,124 | `false` | 已精读入库（`RN-fukuyama-2014-political-order-decay`：福山《政治秩序与政治衰败：从工业革命到民主全球化》（2014）） |
| `gallagher_2017_authoritarian_legality` | Gallagher_2017_Authoritarian_Legality_China | 17 | 699,740 | `false` | 已精读入库（`RN-gallagher-2017-authoritarian-legality`：*Authoritarian Legality in China: Law, Wor） |
| `geddes_2018_how_dictatorships_work` | Geddes, Wright & Frantz, *How Dictatorships Work* (2018) | 12 | 715,015 | `false` | 独裁政体类型学、个人化与崩溃机制 |
| `gellner_1983_nations_nationalism` | Gellner_1983_Nations_and_Nationalism | 41 | 464,380 | `false` | 已精读入库（`RN-gellner-1983-nations-and-nationalism`：Ernest Gellner, *Nations and Nationalism* ） |
| `ginsburg_moustafa_2008_rule_by_law` | Tom Ginsburg & Tamir Moustafa (eds.), *Rule by Law* (2008) | 22 | 1,048,499 | `false` | 威权政体中法院的多重功能与以法治国比较政治 |
| `godley_lavoie_2007_monetary_economics` | Godley_Lavoie_2007_Monetary_Economics | 25 | 1,259,604 | `false` | 已精读入库（`RN-godley-lavoie-2007-monetary-economics`：Wynne Godley & Marc Lavoie (2007) *Monetar） |
| `gramsci_1971_prison_notebooks` | Gramsci_1971_Prison_Notebooks | 43 | 1,721,787 | `false` | 已精读入库（`RN-gramsci-1971-prison-notebooks`：安东尼奥·葛兰西《狱中札记选编》（1929–1935 / 1971）） |
| `greitens_2016_dictators_secret_police` | Greitens_2016_Dictators_Secret_Police | 27 | 910,961 | `false` | 已精读入库（`RN-greitens-2016-dictators-secret-police`：Sheena Chestnut Greitens (2016)《独裁者与他们的秘密警） |
| `habermas_1962_public_sphere` | Habermas_1962_Structural_Transformation_Public_Sphere | 33 | 754,902 | `false` | 已精读入库（`RN-habermas-1962-public-sphere`：Jürgen Habermas, *The Structural Transform） |
| `habermas_1973_legitimation_crisis` | Legitimation Crisis (Jurgen Habermas) | 11 | 441,176 | `false` | 已规整拆解待精读（`Legitimation Crisis (Jurgen Habermas).pdf`） |
| `hall_soskice_2001_varieties_capitalism` | Hall_Soskice_2001_Varieties_of_Capitalism | 9 | 262,222 | `false` | 已精读入库（`RN-hall-soskice-2001-varieties-of-capitalism`：Peter A. Hall & David Soskice (eds., 2001)） |
| `heilmann_perry_2011_maos_invisible_hand` | Sebastian Heilmann & Elizabeth J. Perry (eds.), *Mao's Invisible Hand* (Harvard, 2011) | 17 | 915,836 | `false` | 游击式政策风格、“由点到面”分级试点与适应性治理 |
| `herbst_2000_states_power_africa` | Herbst_2000_States_and_Power_in_Africa | 19 | 696,498 | `false` | 已精读入库（`RN-herbst-2000-states-and-power-in-africa`：杰弗里·赫伯斯特《非洲的国家与权力：权威与控制的比较经验》（2000）） |
| `hirschman_1970_exit_voice_loyalty` | Hirschman_1970_Exit_Voice_Loyalty | 19 | 322,070 | `false` | 已精读入库（`RN-hirschman-1970-exit-voice-loyalty`：《退出、呼吁与忠诚：对企业、组织和国家衰退的回应》精读笔记） |
| `hobbes_1651_leviathan` | Hobbes_1651_Leviathan | 52 | 1,206,902 | `false` | 已精读入库（`RN-hobbes-1651-leviathan`：全文Thomas Hobbes (1651), *Leviathan*） |
| `hobsbawm_1990_nations_nationalism` | Hobsbawm_1990_Nations_and_Nationalism_1780 | 3 | 402,407 | `false` | 已精读入库（`RN-hobsbawm-1990-nations-and-nationalism`：艾瑞克·霍布斯鲍姆（Eric J. Hobsbawm）《1780年以来的民族与民族主） |
| `hui_2005_war_and_state_formation` | Victoria Tin-bor Hui, *War and State Formation in Ancient China and Early Modern Europe* (2005) | 27 | 820,734 | `false` | 先秦自强郡县 vs 欧洲均势分岔 |
| `huntington_1957_soldier_and_state` | Huntington_1957_Soldier_and_State | 10 | 1,289,887 | `false` | 已精读入库（`RN-huntington-1957-soldier-and-state`：Samuel P. Huntington《军人与国家：文武关系的理论与政治》（*Th） |
| `huntington_1968_political_order` | Huntington_1968_Political_Order_Changing_Societies | 4 | 429,670 | `false` | 已精读入库（`RN-huntington-1968-political-order`：塞缪尔·P. 亨廷顿《变化社会中的政治秩序》（*Political Order in） |
| `huntington_1968_political_order_zh` | Huntington_1968_Political_Order_ZH | 14 | 396,734 | `false` | 已精读入库（`RN-huntington-1968-political-order`：塞缪尔·P. 亨廷顿《变化社会中的政治秩序》（*Political Order in） |
| `jessop_1990_state_theory` | Jessop_1990_State_Theory | 30 | 1,163,111 | `false` | 已精读入库（`RN-jessop-1990-state-theory`：Bob Jessop, *State Theory: Putting the Cap） |
| `jessop_2016_the_state` | Bob Jessop, *The State: Past, Present, Future* (2016) | 78 | 762,472 | `false` | 策略—关系进路（SRA）、国家与社会关系悖论 |
| `johnson_1982_miti_japanese_miracle` | Johnson_1982_MITI_Japanese_Miracle | 16 | 1,037,241 | `false` | 已精读入库（`RN-johnson-1982-miti-japanese-miracle`：《通产省与日本奇迹：产业政策的成长（1925–1975）》（1982）全书精读笔记） |
| `kantorowicz_1957_kings_two_bodies` | Kantorowicz_1957_Kings_Two_Bodies | 24 | 1,728,769 | `false` | 已精读入库（`RN-kantorowicz-1957-kings-two-bodies`：《国王的两个身体：中世纪政治神学研究》精读札记） |
| `katzenstein_1985_small_states_world_markets` | Small States in World Markets Industrial Policy in Europe (Peter J. Katzenstein) | 17 | 740,433 | `false` | 已规整拆解待精读（`Small States in World Markets Industrial Poli`） |
| `kornai_1992_socialist_system` | Kornai_1992_The_Socialist_System | 34 | 1,650,067 | `false` | 已精读入库（`RN-kornai-1992-socialist-system`：《社会主义体制：共产主义的政治经济学》（1992）精读札记） |
| `krasner_1999_sovereignty` | Stephen D. Krasner, *Sovereignty: Organized Hypocrisy* (1999) | 10 | 745,426 | `false` | 主权四维拆解与“有组织的伪善” |
| `kuran_1997_private_truths_public_lies` | Kuran_1997_Private_Truths_Public_Lies | 25 | 951,708 | `false` | 已精读入库（`RN-kuran-1997-private-truths-public-lies`：帖木儿·库兰《私人真理，公开谎言：偏好伪装的社会后果》（1997）） |
| `landry_2008_decentralized_authoritarianism` | Pierre F. Landry, *Decentralized Authoritarianism in China* (2008) | 21 | 646,981 | `false` | 地区分权威权制、党管干部控制地方精英实证 |
| `lee_2007_against_the_law` | Ching Kwan Lee, *Against the Law: Labor Protests in China's Rustbelt and Sunbelt* (2007) | 19 | 877,957 | `false` | 去中心化法制威权主义、东北铁锈带 vs 珠三角生产政体 |
| `lenin_1917_state_and_revolution` | Lenin_1917_State_and_Revolution | 8 | 232,352 | `false` | 已精读入库（`RN-lenin-1917-state-and-revolution-ch01`：列宁《国家与革命》第一章：阶级社会与国家（1917）） |
| `levi_1988_rule_and_revenue` | Of Rule and Revenue (Margaret Levi) | 11 | 658,465 | `false` | 已规整拆解待精读（`Of Rule and Revenue (Margaret Levi).pdf`） |
| `levitsky_way_2010_competitive_authoritarianism` | Levitsky_Way_2010_Competitive_Authoritarianism | 17 | 1,692,346 | `false` | 已精读入库（`RN-levitsky-way-2010-competitive-authoritarianism`：Steven Levitsky & Lucan A. Way, *Competiti） |
| `levitsky_way_2022_revolution_and_dictatorship` | Levitsky_Way_2022_Revolution_and_Dictatorship | 21 | 1,618,541 | `false` | 已精读入库（`RN-levitsky-way-2022-revolution-and-dictatorship`：Steven Levitsky & Lucan A. Way, *Revolutio） |
| `levitsky_ziblatt_2018_how_democracies_die` | Levitsky_Ziblatt_2018_How_Democracies_Die | 11 | 402,606 | `false` | 已精读入库（`RN-levitsky-ziblatt-2018-how-democracies-die`：Steven Levitsky & Daniel Ziblatt, *How Dem） |
| `lieberthal_lampton_1992_fragmented_authoritarianism` | Kenneth G. Lieberthal & David M. Lampton (eds.), *Bureaucracy, Politics, and Decision Making in Post-Mao China* (1992) | 16 | 1,061,106 | `false` | “碎片化威权主义”奠基经典、条块讨价还价与“口/系统” |
| `lijphart_2012_patterns_democracy` | Lijphart_2012_Patterns_of_Democracy | 86 | 675,885 | `false` | 已精读入库（`RN-lijphart-2012-patterns-democracy`：Arend Lijphart (2012) *Patterns of Democra） |
| `linz_2000_totalitarian_authoritarian` | Linz_2000_Totalitarian_and_Authoritarian_Regimes | 15 | 932,091 | `false` | 已精读入库（`RN-linz-2000-totalitarian-authoritarian`：Juan J. Linz (2000 [1975])《极权与威权政体》） |
| `lipsky_1980_street_level_bureaucracy` | Michael Lipsky, *Street-Level Bureaucracy* (1980) | 12 | 714,612 | `false` | 街头官僚自由裁量权、资源匮乏与分类筛选 |
| `locke_1689_two_treatises` | Locke_1689_Two_Treatises_of_Government | 56 | 1,216,495 | `false` | 已精读入库（`RN-locke-1689-two-treatises`：约翰·洛克《政府论（下篇）》（1689 / 1988 剑桥拉丝莱特版）） |
| `machiavelli_1531_discourses_livy` | Machiavelli_1531_Discourses_on_Livy | 25 | 1,063,449 | `false` | 已精读入库（`RN-machiavelli-1531-discourses-on-livy`：Niccolò Machiavelli, *Discourses on Livy* ） |
| `machiavelli_1532_the_prince` | Machiavelli_1532_The_Prince | 34 | 200,809 | `false` | 已精读入库（`RN-machiavelli-1532-the-prince`：Niccolò Machiavelli, *The Prince* (1532 [c） |
| `mamdani_1996_citizen_and_subject` | Mamdani_1996_Citizen_and_Subject | 17 | 1,018,669 | `false` | 已精读入库（`RN-mamdani-1996-citizen-and-subject`：Mahmood Mamdani, *Citizen and Subject: Con） |
| `mann_1986_sources_of_social_power_v1` | Mann_1986_Sources_of_Social_Power_Vol1 | 23 | 1,693,661 | `false` | 已精读入库（`RN-mann-1986-sources-of-social-power-v1`：《社会权力的来源（第一卷）：从起源到公元1760年的权力史》精读笔记） |
| `mann_1993_sources_of_social_power_v2` | Mann_1993_Sources_of_Social_Power_Vol2 | 32 | 2,306,844 | `false` | 已精读入库（`RN-mann-1993-sources-of-social-power-v2`：Michael Mann, *The Sources of Social Power） |
| `mann_2012_sources_of_social_power_v3` | The Sources of Social Power, Volume 3 Global Empires and Revolution, 1890-1945 (Michael Mann) | 23 | 1,646,369 | `false` | 已规整拆解待精读（`The Sources of Social Power, Volume 3 Global `） |
| `marshall_1950_citizenship_social_class` | Marshall_1950_Citizenship_and_Social_Class | 11 | 283,293 | `false` | 已精读入库（`RN-marshall-1950-citizenship-and-social-class`：T. H. Marshall (1950) & Tom Bottomore (199） |
| `martin_2009_new_fiscal_sociology` | Martin_2009_New_Fiscal_Sociology | 23 | 1,018,415 | `false` | 已精读入库（`RN-martin-2009-new-fiscal-sociology`：《新财政社会学：比较与历史视野下的税收》精读札记） |
| `marx_1852_eighteenth_brumaire` | Marx_1852_Eighteenth_Brumaire | 11 | 268,760 | `false` | 已精读入库（`RN-marx-1852-eighteenth-brumaire`：Karl Marx, *The Eighteenth Brumaire of Lou） |
| `mertha_2008_chinas_water_warriors` | Andrew C. Mertha, *China's Water Warriors* (Cornell UP, 2008) | 9 | 451,264 | `false` | 碎片化威权主义 2.0：政策企业家与跨部门议程博弈 |
| `migdal_2001_state_in_society` | Migdal_2001_State_in_Society | 22 | 755,213 | `false` | 已精读入库（`RN-migdal-2001-state-in-society`：乔尔·米格代尔《社会中的国家：国家与社会如何相互转化与构成》（*State in S） |
| `miliband_1969_state_capitalist_society` | Miliband_1969_State_in_Capitalist_Society | 12 | 727,660 | `false` | 已精读入库（`RN-miliband-1969-state-capitalist-society`：全书Ralph Miliband, *The State in Capitalist） |
| `mill_1861_representative_government` | Mill_1861_Representative_Government | 20 | 565,852 | `false` | 已精读入库（`RN-mill-1861-representative-government`：John Stuart Mill (1861) *Considerations on） |
| `montesquieu_1748_spirit_of_the_laws` | Montesquieu_1748_Spirit_of_the_Laws | 46 | 1,720,024 | `false` | 已精读入库（`RN-montesquieu-1748-spirit-of-the-laws`：Montesquieu, *The Spirit of the Laws* (174） |
| `moore_1966_social_origins` | Moore_1966_Social_Origins_Dictatorship_Democracy | 18 | 1,303,641 | `false` | 已精读入库（`RN-moore-1966-social-origins`：巴林顿·摩尔《民主和专制的社会起源》（1966）） |
| `muller_2016_what_is_populism` | Muller_2016_What_Is_Populism | 10 | 212,866 | `false` | 已精读入库（`RN-muller-2016-what-is-populism`：Jan-Werner Müller (2016) *What Is Populism） |
| `naughton_tsai_2015_state_capitalism` | Barry Naughton & Kellee S. Tsai (eds.), *State Capitalism, Institutional Adaptation, and the Chinese Miracle* (2015) | 24 | 768,703 | `false` | 国家资本主义分层构型、国资委与党政体制调适 |
| `ng_he_2017_embedded_courts` | Kwai Hang Ng & Xin He, *Embedded Courts: Judicial Decision-Making in China* (2017) | 11 | 781,873 | `false` | 中国基层法院四重嵌入性与行政化审判逻辑 |
| `niskanen_1971_bureaucracy_representative_govt` | Bureaucracy and representative government (Niskanen, William A., 1933-) | 11 | 587,648 | `false` | 已精读入库（`RN-niskanen-1971-bureaucracy-representative-govt`：威廉·尼斯卡宁《官僚制与代议制政府》（1971）） |
| `nordlinger_1981_autonomy_democratic_state` | On the autonomy of the democratic state (Nordlinger, Eric A) | 11 | 551,889 | `false` | 已规整拆解待精读（`On the autonomy of the democratic state (Nord`） |
| `north_1990_institutions` | North_1990_Institutions_Institutional_Change | 7 | 413,941 | `false` | 已精读入库（`RN-north-1990-institutions`：道格拉斯·诺斯《制度、制度变迁与经济绩效》（1990）） |
| `north_wallis_weingast_2009_violence_orders` | North_Wallis_Weingast_2009_Violence_Social_Orders | 15 | 860,026 | `false` | 已精读入库（`RN-north-wallis-weingast-2009-violence-social-orders`：Douglass C. North, John Joseph Wallis & Ba） |
| `obrien_li_2006_rightful_resistance` | Kevin J. O'Brien & Lianjiang Li, *Rightful Resistance in Rural China* (2006) | 20 | 488,569 | `false` | 农村依法抗争、央地缝隙与政策选择性执行 |
| `odonnell_1988_bureaucratic_authoritarianism` | Bureaucratic Authoritarianism Argentina, 1966–1973, in Comparative Perspective (Guillermo A. O’Donnell) | 13 | 947,622 | `false` | 已精读入库（`RN-odonnell-1988-bureaucratic-authoritarianism`：吉列尔莫·奥唐奈《官僚威权主义：比较视野下的阿根廷（1966–1973）》（1988） |
| `oi_1999_rural_china_takes_off` | Jean C. Oi, *Rural China Takes Off* (UC Press, 1999) | 11 | 580,194 | `false` | 地方法团主义、财政包干激励与乡镇工业化动员 |
| `olson_1982_rise_decline_nations` | Olson_1982_Rise_and_Decline_of_Nations | 13 | 660,172 | `false` | 已精读入库（`RN-olson-1982-rise-decline-nations`：《国家的兴衰：经济增长、滞胀与社会僵化》精读札记） |
| `ong_2022_outsourcing_repression` | Lynette H. Ong, *Outsourcing Repression: Everyday State Power in Contemporary China* (2022) | 22 | 652,176 | `false` | 日常镇压外包、非国家强力代理与拆迁维稳控制 |
| `ostrom_1990_governing_commons` | Ostrom_1990_Governing_the_Commons | 13 | 808,689 | `false` | 已精读入库（`RN-ostrom-1990-governing-commons`：Elinor Ostrom (1990), *Governing the Commo） |
| `pierson_1994_dismantling_welfare_state` | Dismantling the welfare state  Reagan, Thatcher, and the politics of retrenchment (Pierson, Paul) | 10 | 675,267 | `false` | 已规整拆解待精读（`Dismantling the welfare state  Reagan, Thatch`） |
| `pierson_2004_politics_in_time` | Politics in Time History, Institutions, and Social Analysis (Paul Pierson) | 9 | 622,624 | `false` | 已规整拆解待精读（`Politics in Time History, Institutions, and S`） |
| `piketty_2020_capital_ideology` | Piketty_2020_Capital_and_Ideology | 32 | 2,812,232 | `false` | 已精读入库（`RN-piketty-2020-capital-and-ideology`：Thomas Piketty (2020) *Capital and Ideolog） |
| `polanyi_1944_great_transformation` | Polanyi_1944_The_Great_Transformation | 88 | 867,154 | `false` | 已精读入库（`RN-polanyi-1944-great-transformation`：Karl Polanyi (1944) *The Great Transformat） |
| `poulantzas_1968_political_power_social_classes` | Poulantzas_1968_Political_Power_Social_Classes | 27 | 923,544 | `false` | 已精读入库（`RN-poulantzas-1968-political-power-social-classes`：Nicos Poulantzas, *Political Power and Soc） |
| `poulantzas_1978_state_power_socialism` | Poulantzas_1978_State_Power_Socialism | 27 | 665,039 | `false` | 已精读入库（`RN-poulantzas-1978-state-power-socialism`：Nicos Poulantzas, *State, Power, Socialism） |
| `przeworski_1985_capitalism_social_democracy` | Capitalism and Social Democracy (Studies in Marxism and Social Theory) (Adam Przeworski) | 285 | 1,521,506 | `false` | 已规整拆解待精读（`Capitalism and Social Democracy (Studies in M`） |
| `putnam_1993_making_democracy_work` | Making Democracy Work Civic Traditions in Modern Italy (Robert D. Putnam, Robert Leonardi etc.) | 11 | 642,044 | `false` | 已规整拆解待精读（`Making Democracy Work Civic Traditions in Mod`） |
| `rawls_1993_political_liberalism` | Rawls_1993_Political_Liberalism | 143 | 1,308,315 | `false` | 已精读入库（`RN-rawls-1993-political-liberalism`：John Rawls《政治自由主义》（1993 / 1996 / 2005 增订版）） |
| `rithmire_2015_land_bargains` | Meg E. Rithmire, *Land Bargains and Chinese Capitalism* (2015) | 15 | 649,200 | `false` | 城市土地财政谈判、产权政治与东北城市比较 |
| `ross_2012_oil_curse` | Ross_2012_The_Oil_Curse | 17 | 643,842 | `false` | 已精读入库（`RN-ross-2012-oil-curse`：迈克尔·罗斯《石油诅咒：石油财富如何塑造国家发展》（Michael L. Ross,） |
| `rousseau_1762_social_contract` | Rousseau_1762_Social_Contract | 121 | 814,968 | `false` | 已精读入库（`RN-rousseau-1762-social-contract`：让-雅克·卢梭《社会契约论》（1762）） |
| `rueschemeyer_stephens_1992_capitalist_development_democracy` | Capitalist Development and Democracy (Dietrich Rueschemeyer etc.) | 403 | 1,351,828 | `false` | 已规整拆解待精读（`Capitalist Development and Democracy (Dietric`） |
| `sartori_1976_parties_party_systems` | Parties and Party Systems A Framework for Analysis (Giovanni Sartori) | 15 | 1,081,864 | `false` | 已规整拆解待精读（`Parties and Party Systems A Framework for Ana`） |
| `sassen_2006_territory_authority_rights` | Territory, Authority, Rights From Medieval to Global Assemblages (Saskia Sassen) | 25 | 1,469,342 | `false` | 已规整拆解待精读（`Territory, Authority, Rights From Medieval to`） |
| `scheidel_2015_state_power_china_rome` | Scheidel_2015_State_Power_Ancient_China_Rome | 20 | 974,188 | `false` | 已精读入库（`RN-scheidel-2015-state-power-china-rome`：《古代中国与罗马的国家权力》（Walter Scheidel ed., 2015）全） |
| `schmitt_1922_political_theology` | Schmitt_2005_Political_Theology | 8 | 116,196 | `false` | 已精读入库（`RN-schmitt-1922-political-theology`：Carl Schmitt, *Political Theology: Four Ch） |
| `schmitt_1932_concept_political` | Schmitt_1932_Concept_of_the_Political | 40 | 165,102 | `false` | 已精读入库（`RN-schmitt-1932-concept-of-the-political`：Carl Schmitt, *The Concept of the Politica） |
| `schumpeter_1942_capitalism_socialism_democracy` | Capitalism, Socialism and Democracy (Joseph A. Schumpeter) | 44 | 1,267,922 | `false` | 已规整拆解待精读（`Capitalism, Socialism and Democracy (Joseph A`） |
| `scott_1985_weapons_of_the_weak` | Scott_1985_Weapons_of_the_Weak | 22 | 1,181,762 | `false` | 已精读入库（`RN-scott-1985-weapons-of-the-weak`：詹姆斯·C·斯科特《弱者的武器：农民日常反抗形式》（1985）） |
| `scott_1990_domination_arts_resistance` | Scott_1990_Domination_Arts_of_Resistance | 25 | 709,858 | `false` | 已精读入库（`RN-scott-1990-domination-arts-of-resistance`：詹姆斯·C·斯科特《支配与抵抗艺术：隐藏的文本》（1990）） |
| `scott_1998_seeing_like_a_state` | James C. Scott, *Seeing Like a State* (1998) | 25 | 1,191,236 | `false` | 清晰化工程、高现代主义、*metis* 实践知识 |
| `scott_2009_art_not_being_governed` | Scott_2009_Art_of_Not_Being_Governed | 22 | 1,278,102 | `false` | 已精读入库（`RN-scott-2009-art-not-being-governed`：詹姆斯·C·斯科特《逃避统治的艺术：东南亚高地的无政府主义历史》（2009）） |
| `shaikh_2016_capitalism_conflict_crises` | Shaikh_2016_Capitalism_Competition_Conflict_Crises | 50 | 2,745,831 | `false` | 已精读入库（`RN-shaikh-2016-capitalism-conflict-crises`：安瓦尔·谢克（Anwar Shaikh）《资本主义：竞争、冲突与危机》（2016）） |
| `shih_2008_factions_and_finance` | Shih_2008_Factions_and_Finance_China | 21 | 784,238 | `false` | 已精读入库（`RN-shih-2008-factions-and-finance`：《中国的派系与金融：精英冲突与通货膨胀》（2008）精读札记） |
| `shue_1988_reach_of_the_state` | Vivienne Shue, *The Reach of the State* (Stanford UP, 1988) | 8 | 384,932 | `false` | 蜂窝状乡村社会结构、地方中介屏障与国家触角边界 |
| `skocpol_1979_states_and_social_revolutions` | Theda Skocpol, *States and Social Revolutions* (1979) | 21 | 1,203,161 | `false` | 国家自主性、国家崩溃与法俄中社会革命比较 |
| `slater_2010_ordering_power` | Slater_2010_Ordering_Power | 12 | 1,034,318 | `false` | 已精读入库（`RN-slater-2010-ordering-power`：Dan Slater (2010) *Ordering Power: Content） |
| `spruyt_1994_sovereign_state` | Spruyt_1994_Sovereign_State_and_Competitors | 21 | 876,152 | `false` | 已精读入库（`RN-spruyt-1994-sovereign-state`：亨德里克·斯普鲁伊特《主权国家及其竞争者：体系变迁分析》（1994）） |
| `stern_2013_environmental_litigation` | Stern_2013_Environmental_Litigation_China | 16 | 661,052 | `false` | 已精读入库（`RN-stern-2013-environmental-litigation`：Rachel E. Stern《中国环境诉讼：一项关于政治模棱两可性的研究》（*En） |
| `streeck_2014_buying_time` | Streeck_2014_Buying_Time | 13 | 628,350 | `false` | 已精读入库（`RN-streeck-2014-buying-time`：Wolfgang Streeck (2014/2017) *Buying Time:） |
| `svolik_2012_authoritarian_rule` | Milan W. Svolik, *The Politics of Authoritarian Rule* (2012) | 17 | 651,886 | `false` | 威权统治双难题（权力分享与控制）、党政共治 |
| `tarrow_2011_power_in_movement` | Tarrow_2011_Power_in_Movement | 27 | 946,732 | `false` | 已精读入库（`RN-tarrow-2011-power-in-movement`：西德尼·塔罗（Sidney G. Tarrow）《运动中的力量：社会运动与抗争政治》） |
| `tilly_1990_coercion_capital` | Charles Tilly, *Coercion, Capital, and European States* (1990) | 12 | 788,326 | `false` | 国家形成、强迫与资本路径、战争—税收谈判 |
| `tocqueville_1835_democracy_america` | Tocqueville_1835_Democracy_in_America | 110 | 2,015,040 | `false` | 已精读入库（`RN-tocqueville-1835-democracy-in-america`：托克维尔《论美国的民主》（1835/1840）） |
| `tocqueville_1856_old_regime` | Tocqueville_1856_Old_Regime | 33 | 586,322 | `false` | 已精读入库（`RN-tocqueville-1856-old-regime`：托克维尔《旧制度与大革命》（1856）） |
| `tsai_2007_accountability_without_democracy` | Lily L. Tsai, *Accountability Without Democracy* (2007) | 24 | 891,257 | `false` | 无选举问责、乡村团结群体与基层公共品供给 |
| `tsai_2007_capitalism_without_democracy` | Tsai_2007_Capitalism_Without_Democracy | 12 | 681,594 | `false` | 已精读入库（`RN-tsai-2007-capitalism-without-democracy`：蔡欣怡（Kellee S. Tsai）《无民主的资本主义：当代中国的私营部门》（20） |
| `wade_1990_governing_the_market` | Wade_1990_Governing_the_Market | 22 | 1,461,018 | `false` | 已精读入库（`RN-wade-1990-governing-the-market`：Robert Wade (1990/2003)《驾驭市场：经济理论与政府在东亚工业化） |
| `walder_1988_communist_neo_traditionalism` | Andrew G. Walder, *Communist Neo-Traditionalism* (UC Press, 1986/1988) | 20 | 785,282 | `false` | 有组织的依附、原则性特殊主义与单位工厂权威源流 |
| `wallerstein_1974_modern_world_system_v1` | Wallerstein_1974_Modern_World_System_Vol1 | 27 | 1,491,383 | `false` | 已精读入库（`RN-wallerstein-1974-modern-world-system-v1`：沃勒斯坦《现代世界体系》第一卷（1974 / 2011 版序言）） |
| `wang_2015_tying_autocrats_hands` | Yuhua Wang, *Tying the Autocrat's Hands* (2015) | 22 | 510,457 | `false` | 外资—官僚联盟推动部分法治化与“自我绑手”逻辑 |
| `wang_2022_rise_fall_imperial_china` | Wang_2022_Rise_and_Fall_Imperial_China | 25 | 706,365 | `false` | 已精读入库（`RN-wang-2022-rise-fall-imperial-china`：汪宇华（Yuhua Wang）《中华帝国的兴衰：国家发展的社会起源》（2022）） |
| `weber_1919_politics_vocation` | Weber_1919_Politics_as_a_Vocation | 1 | 142,231 | `false` | 已精读入库（`RN-weber-1919-politics-as-a-vocation`：马克斯·韦伯《以政治为业》（1919）） |
| `weber_1922_economy_and_society` | Weber_2019_Economy_and_Society_Tribe | 33 | 1,183,744 | `false` | 已精读入库（`RN-weber-1922-economy-and-society`：马克斯·韦伯《经济与社会》（第一编，Keith Tribe 2019 新译定本）） |
| `wedeen_1999_ambiguities_of_domination` | Wedeen_1999_Ambiguities_of_Domination | 11 | 540,364 | `false` | 已精读入库（`RN-wedeen-1999-ambiguities-of-domination`：Lisa Wedeen《支配的歧义：当代叙利亚的政治、修辞与符号》（1999）） |
| `whiting_2006_power_and_wealth` | Susan H. Whiting, *Power and Wealth in Rural China* (CUP, 2001/2006) | 15 | 912,539 | `false` | 乡镇企业产权演化、财政包干合同与干部考核指标激励 |
| `wilson_1989_bureaucracy` | Wilson_1989_Bureaucracy | 28 | 1,172,479 | `false` | 已精读入库（`RN-wilson-1989-bureaucracy`：James Q. Wilson (1989)《官僚制：政府机构做什么及其为何如此》） |
| `wood_1995_democracy_against_capitalism` | Wood_1995_Democracy_Against_Capitalism | 17 | 760,416 | `false` | 已精读入库（`RN-wood-1995-democracy-against-capitalism`：Ellen Meiksins Wood *Democracy Against Cap） |
| `xu_2024_institutional_genes` | Xu_2024_Institutional_Genes_zh | 23 | 545,189 | `false` | 已精读入库（`RN-xu-2024-institutional-genes`：许成钢（2024）《制度基因：中国制度与极权主义制度的起源》） |
| `ying_xing_2001_dahe_migrants` | 应星《大河移民上访的故事：从“讨个说法”到“摆平理顺”》（三联，2001） | 23 | 349,452 | `false` | 上访“问题化”机制、摆平理顺治理术与合法性微观再生产 |
| `zacka_2017_when_state_meets_street` | Zacka_2017_When_the_State_Meets_the_Street | 14 | 871,435 | `false` | 已精读入库（`RN-zacka-2017-when-state-meets-street`：贝尔纳多·扎卡《当国家遇上街头：公共服务与道德能动性》（2017）全书） |
| `zhang_jing_2019_basic_level_regime` | 张静《基层政权：乡村制度诸问题（2018 年修订版）》（社科文献，2019） | 20 | 242,782 | `false` | 基层权威经纪化、乡村规则脱节与治权组织基础分析 |
| `zhou_2003_ten_lectures` | 周雪光《组织社会学十讲》（社会科学文献出版社 / 清华讲义，2003） | 15 | 333,523 | `false` | 新制度主义、有限理性、关系合约与组织社会学方法地基 |
| `zhou_2004_state_and_life_chances` | Xueguang Zhou, *The State and the Life Chances in Urban China, 1949–1994* (CUP, 2004) | 26 | 907,774 | `false` | 再分配国家、单位等级、政治运动摆动与城市社会分层 |
| `zhou_2022_logic_of_governance` | Xueguang Zhou, *The Logic of Governance in China: An Organizational Approach* (CUP, 2022) | 23 | 937,573 | `false` | 2017 中文本之英文定稿扩充版：组织学国家治理比较新论 |
| `zhou_feizhou_2012_yi_li_wei_li` | 周飞舟《以利为利：财政关系与地方政府行为》（2012） | 16 | 202,859 | `false` | 分税制、悬浮型政权、土地财政与“三位一体”城投 |
| `zhou_lian_2017_local_governments` | 周黎安《转型中的地方政府：官员激励与治理（第二版）》（2017） | 62 | 467,069 | `false` | 行政发包制、政治锦标赛与央地“官场+市场” |
| `zhou_xueguang_2017_institutional_logic` | 周雪光《中国国家治理的制度逻辑》（2017） | 5 | 299,692 | `false` | 一统体制与有效治理矛盾、共谋与运动式治理 |

---

## 三、纯扫描隔离待 OCR 专著清单（共 9 册，`needs_ocr: true`）

> 以下 PDF 经 `extract_book.py` 检出缺内嵌文字层（`empty_page_ratio >= 0.85`），已强制标定 `needs_ocr: true` 隔离，**严禁 `close-reader` 直接读取并严禁在无文字层下强行捏造引文**，须待 OCR 或更换电子版后再入精读队列。

| Slug | 著者与题名 | 章节数 | 字符数 | `needs_ocr` | 状态说明 |
| :--- | :--- | :---: | ---: | :---: | :--- |
| `bourdieu_1996_state_nobility` | Bourdieu_1996_State_Nobility | 20 | 25,768 | `true` | 已规整拆解待精读（`Bourdieu_1996_State_Nobility.pdf`） |
| `burawoy_1985_politics_of_production` | Burawoy_1985_Politics_of_Production | 11 | 7,844 | `true` | 已规整拆解待精读（`Burawoy_1985_Politics_of_Production.pdf`） |
| `di_jinhua_2015_trapped_governance` | 狄金华《被困的治理：河镇的复合治理与农户策略（1980–2009）》（三联，2015） | 12 | 18,503 | `true` | 已规整拆解待精读（`DiJinhua_2015_Trapped_Governance.pdf`） |
| `ferguson_1994_anti_politics_machine` | Ferguson_1994_Anti_Politics_Machine | 14 | 17,556 | `true` | 已规整拆解待精读（`Ferguson_1994_Anti_Politics_Machine.pdf`） |
| `gerschenkron_1962_economic_backwardness` | Economic Backwardness in Historical Perspective -- A Book of Essays (Alexander Gerschenkron) | 10 | 12,766 | `true` | 已规整拆解待精读（`Economic Backwardness in Historical Perspecti`） |
| `oconnor_1973_fiscal_crisis` | OConnor_1973_Fiscal_Crisis_of_the_State | 13 | 15,968 | `true` | 已规整拆解待精读（`OConnor_1973_Fiscal_Crisis_of_the_State.pdf`） |
| `ouyang_jing_2011_strategism` | 欧阳静《策略主义：桔镇运作的逻辑》（中国政法大学出版社，2011） | 14 | 18,106 | `true` | 已规整拆解待精读（`OuyangJing_2011_Strategism_Jue_Town.pdf`） |
| `przeworski_1991_democracy_and_the_market` | Przeworski_1991_Democracy_and_the_Market | 211 | 31,210 | `true` | 已规整拆解待精读（`Przeworski_1991_Democracy_and_the_Market.pdf`） |
| `rong_jingben_1998_pressurized_system` | 荣敬本等《从压力型体制向民主合作体制的转变》（中央编译出版社，1998） | 18 | 23,871 | `true` | 已规整拆解待精读（`RongJingben_1998_Pressurized_System.pdf`） |

---

## 四、待投入 `inbox/` 拆解的其余队列

详参 [`BIBLIOGRAPHY_WISHLIST.md`](../BIBLIOGRAPHY_WISHLIST.md)（共 `W-001` 至 `W-087`）。
