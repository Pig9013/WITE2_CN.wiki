# War in the East 2 简体中文 Mod · 项目百科

> **Gary Grigsby's War in the East 2**（东线战争2）的简体中文汉化，以**独立、可整体删除**的 Mod 形式交付。
> 不改游戏 EXE、不改原 `.scn`、不覆盖原 CSV；删掉 mod 文件夹，游戏即回到英文原样。

**当前主线：v1.10.9（2026-11-23）** ｜ 仓库 [Pig9013/WITE2_CN](https://github.com/Pig9013/WITE2_CN) ｜ [下载最新版](https://github.com/Pig9013/WITE2_CN/releases/latest) ｜ [更新日志](https://github.com/Pig9013/WITE2_CN/blob/main/CHANGELOG.md)

---

## 一分钟了解

| 项 | 现状（v1.10.9） |
|---|---|
| 已汉化 | 界面、快捷键提示、表格表头、单位与番号、地名、装备、百科标题与链接、战役简报 |
| 未覆盖 | `.scn` 里的单位悬停、事件、回合摘要；百科正文在游戏内仍显示英文 |
| 词典 | 74,511 条（简/台/港/澳四套语言包各 74,511 条） |
| 师徽映射 | 5,464 条（覆盖 2,668 / 3,244 个符号词干；旧表 3,257 条） |
| 字体 | 自带子集字体（DengXian 同 upem 补字）：简 2,448 字形，台 2,283、港/澳 2,285；缺字 0 |
| 完整性 | payload 126 个文件、checksums 125 条 SHA-256 全通过；188 个场景 CSV 与原始导出行列/表头/BOM 逐项一致 |
| 运行方式 | `mod\WitE2CN.exe`：建私有 runtime 副本 + 注入原生文本钩子，只在该副本上生效；副本按**内容签名**同步，装不装 DLC 都适用 |
| 游戏版本 | Steam 1.05.02；未登记的新构建也会尝试接入，接不上就以英文运行 |

---

## 最近更新（v1.9.7 → v1.10.9，2026-11-06～23）

| 版本 | 一句话 | 玩家能看到的差别 |
|---|---|---|
| v1.10.9 | 师徽映射重建（3,257→5,464 条）：旧表只按「整名反查」生成，凡是「第17坦克军」这类两级番号、带国别前缀的师名，显示名与词干不相等就查不到徽 | 苏军 17 个坦克军/机械化军、德军师级单位的详情页师徽回来；「可用航空作战群」在 23 个剧本逐一核对（12 个有 CSV 的剧本 unsafe=0、未钉死=0）；13,304/13,388 = 99.37% 的符号词干有中文词条 |
| v1.10.8 | 部队详情/补给详情表头与缩写复查：`FrRec`「自由日计数」→实收货运、`FrLost`「损失俘虏」→损失货运；`RGE`/`vMAN`/`vARM` 补上射程/软攻/硬攻；`Front`/`Top Armor`=正面/顶部装甲，`First`/`Last Year·Month`=起始/终止年·月，共 97 键 + 地址特化 1 条 | 补给详情列头不再是「自由日计数」「损失俘虏」；师详情-武器装备里不再有英文缩写；「装甲方面军」「顶级装甲」「去年」这些误译消失 |
| v1.10.7 | 「可用航空作战群」在小剧本空列表修好：引擎载入剧本时把航空队/航空军名当**名字对象**缓存，面板按指针身份筛选，凡查表交回的不是调用方源指针（英文副本、中文译名）的 HQ 行全被筛掉 | AG A、Intro1、Red God of War 等剧本的可用航空作战群重新列出来；1941 以外不再空表。23 个剧本逐一核对，11 个 DLC 由同一载入窗口兜底 |
| v1.10.6 | 「兵器生产」改「武器生产」+ 大小写变体复查 + 语境术语守卫 | 生产表行名按玩家口径统一；`AP HITS`/`HE HITS` 串位、`AIR SUPER`、`AMPHIB SUPPORT` 等一批误译订正 |
| v1.10.5 | 生产表 `Port`/`Rail`/`Victory` 等 12 处英文补上 + `Major`=少校 误译订正 | 这些格子有中文了；不再出现「轴心国少校」「苏联少校胜利」「少校河流」 |
| v1.10.4 | 三处界面误译：`Fair`、`Capacity`、`Built`、`____ SPECIAL ____` | 飞行天气档显示「一般」；生产表「产能」「已建成」；分区标题「特别工业（其他工业）」 |
| v1.10.3 | 「目录含有文件链接」是误报：搬家工具把 Steam 库改成目录联接（junction），旧启动器从游戏目录往上查到它就拒绝启动 | Steam 库被「电脑管家」之类软件搬过家（`C:\Program Files (x86)\Steam` 指向 D 盘）的玩家不再被拒绝启动；日志写「游戏目录经链接解析」，`--where` 给出真实路径 |
| v1.10.2 | 航空队名的中文显示定案：引擎按名字对象比对、且从不调用系统比较函数 | 航空队/航空军 HQ 名保持英文，可用航空作战群列表与筛选稳定可用；苏军方面军的 `NF` 不再显示成「夜战」；启动器偶发「未将对象引用设置到对象的实例」已修 |
| v1.9.7 | 地图上没有小河了，根因是美术路径令牌被翻译 | 含小河的剧本河床恢复绘制，不再"只有河名、没有河" |
| v1.9.8 | 544 条枪炮条目全部带炮种，13 条口径量级错误订正 | 反坦克炮不再只写一个"炮"字；"18.1 厘米"改回 46 厘米 |
| v1.9.9 | 用维基与数据表校准译名，按装备族逐族清完 | 装备名读得懂、型号不再被吃掉、编制分组行的星号恢复 |
| v1.9.10 | 同词多译七批收口 + 全量扫尾 + 主菜单黑屏 | 中队/大队不再同名；地名不再出现"杂种/焚烧"；装 DLC 后主菜单背景恢复 |
| v1.9.11 | 师徽按译名整片查不到（美术路径令牌被翻译的同族事故）+ 百科正文整表被覆盖成同一句 + 11 份 DLC 剧本简介 | 空军机徽恢复（陆军仍空白，v1.9.12 修好）；单位百科正文不再是同一句；DLC 剧本有中文简介 |
| v1.9.12 | 师徽路径走 1024 字节 ANSI 缓冲 + 静态 CRT 的 wcstombs（C locale），中文文件名必然打不开；改为在唯一调用点把单位名还原成英文原名 | 陆军单位详情页的师徽全部回来（空军照旧）；启动与详情页不再卡顿 |
| v1.9.15 | 地图主要城市恢复中文：地图标签 69,481 条，四套语言包 100% 命中、缺字 0 | 地图上的主要城市、河名、机场标注回到中文；师徽钩子与文本查表确认无交集 |
| v1.9.16 | 指挥官报告全面修订 + 道路显示开关修好 + 战斗详情表补齐（另订正 AI 空中辅助标签 1,293 键） | 军衔不再显示成“3月”；军衔、国家、最大指挥、武器类型、撤离目的地都有中文；`ctrl-r` 道路开关恢复；战斗后详情表的短码列补齐 |
| v1.9.17 | 支援单位一览与部队检索修好；同串异义按地址拆分 | 支援单位对话框列名有中文；部队检索不再把 `guard` 当成「近卫」；战斗详情表的 `DIS` 与单位状态的 `DIS` 各译各的 |
| v1.10.1 | 可用航空作战群列表为空（第二次）：名字恒等钉死只交回英文**副本**，引擎认的是名字对象本身 | 这一版把 `Luftflotte`、`Luftwaffe`、`Flieger` 开头的名字原样交回调用方自己的字符串，列表恢复；trace 日志能读中文；原定 1.9.22，因属大进步改号 1.10.1 |
| v1.9.21 | 可用航空作战群列表为空：AOG 名字被翻译后与引擎内部的航空队英文名对不上（当时判断为按字符串比对，v1.10.1 更正为按名字对象比对） | 空中指挥部「空中指令设置」面板下方的可用航空作战群重新列出来；「已分配 N (M) / 上限 X」「自动（任务 N / 护航 M）」补中文 |
| v1.9.20 | 地面分队名重算 940 条 + 航空部队番号 1,914 条 + 可用航空作战群窗口订正（v1.9.18/v1.9.19 合并发布） | 「第1/第56 步兵师」变成「第56师第1团」；航空队与 AOG 番号成中文；AOG 窗口少若干错译 |

- 本版说明：[Release v1.10.9](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.9) ｜ [Release 正文 v1.10.9](https://github.com/Pig9013/WITE2_CN/blob/main/docs/Release_v1.10.9.md) ｜ [师徽与航空作战群复查 v1.10.9](https://github.com/Pig9013/WITE2_CN/blob/main/docs/师徽与航空作战群复查_v1.10.9.md) ｜ [Release v1.10.8](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.8) ｜ [Release 正文 v1.10.8](https://github.com/Pig9013/WITE2_CN/blob/main/docs/Release_v1.10.8.md) ｜ [部队详情表头复查 v1.10.8](https://github.com/Pig9013/WITE2_CN/blob/main/docs/部队详情表头复查_v1.10.8.md) ｜ [工程复核 v1.10.8](https://github.com/Pig9013/WITE2_CN/blob/main/docs/工程复核_v1.10.8.md) ｜ [显示层汉化可行性 v1.10.8](https://github.com/Pig9013/WITE2_CN/blob/main/docs/显示层汉化可行性_v1.10.8.md) ｜ [全剧本空军指挥部覆盖](https://github.com/Pig9013/WITE2_CN/blob/main/docs/全剧本空军指挥部覆盖_v1.10.7.md) ｜ [Release v1.10.6](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.6) ｜ [Release v1.10.5](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.5) ｜ [Release v1.10.4](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.4) ｜ [Release v1.10.3](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.3) ｜ [Release 正文 v1.10.3](https://github.com/Pig9013/WITE2_CN/blob/main/docs/Release_v1.10.3.md) ｜ [链接目录误报排查](https://github.com/Pig9013/WITE2_CN/blob/main/docs/链接目录误报_v1.10.3.md) ｜ [Release v1.10.2](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.2) ｜ [Release 正文](https://github.com/Pig9013/WITE2_CN/blob/main/docs/Release_v1.10.2.md) ｜ [缩写核查 v1.10.1](https://github.com/Pig9013/WITE2_CN/blob/main/docs/缩写核查_v1.10.1.md) ｜ [AOG 原地改写实验 v1.10.2](https://github.com/Pig9013/WITE2_CN/blob/main/docs/AOG原地改写_v1.10.2.md) ｜ [AOG 名字对象比对](https://github.com/Pig9013/WITE2_CN/blob/main/docs/AOG名字对象比对_v1.10.1.md) ｜ [v1.9.21 排查](https://github.com/Pig9013/WITE2_CN/blob/main/docs/AOG可用列表为空排查_v1.9.21.md) ｜ [AOG 窗口审计 v1.9.18](https://github.com/Pig9013/WITE2_CN/blob/main/docs/AOG列表为空排查_v1.9.18.md) ｜ [同串异义与地址特化](https://github.com/Pig9013/WITE2_CN/blob/main/docs/同串异义与地址特化.md) ｜ [道路显示失效排查](https://github.com/Pig9013/WITE2_CN/blob/main/docs/道路显示失效排查_v1.9.15.md) ｜ [空军 AI 自动分配排查](https://github.com/Pig9013/WITE2_CN/blob/main/docs/空军AI自动分配_排查_v1.9.15.md)
- 完整复盘（数字、判据、局限）：[本次更新总览 v1.9.7→v1.9.9](https://github.com/Pig9013/WITE2_CN/blob/main/docs/本次更新总览_v1.9.7-v1.9.9.md) ｜ [同词多译审计](https://github.com/Pig9013/WITE2_CN/blob/main/docs/同词多译审计_v1.9.10.md) ｜ [扫尾审计](https://github.com/Pig9013/WITE2_CN/blob/main/docs/扫尾审计_v1.9.10.md) ｜ [师徽显示修复](https://github.com/Pig9013/WITE2_CN/blob/main/docs/师徽显示修复_v1.9.11.md)
- 尚未做的事：[交接件 v1.9.9](https://github.com/Pig9013/WITE2_CN/blob/main/docs/交接_v1.9.9.md)
- 逐版说明：[CHANGELOG](https://github.com/Pig9013/WITE2_CN/blob/main/CHANGELOG.md) ｜ [Release v1.10.9](https://github.com/Pig9013/WITE2_CN/releases/tag/v1.10.8)

---

## 从这里开始

| 你是 | 先读 |
|---|---|
| 想装来玩的玩家 | [安装与使用](安装与使用) |
| 觉得某个词翻错了 | [翻译规范](翻译规范) → [缺陷与质检](缺陷与质检) |
| 想知道"为什么这么翻" | [项目历史](项目历史) → [玩家反馈与共建](玩家反馈与共建) |
| 想接手维护 | [架构与工作流](架构与工作流) → [版本与发布](版本与发布) |

---

## 三条不变的原则

**1. 只做加法。**
所有汉化资源都在 mod 自己的目录里；运行时用私有副本，不碰游戏安装目录的 EXE、`.scn`、CSV 与存档。这不是洁癖——改 `WarInTheEast2.exe` 会触发 Steam DRM 校验，游戏直接以退出码 51/53 结束。

**2. 证据优先。**
译名要能回到文件：官方中文手册、出版译本、游戏自带数据、EXE 原始字符串。给不出证据的，宁可保留英文并标注"待定"，也不猜。

**3. 改一次，全层生效。**
词典由多层数据叠加而成，后层覆盖前层。任何定译只写进统一覆盖层（`glossary/master_overrides.json`），构建时最后套用。否则同一个词要改三四次——这是项目里最贵的教训，详见[玩家反馈与共建](玩家反馈与共建)。

---

## 这个项目的特别之处

它没有测试团队，也没有 QA 预算。质量是这样来的：

> 一个玩家把游戏打开，看到不对，回头说一句"这里不对"，然后整个项目回头把这一类问题全查一遍。

2026-10-23 到 11-01 的十天里，这样的反馈有几十条：从"快捷键全是英文"，到"6 иак ПВО 应该是防空第6歼击航空军"，再到"吨回收是什么意思"。它们没有停在"改掉这一个词"，而是变成了规则、检测脚本和文档。这一页值得单独读：[玩家反馈与共建](玩家反馈与共建)。

---

## 仓库文档地图

| 文档 | 内容 |
|---|---|
| [CHANGELOG.md](https://github.com/Pig9013/WITE2_CN/blob/main/CHANGELOG.md) | 逐版本更新日志，含每版规模与教训 |
| [全量问题清查](https://github.com/Pig9013/WITE2_CN/blob/main/docs/全量问题清查.md) | 28 类缺陷：判定方法、命中数、根因、状态 |
| [术语与番号总表](https://github.com/Pig9013/WITE2_CN/blob/main/docs/术语与番号总表.md) | 俄/德/英/中四语对照，224 条，带编号与来源 |
| [权威对照表](https://github.com/Pig9013/WITE2_CN/blob/main/docs/权威对照表.md) | 出版译本附录、语料统计、已改动条目、坐标验证 |
| [仆从国番号对照表](https://github.com/Pig9013/WITE2_CN/blob/main/docs/仆从国番号对照表.md) | 罗/匈/意/芬/斯洛伐克/克罗地亚/西班牙七国语言 |
| [文献参考目录](https://github.com/Pig9013/WITE2_CN/blob/main/docs/文献参考目录.md) | GB/T 7714 著录与下载状态 |
| [百科中文版](https://github.com/Pig9013/WITE2_CN/blob/main/docs/百科中文版_v1.6.0.md) | 游戏外阅读版，1,178 条 |
| [项目 skill](https://github.com/Pig9013/WITE2_CN/blob/main/skills/wite2-cn-mod/SKILL.md) | 工作流、铁律、缺陷判据、体例、存疑清单 |

---

*本 wiki 依据仓库提交历史、更新日志与 2026-10-23 至 11-23 的开发记录整理。数据快照：2026-11-23（v1.10.9）；版本以仓库提交为准。*
