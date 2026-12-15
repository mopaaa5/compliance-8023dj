# 802.3dj 路线图第 2 项（第五小步）：TF 会议纪要/编辑状态对 R1-11 的公开证据核查

- **建议入库路径**：docs/step2-tf-minutes-r1-11-check.md
- **核查日期**：2026-12-15（客户端日期）
- **基线**：P802.3dj/D3.3，Draft / Active PAR。本文件不把项目文件、RevCom 条件流程或公开邮件写成已批准的 IEEE 802.3dj 标准。
- **承接版本**：仓库 e95e422；上一轮文件 docs/step2-r1-11-closure-check.md 已记录 D3.1 的 R1-11（Clause 179 / subclause 179.11.2）为 ACCEPT IN PRINCIPLE、Response Status 为 W；D3.2 的 R2-55/R2-100 属于 179B 治具 accounting，和 CA 本体 R1-11 分开。
- **本轮边界**：只查 802.3dj Task Force 会议纪要、chief editor/editor 报告、后续草案状态报告和 IEEE 802 LMSC Clause 12 公开报告；不重做上一轮已查的评议答复 PDF，不以聚合的“all comments resolved/closed”推导单条 R1-11 已转 C。
- **数值约束**：不填 D3.3 表号、CA-B 行/脚注、判定频点、拟合方程或系数、限值；R1-11 的 D3.1 参数只作为草案讨论对象。53.125 GHz 在本文件不作为新判据。

## 1. 本轮结论摘要

1. **R1-11 的 W→C：未检出明确公开证据。** 在本轮实际打开并逐词检索的官方公开文件中，没有找到 R1-11 或 179.11.2 的后续条目、编辑差异句、状态列或明确的 Closed/C 记录。
2. **最后可见状态保持为 W。** 这表示“last publicly observed status = W”，只描述公开证据链的末端；不能推出 IEEE 内部数据库当前一定仍为 W，也不能反向推出该条尚未落实。
3. **整体流程已经推进，但不能映射到单条。** 7 月纪要记载 D3.1→D3.2 的整体 comment resolution；9 月纪要记载“all comments were resolved”并批准由 D3.2 和已批准答复生成 D3.3；10 月纪要批准对 closed comments 的答复并进入 RevCom 送审流程；11 月公开开场报告汇总 185 条和 8 条评论的整体计数。上述句子均未点名 R1-11。
4. **主编报告没有给出 CA 插损正文落实证据。** 7 月、9 月、10 月 chief editor 报告只把 Clause 179/xBASE-CR 列为编辑职责或记录草案/复审总体活动；未出现 R1-11、179.11.2、fitted insertion loss、ILdd fit 或 93A.3 的专题状态句。
5. **本条证据子线应暂停。** 等待合法公开的 D3.3 正文、正式出版前后的官方编辑差异记录或可公开的逐条状态表后，再核对“表行/正文句法/拟合插损引用”是否真正落稿。

## 2. 判据四问：本轮只更新证据状态

本轮没有新增测量判据；以下四问沿用上一轮的 CA-B 插损研究对象，只记录本轮是否找到“R1-11 已关闭或正文已落实”的公开证据。

| 判据四问 | 本专题对象（沿用） | 本轮新核实到的部分 | 仍为空或待核对 |
|---|---|---|---|
| 测谁 | CA-B 线缆组件本身；组件边界应把连接器、测试治具和参考面定义分开。不是主机、模块或整条系统。 | 公开编辑报告把 Clause 179 标为 xBASE-CR cable assembly 的编辑职责，但没有把它与 R1-11 状态绑定。 | D3.3 正文对 CA-B、连接器/治具边界和 179.11.2 的实际措辞。 |
| 给什么激励 | 差分扫频；端口和模式转换的具体实现沿用前轮提纲。 | 本轮未发现会议纪要/编辑报告新增扫频、端口或模式转换要求。 | 具体端口定义、校准/去嵌要求和 D3.3 同版引用。 |
| 在哪观察 | TP1 至 TP4 参考面；读取差分插损（例如 SDD21 的语义）并在规定去嵌边界观察。 | 本轮未发现任何文件明确把 TP1–TP4、SDD21 或 CA 本体观察面与 R1-11 的 W→C 关联起来。 | 精确参考面、治具定义、去嵌边界和同版条款/表号。 |
| 怎样通过 | 拟合插损与类别上限比较；方程、频点、系数和上限不在本轮填写。 | 未检出 fitted insertion loss、ILdd fit 或 93A.3 的单条状态/落稿证据。 | 拟合方法是否已在 D3.3 正文落地、适用类别、判定频点、系数和限值。 |

