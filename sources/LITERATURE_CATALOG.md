# 国家研究知识库：已入库文献总目 (`LITERATURE_CATALOG.md`)

> 本目录登记已入库 `sources/`（含 `sources/primary/`、`sources/monographs/`、`sources/articles/`、`sources/fieldwork/` 与 `sources/web-archive/`）的原始文献、专著与论文清单。
>
> **精读约定**：`close-reader` 须按各文献目录下 `toc.md` 连续顺读整章，严禁使用 `grep`/`shell` 跳读，并严格遵守 `needs_ocr: true` 隔离原则。当前初始建库阶段先归档开放公共领域/官方公开基础原典至 `sources/web-archive/`；后续投入 `inbox/` 的专著与期刊论文经 `extract_book.py` 拆解后统一登记于此。

---

## 一、开放公共领域原典与官方基础文献归档 (`sources/web-archive/`)

| Slug | 文献题名 | 作者 / 机构 | 年份 | 信源级 | 章节/文件数 | 归档路径与用途 |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `engels_1884_origin_of_the_state_ch09` | *The Origin of the Family, Private Property and the State* — Ch. IX: Barbarism and Civilization | Friedrich Engels | 1884 | S | 1 | `sources/web-archive/engels_1884_origin_of_the_state_ch09/`（国家起源、常备武装脱离居民与租税界定原典） |
| `marx_1871_civil_war_in_france_ch05` | *The Civil War in France* — Section III: The Paris Commune | Karl Marx | 1871 | S | 1 | `sources/web-archive/marx_1871_civil_war_in_france_ch05/`（国家集中官僚军事机器形成与“打碎国家机器”原典） |
| `lenin_1917_state_and_revolution_ch01` | *The State and Revolution* — Ch. I: Class Society and the State | V. I. Lenin | 1917 | S | 1 | `sources/web-archive/lenin_1917_state_and_revolution_ch01/`（特殊武装人群、暴力机关与官僚制界定原典） |

---

## 二、已入库拆解之专著与长文清单（共 46 册/篇：专著 44 册 + 期刊长文 2 篇）

> 均经 `extract_book.py` 规整并确认 `needs_ocr: false`，统一纳入 `sources/inbox_inventory.jsonl` 登记追踪；章节正文按 `.gitignore` 规则仅存本地工作区，目录索引 `toc.md` 与 `manifest.yaml` 纳入 Git 追踪。