## 3. 检索范围与方法

### 3.1 文件选择

- 选择 2026 年 7 月至 10 月的 P802.3dj TF 公开会议纪要和 chief editor 报告，覆盖 D3.1 生成、D3.2 生成、D3.3 生成及第三次 SA 复审后的流程。
- 另查 2026 年 11 月 IEEE 802.3 P802.3dj opening report，以及 2026-10-15 IEEE 802 LMSC Clause 12 report，作为 D3.3/RevCom 前后的公开状态交叉检查。
- 先打开正文 PDF，再对正文执行逐词检索；TF public index、邮件索引和页面只用于导航或确认文件是否公开，不把索引链接本身当作正文证据。
- 检索词（不区分大小写）逐份执行：R1-11、179.11.2、fitted insertion loss、ILdd fit、93A.3、cable assembly。另用 all comments resolved、closed comments、D3.2、D3.3、RevCom、No changes 等流程词定位聚合状态句。
- “cable assembly”在 chief editor 报告中命中时，仅标记为编辑职责目录命中；若没有 R1-11、179.11.2 或参数正文上下文，不计为关闭证据。
- 7 月纪要中出现的 “Mated Test Fixture Insertion Loss (Comment #149)” 是治具主题，和 CA 本体 R1-11 分开；不把它当作 fitted insertion loss 落稿。179B 治具 accounting（包括上一轮记录的 R2-55/R2-100 等）同样不与 R1-11 混同。

### 3.2 实际打开并检索的官方文件

下表只列本轮实际打开正文的文件。六个专题词的状态按“目标语义命中”记录；“职责目录命中”不是参数或状态证据。

| 文件（标题） | 文件日期/版本 | 官方 URL | 页数 | R1-11 | 179.11.2 | fitted insertion loss | ILdd fit | 93A.3 | cable assembly | 其他流程词与关键位置 |
|---|---|---|---:|---|---|---|---|---|---|---|
| IEEE P802.3dj Approved Meeting Minutes | 13 Jul 2026，July 2026 Session | [minutes_3dj_2607_approved.pdf](https://www.ieee802.org/3/dj/public/26_07/minutes_3dj_2607_approved.pdf) | 56 | 未命中 | 未命中 | 未命中目标短语；检索结果指向 “Mated Test Fixture Insertion Loss (Comment #149)” 噪声 | 未命中 | 未命中 | 未命中 | P23：all comments resolved；Motion #5 批准 D3.2 及 closed comments |
| July 2026 Chief Editor’s Report, P802.3dj D3.1 | July 2026 | [brown_3dj_01_2607.pdf](https://www.ieee802.org/3/dj/public/26_07/brown_3dj_01_2607.pdf) | 8 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 仅 P1 编辑职责目录（Clause 179/xBASE-CR），非状态句 | P3：created D3.1、307 comments；P6：resolve all、generate D3.2 |
| 802.3dj D3.1 Comment Resolution – Electrical Topics | July 2026 | [ran_3dj_01_2607.pdf](https://www.ieee802.org/3/dj/public/26_07/ran_3dj_01_2607.pdf) | 7 | 未命中 | 未命中 | 未命中目标 CA 语义 | 未命中 | 未命中 | 未命中 | P3–P6 只讨论 MTF/ERL/modal ERL 和 179B 治具层级；不是 R1-11 |
| IEEE P802.3dj Approved Meeting Minutes | 9–10 Sep 2026，September Session | [minutes_3dj_2609_approved.pdf](https://www.ieee802.org/3/dj/public/26_09/minutes_3dj_2609_approved.pdf) | 24 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | P13：all comments resolved、Motion #3 生成 D3.3；P16：请求 RevCom 条件批准 |
| Chief Editor’s Report, P802.3dj D3.2 | 8 Sep 2026 | [brown_3dj_01_2609.pdf](https://www.ieee802.org/3/dj/public/26_09/brown_3dj_01_2609.pdf) | 8 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 仅 P1/P2 编辑职责目录，非状态句 | P3：created D3.2、185 comments；P6：resolve all、generate D3.3 |
| Unapproved Minutes – 14 Oct 2026 Electronic Meeting | 14 Oct 2026（文件于 15 Oct 公开） | [minutes_3dj_261014_unapproved.pdf](https://www.ieee802.org/3/dj/public/26_1014/minutes_3dj_261014_unapproved.pdf) | 5 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | P2：comment resolution 9:45–9:58；Motion #1 批准 responses to closed comments；随后说明 RevCom 流程 |
| Chief Editor’s Report, P802.3dj D3.3 | 12 Oct 2026 | [brown_3dj_01_261014.pdf](https://www.ieee802.org/3/dj/public/26_1014/brown_3dj_01_261014.pdf) | 8 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 仅 P1 编辑职责目录，非状态句 | P3：D3.3、第三次 SA 复审 8 comments 且 all out of scope；P6：若无实质改动则交 IEEE SA Editorial staff |
| IEEE P802.3dj Task Force Opening Report（IEEE 802.3 November Plenary） | 9 Nov 2026 | [1126_3dj_open_report.pdf](https://www.ieee802.org/3/minutes/nov26/1126_3dj_open_report.pdf) | 8 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | P2：Resolved 185 Comments；Addressed 8 Comments (All out of scope)；P5：D3.3 anticipated ratification |
| IEEE P802.3dj Clause 12 report（PDF） | 15 Oct 2026 | [pdf0jWlAlkt4_.pdf](https://www.ieee802.org/email/stds-802-lmsc/pdf0jWlAlkt4_.pdf) | 2 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | P1：conditional approval to proceed to RevCom；P2：No changes have been made；无单条评论 |
| [802-LMSC] IEEE P802.3dj Clause 12 report（HTML 邮件） | 15 Oct 2026 | [msg01281.html](https://www.ieee802.org/email/stds-802-lmsc/msg01281.html) | HTML | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | 未命中 | lines 15–29 汇总 recirculation complete、97% approval、No changes、无新有效 disapprove |

> **逐词检索说明**：表中“未命中”是对该文件正文的目标短语检索结果；它不是对未公开文件的推断。7 月纪要的插损检索结果仅落在治具演示标题，9 月/10 月 chief editor 报告的 cable assembly 命中仅是编辑分工目录。二者都不改变 R1-11 的“未检出”结论。

### 3.3 只作导航、没有当作正文证据的页面

- [P802.3dj public root](https://www.ieee802.org/3/dj/public/)
- [July 2026 TF index](https://www.ieee802.org/3/dj/public/26_07/index.html)
- [September 2026 TF index](https://www.ieee802.org/3/dj/public/26_09/index.html)
- [14 October 2026 TF index](https://www.ieee802.org/3/dj/public/26_1014/index.html)
- [November 2026 IEEE 802.3 plenary index](https://www.ieee802.org/3/minutes/nov26/index.html)

这些页面用于定位会议纪要、chief editor 报告和 opening report；索引列出文件不等于已经核读文件正文。14 October 页面列出 unapproved minutes、motions/strawpolls 和 chief editor report；November 页面列出 P802.3dj opening report，未列出 P802.3dj closing report。

## 4. 命中/未命中分析

### 4.1 明确的整体流程句子

以下是本轮实际打开的官方正文中的短引。每句都只证明聚合流程，不证明 R1-11 的单条状态。

| 来源/页 | 原文短引 | 能证明什么 | 不能证明什么 |
|---|---|---|---|
| July Approved Minutes，P23 | “Chief Editor noted that all comments were resolved.” | 当次会议记录认为该阶段应处理的评论整体完成；随后 Motion #5 批准 responses to closed comments，并批准从 D3.1 生成 D3.2。 | 没有列出每条评论；不证明 R1-11 已闭合，也不改变上一轮已见的 R1-11 W。 |
| July Approved Minutes，P23 | “Approves generation of D3.2 from D3.1 and approved responses to closed comments” | D3.2 生成流程的 TF 决议。 | 不提供 R1-11、179.11.2 或 CA 插损正文差异。 |
| September Approved Minutes，P13 | “Chief Editor noted that all comments were resolved.” | 9 月评论处理的聚合完成状态。 | 不给出 R1-11 的条目号、状态列或关闭票据。 |
| September Approved Minutes，P13 | “Approves responses to closed comments” / “Approves generation of D3.3 from D3.2 and approved responses to closed comments” | 由 D3.2 加已批准答复生成 D3.3 的 TF 决议。 | 不证明 D3.1 R1-11 的 W 已转 C，也不证明 CA-B 参数行已落稿。 |
| October Unapproved Minutes，P2 | “Approves responses to closed comments” | 14 October 会议批准其所称 closed comments 的答复，并进入 RevCom 送审流程概览。 | 不点名任何 R1-11/179.11.2；不能从“closed comments”集合外推单条。 |
| October Chief Editor’s Report，P3、P6 | “all comments are out of scope” 以及 “Otherwise … Pass the draft, along referred editorial comments, to IEEE SA Editorial staff for publication. … The task force is done!!” | D3.3 第三次 SA 复审的 8 条评论被编辑团队标为超出范围；报告提出无实质改动时移交 IEEE SA 编辑出版的流程。 | 不说明早期 W 条目是否在 D3.3 正文中落实；不提供 Clause 179 的表行、脚注或拟合系数。 |
| November P802.3dj Opening Report，P2 | “Resolved 185 Comments” / “Addressed 8 Comments (All out of scope)” | 11 月开场材料的整体计数与 10 月 8 条评论的范围判断。 | 计数没有 R1-11 映射；不能把 185 或 8 外推为 R1-11 C。 |
| IEEE 802 LMSC Clause 12 report，P1–P2 | “The recirculation balloting is complete” 及 “No changes have been made.” | 条件批准报告称第三次复审完成、第四次不需要，且该轮没有改稿。 | “No changes”没有说明 R1-11 的历史 W 是否已经 C，也不替代 D3.3 正文或逐条状态表。 |

### 4.2 7 月治具主题的排除

7 月 electrical-topic 演示在 P3–P6 讨论 MTF 的 ERL/modal ERL、179B 层级和治具术语；7 月 TF 纪要 P9 还记录 “Mated Test Fixture Insertion Loss (Comment #149)” 及 R1-149 的撤回。它们是治具/MTF 讨论，不是 R1-11 的 CA 本体 fitted insertion loss 状态。因而：

- 不把 #149、#31 或 179B 的治具 accounting 当作 R1-11；
- 不把 #238、R2-55、R2-100 等上一轮已分离的 179B 治具条目并入 CA 本体；
- 不由“出现 insertion loss 词”推导 93A.3 或 ILdd fit 已在 D3.3 落稿。

### 4.3 11 月之后的公开记录边界

- 11 月 IEEE 802.3 plenary index 的 P802.3dj 区域列出 opening report；本轮实际打开该报告，没有发现 R1-11 或 CA 插损词。
- 10 月 14 日 TF 纪要记录后续 TF 会议取消；10 月 chief editor 报告亦将“无实质改动时交 IEEE SA Editorial staff”列为流程末端。因而本轮没有找到更晚的、点名 R1-11 的公开 TF minutes/editor report。
- 这不是“内部已经关闭”或“内部仍未关闭”的判断，只是“截至本轮可合法公开检索的会议/编辑文件未检出单条状态迁移”。

## 5. 与上一轮评议 PDF 结论的衔接

上一轮已完成的结论保持不变：

- D3.1 R1-11：ACCEPT IN PRINCIPLE；Response Status 为 W；
- D3.1 的 W 与后续 D3.2/D3.3 的整体 closed comments 计数分开记录；
- D3.2 的 R2-55/R2-100 是 179B 治具 accounting，不与 CA 本体 R1-11 混同；
- D3.2/D3.3 公开评议答复索引和已查 PDF 未提供 Table 179-16 表行的同版确认；
- D3.3 索引列出的 final responses 不是本轮 TF 会议/编辑正文证据，本轮没有把索引或先前评议答复重写成 D3.3 正文证据。

本轮新增的是**负证据链**：从 D3.1 之后的 TF 纪要、chief editor 报告、D3.3 后状态报告中，仍未检出 R1-11/179.11.2 的 W→C 或 fitted insertion loss/ILdd fit/93A.3 的明确落稿句。因而台账应继续写：

> **last publicly observed status = W；TF 会议/编辑状态公开记录未检出明确关闭。**

这里的“未检出”是检索结论，不是对 IEEE 内部状态的推断。

## 6. 本轮逐项结论

| 核查项 | 结论 | 证据等级 |
|---|---|---|
| R1-11 是否在 D3.1 后被明确改为 Closed/C | **未检出** | 官方公开 TF/编辑文件逐词负检索；没有单条状态句 |
| 179.11.2 是否在后续会议/编辑报告中被点名 | **未检出** | July、September、October minutes/reports、November opening report、Clause 12 report 均未命中 |
| cable assembly 是否有后续状态更新 | **仅见编辑职责目录命中** | September/October chief editor P1/P2 列 Clause 179/xBASE-CR cable assembly；非评论状态 |
| fitted insertion loss / ILdd fit / 93A.3 是否在后续状态文件中出现 | **未检出** | 各文件均无目标语义命中；治具插损标题不属于 CA 本体 |
| D3.1→D3.2→D3.3 的整体评论处理是否推进 | **已见官方整体流程证据** | July、September、October minutes/editor reports；但不可映射 R1-11 |
| 第三次 SA 复审后是否还有公开 TF/编辑单条记录 | **本轮未检出** | October TF 页面后未见更晚 P802.3dj TF closing/editor 文件；November 仅 opening report |

## 7. 未核实清单

以下项目本轮保持未核实，不填任何数字：

1. D3.3 正文中 Clause 179 的精确子条款、表号、CA-B 行和全部脚注。
2. R1-11 答复中的编辑要求是否真的进入 D3.3 正文；需要合法公开的同版 D3.3 正文、官方 redline/editorial change record 或可公开的逐条闭合台账才能关闭。
3. 179.11.2 对 fitted insertion loss 的最终措辞，以及它是否直接、间接或仅经评议答复引用 93A.3。
4. fitted insertion loss 的方程、系数、频率归一化、判定频点、CA-B 上限或公共下限。
5. CA-B 的正式类别定义、TP1–TP4 参考面、连接器/治具边界和去嵌规则。
6. “No changes have been made”在 Clause 12 报告中的范围只描述第三次复审后的稿件变化，不能作为 R1-11 历史状态证明；若要关闭该疑点，需要逐条状态表或同版正文差异。
7. 公开索引中未列出的后续 P802.3dj closing/editor 文件（若 IEEE 802 后续补档，应重新逐份打开并按同六个词检索）。
8. 本轮未将任何付费、会员限定或非官方托管的规范文本副本作为证据。

## 8. 下一小步（只建议，不展开）

**暂停 R1-11 关闭子线**：等待合法公开的 D3.3 正文、正式出版前后的 IEEE 官方编辑差异记录或公开逐条状态表，再做“R1-11 W→C + 179.11.2/CA-B 正文落实”的一对一核对。

路线图第 2 项内可做的下一小步建议为二选一：

- **入口 A：** 核查 COM/ERL 与 CA fitted insertion loss 判据的交叉引用关系，只画“测谁—激励—观察面—判据”的关系图，不填数；
- **入口 B：** 核查 CA 类别定义与 TP1–TP4/连接器/治具边界，只整理规范地图和证据缺口，不判主机或产品合规。

## 9. 来源清单

### 9.1 IEEE 802.3 / P802.3dj 官方公开材料

1. [P802.3dj public root](https://www.ieee802.org/3/dj/public/)（导航页，不作为正文证据）
2. [July 2026 TF index](https://www.ieee802.org/3/dj/public/26_07/index.html)（导航页）
3. [July 2026 Approved Meeting Minutes](https://www.ieee802.org/3/dj/public/26_07/minutes_3dj_2607_approved.pdf)，56 pp；P23 的 D3.2 聚合流程和 P9 的 MTF 插损演示记录
4. [July 2026 Chief Editor’s Report, P802.3dj D3.1](https://www.ieee802.org/3/dj/public/26_07/brown_3dj_01_2607.pdf)，8 pp；P1 编辑职责，P3/P6 草案活动/目标
5. [July 2026 D3.1 Comment Resolution – Electrical Topics](https://www.ieee802.org/3/dj/public/26_07/ran_3dj_01_2607.pdf)，7 pp；P3–P6 仅为 MTF/ERL/modal ERL/179B 治具语境
6. [September 2026 TF index](https://www.ieee802.org/3/dj/public/26_09/index.html)（导航页）
7. [September 2026 Approved Meeting Minutes](https://www.ieee802.org/3/dj/public/26_09/minutes_3dj_2609_approved.pdf)，24 pp；P13 的 all comments resolved、D3.3 生成决议，P16 的 RevCom 条件批准请求
8. [September 2026 Chief Editor’s Report, P802.3dj D3.2](https://www.ieee802.org/3/dj/public/26_09/brown_3dj_01_2609.pdf)，8 pp；P1/P2 编辑职责，P3/P6 D3.2→D3.3 活动和目标
9. [14 October 2026 TF index](https://www.ieee802.org/3/dj/public/26_1014/index.html)（导航页）
10. [14 October 2026 Unapproved Meeting Minutes](https://www.ieee802.org/3/dj/public/26_1014/minutes_3dj_261014_unapproved.pdf)，5 pp；P2 closed comments 决议和 RevCom 流程概览
11. [October 2026 Chief Editor’s Report, P802.3dj D3.3](https://www.ieee802.org/3/dj/public/26_1014/brown_3dj_01_261014.pdf)，8 pp；P3 第三次 SA 复审 8 条评论，P6 移交 IEEE SA Editorial staff 的条件
12. [November 2026 IEEE 802.3 minutes index](https://www.ieee802.org/3/minutes/nov26/index.html)（导航页；列出 P802.3dj opening report，未列出 P802.3dj closing report）
13. [November 2026 P802.3dj Task Force Opening Report](https://www.ieee802.org/3/minutes/nov26/1126_3dj_open_report.pdf)，8 pp；P2 整体评论计数，P5 时间线
14. [IEEE 802 LMSC Clause 12 report（HTML）](https://www.ieee802.org/email/stds-802-lmsc/msg01281.html)，15 Oct 2026；lines 15–29 的 RevCom 条件流程摘要
15. [IEEE 802 LMSC Clause 12 report（官方 PDF）](https://www.ieee802.org/email/stds-802-lmsc/pdf0jWlAlkt4_.pdf)，15 Oct 2026，2 pp；P1–P2 的 recirculation、No changes 和 invalid comments 说明
16. [D3.3 Final Responses Posted（官方邮件，仅作导航）](https://www.ieee802.org/3/B400G/email/msg02021.html)，14 Oct 2026；说明 final response reports 已公开，不替代本轮 TF/编辑正文检索
17. [Unapproved Minutes – 14 Oct 2026（官方邮件，仅作导航）](https://www.ieee802.org/3/B400G/email/msg02025.html)，15 Oct 2026；指向 14 Oct minutes 页面，不替代正文

### 9.2 公开二手总结

本轮未采用公开二手总结作为状态结论，也未用二手来源替代 IEEE 官方正文。若后续使用二手导航材料，须单独标注“公开二手总结”、给出链接，并与同版 IEEE 官方文件交叉核对；二源不一致时保留“存疑”标记。