| Slug | 著者与题名 | 章节数 | 字符数 | `needs_ocr` | 核心主题映射 |
| :--- | :--- | :---: | ---: | :---: | :--- |
| `tilly_1990_coercion_capital` | Charles Tilly, *Coercion, Capital, and European States* (1990) | 12 | 788,326 | `false` | 国家形成、强迫与资本路径、战争—税收谈判 |
| `hui_2005_war_and_state_formation` | Victoria Tin-bor Hui, *War and State Formation in Ancient China and Early Modern Europe* (2005) | 27 | 820,734 | `false` | 先秦自强郡县 vs 欧洲均势分岔 |
| `scott_1998_seeing_like_a_state` | James C. Scott, *Seeing Like a State* (1998) | 25 | 1,191,236 | `false` | 清晰化工程、高现代主义、*metis* 实践知识 |
| `skocpol_1979_states_and_social_revolutions` | Theda Skocpol, *States and Social Revolutions* (1979) | 21 | 1,203,161 | `false` | 国家自主性、国家崩溃与法俄中社会革命比较 |
| `jessop_2016_the_state` | Bob Jessop, *The State: Past, Present, Future* (2016) | 78 | 762,472 | `false` | 策略—关系进路（SRA）、国家与社会关系悖论 |
| `easter_2012_capital_coercion_postcommunist` | Gerald M. Easter, *Capital, Coercion, and Postcommunist States* (2012) | 14 | 679,052 | `false` | 后共产主义转型国家税制重构与强制征税 |
| `zhou_xueguang_2017_institutional_logic` | 周雪光《中国国家治理的制度逻辑》（2017） | 5 | 299,692 | `false` | 一统体制与有效治理矛盾、共谋与运动式治理 |
| `zhou_feizhou_2012_yi_li_wei_li` | 周飞舟《以利为利：财政关系与地方政府行为》（2012） | 16 | 202,859 | `false` | 分税制、悬浮型政权、土地财政与“三位一体”城投 |
| `zhou_lian_2017_local_governments` | 周黎安《转型中的地方政府：官员激励与治理（第二版）》（2017） | 62 | 467,069 | `false` | 行政发包制、政治锦标赛与央地“官场+市场” |
| `ang_2020_chinas_gilded_age` | Yuen Yuen Ang, *China's Gilded Age* (2020) | 128 | 559,959 | `false` | 腐败四分（*access money*）、官僚分利与增长悖论 |
| `lipsky_1980_street_level_bureaucracy` | Michael Lipsky, *Street-Level Bureaucracy* (1980) | 12 | 714,612 | `false` | 街头官僚自由裁量权、资源匮乏与分类筛选 |
| `svolik_2012_authoritarian_rule` | Milan W. Svolik, *The Politics of Authoritarian Rule* (2012) | 17 | 651,886 | `false` | 威权统治双难题（权力分享与控制）、党政共治 |
| `geddes_2018_how_dictatorships_work` | Geddes, Wright & Frantz, *How Dictatorships Work* (2018) | 12 | 715,015 | `false` | 独裁政体类型学、个人化与崩溃机制 |
| `krasner_1999_sovereignty` | Stephen D. Krasner, *Sovereignty: Organized Hypocrisy* (1999) | 10 | 745,426 | `false` | 主权四维拆解与“有组织的伪善” |
| `anderson_1991_imagined_communities` | Benedict Anderson, *Imagined Communities* (1991/2006) | 23 | 579,640 | `false` | 印刷资本主义、官方民族主义与人口普查/地图/博物馆 |
| `esping_andersen_1990_three_worlds` | Gøsta Esping-Andersen, *The Three Worlds of Welfare Capitalism* (1990) | 17 | 625,720 | `false` | 福利国家去商品化、社会分层与三大福利体制 |
| `bourdieu_2014_on_the_state` | Pierre Bourdieu, *On the State* (2014) | 24 | 1,381,104 | `false` | 国家作为合法物理与象征暴力垄断者及官方分类权 |
| `landry_2008_decentralized_authoritarianism` | Pierre F. Landry, *Decentralized Authoritarianism in China* (2008) | 21 | 646,981 | `false` | 地区分权威权制、党管干部控制地方精英实证 |
| `lee_2007_against_the_law` | Ching Kwan Lee, *Against the Law: Labor Protests in China's Rustbelt and Sunbelt* (2007) | 19 | 877,957 | `false` | 去中心化法制威权主义、东北铁锈带 vs 珠三角生产政体 |
| `obrien_li_2006_rightful_resistance` | Kevin J. O'Brien & Lianjiang Li, *Rightful Resistance in Rural China* (2006) | 20 | 488,569 | `false` | 农村依法抗争、央地缝隙与政策选择性执行 |
| `rithmire_2015_land_bargains` | Meg E. Rithmire, *Land Bargains and Chinese Capitalism* (2015) | 15 | 649,200 | `false` | 城市土地财政谈判、产权政治与东北城市比较 |
| `naughton_tsai_2015_state_capitalism` | Barry Naughton & Kellee S. Tsai (eds.), *State Capitalism, Institutional Adaptation, and the Chinese Miracle* (2015) | 24 | 768,703 | `false` | 国家资本主义分层构型、国资委与党政体制调适 |
| `ng_he_2017_embedded_courts` | Kwai Hang Ng & Xin He, *Embedded Courts: Judicial Decision-Making in China* (2017) | 11 | 781,873 | `false` | 中国基层法院四重嵌入性与行政化审判逻辑 |
| `ong_2022_outsourcing_repression` | Lynette H. Ong, *Outsourcing Repression: Everyday State Power in Contemporary China* (2022) | 22 | 652,176 | `false` | 日常镇压外包、非国家强力代理与拆迁维稳控制 |
| `ang_2016_how_china_escaped` | Yuen Yuen Ang, *How China Escaped the Poverty Trap* (2016) | 20 | 814,918 | `false` | 协同演化发展、定向即兴发挥与改革期地方试错机制 |
| `dickson_2021_party_and_people` | Bruce J. Dickson, *The Party and the People: Chinese Politics in the 21st Century* (2021) | 16 | 743,102 | `false` | 21 世纪党国社会契约、协商适应与控制边界 |
| `tsai_2007_accountability_without_democracy` | Lily L. Tsai, *Accountability Without Democracy* (2007) | 24 | 891,257 | `false` | 无选举问责、乡村团结群体与基层公共品供给 |
| `wang_2015_tying_autocrats_hands` | Yuhua Wang, *Tying the Autocrat's Hands* (2015) | 22 | 510,457 | `false` | 外资—官僚联盟推动部分法治化与“自我绑手”逻辑 |
| `ginsburg_moustafa_2008_rule_by_law` | Tom Ginsburg & Tamir Moustafa (eds.), *Rule by Law* (2008) | 22 | 1,048,499 | `false` | 威权政体中法院的多重功能与以法治国比较政治 |
| `xu_2011_fundamental_institutions_china` | Chenggang Xu, "The Fundamental Institutions of China's Reforms and Development", *JEL* (2011) | 13 | 560,241 | `false` | 地区分权威权制（RDA）理论综合与改革制度基石（`sources/articles/`） |
| `zhou_2022_logic_of_governance` | Xueguang Zhou, *The Logic of Governance in China: An Organizational Approach* (CUP, 2022) | 23 | 937,573 | `false` | 2017 中文本之英文定稿扩充版：组织学国家治理比较新论 |
| `zhou_2004_state_and_life_chances` | Xueguang Zhou, *The State and the Life Chances in Urban China, 1949–1994* (CUP, 2004) | 26 | 907,774 | `false` | 再分配国家、单位等级、政治运动摆动与城市社会分层 |
| `zhou_2003_ten_lectures` | 周雪光《组织社会学十讲》（社会科学文献出版社 / 清华讲义，2003） | 15 | 333,523 | `false` | 新制度主义、有限理性、关系合约与组织社会学方法地基 |
| `zhou_1993_unorganized_interests` | Xueguang Zhou, "Unorganized Interests and Collective Action in Communist China", *ASR* (1993) | 21 | 106,892 | `false` | 无组织利益、大数现象与再分配体制下同步集体行动（`sources/articles/`） |
| `walder_1988_communist_neo_traditionalism` | Andrew G. Walder, *Communist Neo-Traditionalism* (UC Press, 1986/1988) | 20 | 785,282 | `false` | 有组织的依附、原则性特殊主义与单位工厂权威源流 |
| `lieberthal_lampton_1992_fragmented_authoritarianism` | Kenneth G. Lieberthal & David M. Lampton (eds.), *Bureaucracy, Politics, and Decision Making in Post-Mao China* (1992) | 16 | 1,061,106 | `false` | “碎片化威权主义”奠基经典、条块讨价还价与“口/系统” |
| `shue_1988_reach_of_the_state` | Vivienne Shue, *The Reach of the State* (Stanford UP, 1988) | 8 | 384,932 | `false` | 蜂窝状乡村社会结构、地方中介屏障与国家触角边界 |
| `oi_1999_rural_china_takes_off` | Jean C. Oi, *Rural China Takes Off* (UC Press, 1999) | 11 | 580,194 | `false` | 地方法团主义、财政包干激励与乡镇工业化动员 |
| `heilmann_perry_2011_maos_invisible_hand` | Sebastian Heilmann & Elizabeth J. Perry (eds.), *Mao's Invisible Hand* (Harvard, 2011) | 17 | 915,836 | `false` | 游击式政策风格、“由点到面”分级试点与适应性治理 |
| `whiting_2006_power_and_wealth` | Susan H. Whiting, *Power and Wealth in Rural China* (CUP, 2001/2006) | 15 | 912,539 | `false` | 乡镇企业产权演化、财政包干合同与干部考核指标激励 |
| `mertha_2008_chinas_water_warriors` | Andrew C. Mertha, *China's Water Warriors* (Cornell UP, 2008) | 9 | 451,264 | `false` | 碎片化威权主义 2.0：政策企业家与跨部门议程博弈 |
| `zhang_jing_2019_basic_level_regime` | 张静《基层政权：乡村制度诸问题（2018 年修订版）》（社科文献，2019） | 20 | 242,782 | `false` | 基层权威经纪化、乡村规则脱节与治权组织基础分析 |
| `ying_xing_2001_dahe_migrants` | 应星《大河移民上访的故事：从“讨个说法”到“摆平理顺”》（三联，2001） | 23 | 349,452 | `false` | 上访“问题化”机制、摆平理顺治理术与合法性微观再生产 |
| `ouyang_jing_2011_strategism` | 欧阳静《策略主义：桔镇运作的逻辑》（中国政法大学出版社，2011） | 14 | 18,106 | `true` | 乡镇“策略主义”应对与悬浮/行政压力（纯扫描隔离待 OCR） |
| `di_jinhua_2015_trapped_governance` | 狄金华《被困的治理：河镇的复合治理与农户策略（1980–2009）》（三联，2015） | 12 | 18,503 | `true` | 复合治理与农户应对策略（纯扫描隔离待 OCR） |
| `rong_jingben_1998_pressurized_system` | 荣敬本等《从压力型体制向民主合作体制的转变》（中央编译出版社，1998） | 18 | 23,871 | `true` | “压力型体制”源头专著（纯扫描隔离待 OCR） |

---

## 三、待投入 `inbox/` 拆解的其余队列

详参 [`BIBLIOGRAPHY_WISHLIST.md`](../BIBLIOGRAPHY_WISHLIST.md)（共 `W-001` 至 `W-087`）。
