# IEEE 802.3dj 一致性测试专题
## Step 2.3：D3.0 Comment #168 后续落实核查

- **文件名**：`step2-d33-168-implementation-check.md`
- **规范基线**：IEEE P802.3dj/D3.3（Draft / Active PAR；最终批准与出版状态仍按 IEEE SA 官方项目记录核对）
- **范围**：只核查 D3.0 Comment #168 的后续编辑落实，以及 Annex 93A normative 标注的证据一致性。
- **不做**：不核对 CA-B 最终限值、不重算 fitted insertion loss、不开展测量、不推进路线图第 2 项以外的内容。
- **资料边界**：仅使用 IEEE 802.3 工作组公开区及 IEEE SA 官方公开页面；不访问或绕过会员/付费全文。

---

## 1. 本轮结论摘要

| 核查项 | 状态 | 本轮结论 |
|---|---|---|
| #168 要求 1：Table 179-16 中 `ILdd` 改为 `ILdd fit` | **D3.1 / D3.2 / D3.3：未见足以关闭的直接落实证据** | D3.0 答复明确要求改表；D3.1 R1-11 证明 179.11.2 已出现新的 fitted-IL shall 要求，但没有直接展示 Table 179-16 的最终 CA-B 行。D3.2、D3.3 的公开评论答复未检出该表行的确认记录。 |
| #168 要求 2：179.11.2 正文同步改为 `ILdd fit` | **D3.1：已见落实证据；D3.2 / D3.3 最终状态：未见直接证据** | D3.1 R1-11 明确称 D3.1 已有“new normative shall-requirement for cable assembly fitted insertion loss (added per comment I-168)”，并定位 179.11.2。 |
| #168 要求 3：增加 93A.3 fitted insertion loss calculation 引用 | **D3.1：已见落实证据；D3.2 / D3.3 最终状态：未见直接证据** | 同一 R1-11 明确称该要求“uses the 93A.3 procedure”。D3.2、D3.3 公开评议记录未检出对该引用句法的直接复核。 |
| D3.1 R1-11 参数核查 | **已见 D3.1 草案参数及评议答复；非 D3.3 最终参数确认** | R1-11 对 D3.1 的拟合参数提出质疑，答复为 ACCEPT IN PRINCIPLE，但 Response Status 为 W（Written），不是 C（Closed）。 |
| D3.2 之后是否再次改动同一要求 | **未见直接证据** | D3.2 final responses 中检索到 Clause 179B 治具插损处理的独立讨论，但未检出 Clause 179.11.2、`ILdd fit` 或 `93A.3` 的后续评议条目。 |
| D3.3 是否最终落实 | **未见可公开核验的最终正文证据** | D3.3 评论目录有最终答复文件，但该文件仅两页，未包含 Clause 179.11.2 或 `ILdd fit` 相关条目；这不能代替 D3.3 正文逐字核对。 |
| Annex 93A 是否由 IEEE SA 官方公开目录确认 normative | **官方公开页面未能确认** | IEEE SA 802.3bj 书目页确认标准身份与出版信息，但公开页面没有展示 Annex 93A 的目录标注。IEEE SA 手册说明规范性附录的标注规则，不证明 802.3bj 的 Annex 93A 实际采用了该标注。上一版该断言应降为待核对。 |

**核心结论：** #168 的编辑方向已在 D3.1 形成可直接引用的落实证据：179.11.2 出现 fitted insertion loss 的规范性 shall 要求，并采用 93A.3 procedure。但 D3.1 R1-11 的答复仍为 Written，且公开资料未提供 D3.3 Clause 179 正文或同版完整表格，因此不能宣布 D3.3 最终表行、正文和引用三项均已关闭。

---

## 2. 本轮边界与判据意识

本轮沿用此前 CR 线缆组件插损的四问，只记录本轮新增证据：

| 判据问题 | 沿用的对象/方法 | 本轮新核实内容 | 仍未核实 |
|---|---|---|---|
| 测谁 | CA-B 线缆组件 | D3.1 R1-11 明确其对象为 cable assembly fitted insertion loss | D3.3 最终 CA-B 类别定义及表格行 |
| 给什么激励 | 差分扫频，取得差分插损频率数据 | D3.1 R1-11 明确拟合计算依照 93A.3，并讨论拟合频率采样步进 | D3.3 最终输入数据频段、采样与预处理 |
| 在哪观察 | 线缆组件两端参考面 TP1 至 TP4 | 本轮没有新增 D3.3 参考面证据 | D3.3 最终图号、参考面定义和治具处理 |
| 怎样通过 | fitted insertion loss 与组件类别要求比较 | D3.1 179.11.2 已见 fitted-IL shall 要求；方法指向 93A.3 | D3.3 表号、CA-B 行、最终判定频点及上/下限 |

本轮没有产生新的产品通过判据，也没有取得可用于判定任何 CA-B 样品的测量数据。

---

## 3. 证据表：#168 的落实证据链

### 3.1 D3.0：原始编辑指令

**来源 E1｜D3.0 Initial SA ballot closed comments，Listed by ID，2026-05-12**

- 文件类型：IEEE 802.3dj 官方公开评议答复 PDF。
- 位置：Comment #168，PDF 第 28 页。
- Clause / Subclause：179 / 179.11。
- 状态：`ACCEPT IN PRINCIPLE`；Response Status `C`（Closed）。
- 原文关键句：

> In Table 179-16 and section 179.11.2 change Ildd to Ildd fit

答复：

> Implement the suggested remedy, adding a reference to the fitted insertion loss calculation in 93A.3, with editorial license.

链接：
https://www.ieee802.org/3/dj/comments/D3p0/8023dj_D3p0_closedcomments_id_260512.pdf#page=28

**证据意义：** 三项编辑要求的源头均明确：表格术语、179.11.2 正文术语、93A.3 计算方法引用。`ACCEPT IN PRINCIPLE` 表示接受该修改方向，但是否在后续草案中准确实施仍需查编辑结果。

### 3.2 D3.1：R1-11 直接确认正文已出现 fitted-IL shall 要求

**来源 E2｜D3.1 First SA recirculation ballot comments，Final Responses Listed by ID，2026-07-16**

- 文件类型：IEEE 802.3dj 官方公开评议答复 PDF。
- 位置：Comment R1-11，PDF 第 4 页（文件页码显示 Page 4 of 88）。
- Clause / Subclause：179 / 179.11.2。
- Comment Type：TR。
- Comment Status：A（Accepted）。
- Response：`ACCEPT IN PRINCIPLE`。
- Response Status：`W`（Written），不是 `C`（Closed）。
- 原文关键句（评论对 D3.1 现状的描述）：

> A new normative shall-requirement for cable assembly fitted insertion loss (added per comment I-168) computes the value using the 93A.3 procedure

评论随后指出 D3.1 正文的 Editor's note 说 I-168 resolution 未给出拟合参数，编辑从 178A.1.3 推断参数；评论者认为该推断未经确认，并指出另一个拟合 IL 计算位置采用不同的最低频率。

答复关键句：

> The frequency step Δf is required for the calculation of the fitted insertion loss in 93A.3.

以及：

> For cable assemblies, the D3.1 values ... enable capturing ripple in the ILdd due to reflections between the ends of the cable.

答复还说明测试夹具 FOM_ILD 是另一处 fitted insertion loss，应该另外指定频率步进，并要求在 179B.4.1 增加相应步进说明。

链接：
https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_final_id.pdf#page=4

**证据意义：**

1. D3.1 的 179.11.2 已出现按 I-168 增加的 fitted insertion loss shall 要求。
2. 该要求明确使用 93A.3 procedure。
3. 评议者质疑拟合参数的来源与一致性；答复认为 D3.1 参数可辩护，并说明步进选择的技术理由。
4. 该答复状态仍为 W（Written），不能写成已 Closed。
5. R1-11 讨论的 D3.1 参数不是 D3.3 最终参数，本文件不把它们提升为 D3.3 限值或方法参数。

### 3.3 D3.2：公开最终评议答复中未检出对 179.11.2 / ILdd fit / 93A.3 的直接再审

**来源 E3｜D3.2 Second SA recirculation ballot comments，Final Responses Listed by ID，2026-09-15**

- 文件类型：IEEE 802.3dj 官方公开评议答复 PDF。
- 文件范围：D3.2 第二轮 SA recirculation ballot final responses。
- 检索项：`179.11.2`、`ILdd`、`ILdd fit`、`fitted insertion loss`、`93A.3`。
- 结果：未检出针对 Clause 179.11.2 fitted cable assembly insertion loss 的直接评论或答复条目。

链接：
https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_comments_final_id.pdf

D3.2 文件确实包含 Clause 179B 测试治具参考插损处理的评论，例如 R2-55、R2-100，但这是**治具参考插损 accounting**，不是 CA 本体的 179.11.2 fitted insertion loss。

其中 R2-55 原文指出：

> In D3.1 the insertion-loss accounting sentences in 179B.2.1 and 179B.3.1 were identical and non-normative

答复最终要求：

> In 179B.3.1, change "shall be accounted for" to "are to be accounted for".

R2-100 对实际治具与参考治具差异的进一步处理建议被拒绝，理由是没有共识修改。

位置：D3.2 Final Responses PDF 第 22–33 页附近，R2-55 / R2-100。

**证据意义：** D3.2 评议答复显示治具 accounting 文字仍有独立修改，但没有发现它重新打开或撤销 D3.1 的 179.11.2 fitted insertion loss 要求。由于这是“未检出”，不能反向证明 D3.2 正文中每一处文字都已保持不变。

### 3.4 D3.3：最终答复列表未提供 Clause 179 的直接确认

**来源 E4｜D3.3 Final Responses Listed by ID，2026-10-14**

- 文件类型：IEEE 802.3dj 官方公开评议答复 PDF。
- 文件长度：2 页。
- 检索项：`179.11.2`、`ILdd fit`。
- 结果：未检出相关条目。

链接：
https://www.ieee802.org/3/dj/comments/D3p3/8023dj_D3p3_comments_final_id.pdf

IEEE 802.3dj 官方评论索引将该文件列为 Draft 3.3 Final Responses，日期为 2026-10-14：

https://www.ieee802.org/3/dj/comments/index.html

**证据意义：** D3.3 final response 文件没有给出针对该要求的最终评论答复。它不能代替 D3.3 草案正文，也不能证明 Table 179-16 最终表行的具体拼写、CA-B 行和脚注。

---

## 4. #168 三项编辑要求逐行比对

| #168 要求 | D3.0 指令 | D3.1 公开证据 | D3.2 公开证据 | D3.3 公开证据 | 当前结论 |
|---|---|---|---|---|---|
| 1. Table 179-16：`ILdd` → `ILdd fit` | 明确要求修改表格 | R1-11 证明 179.11.2 已出现 fitted-IL shall 要求，但没有直接展示 Table 179-16 最终行 | 未检出直接相关条目 | D3.3 final responses 未检出；未取得可核验的最终表格行 | **未见足以关闭的表格落实证据** |
| 2. 179.11.2 正文：`ILdd` → `ILdd fit` | 明确要求同步修改正文 | R1-11 明确称 D3.1 有 “new normative shall-requirement for cable assembly fitted insertion loss (added per comment I-168)” | 未检出重新修改或撤销该要求的直接条目 | final responses 无直接条目；最终正文未核验 | **D3.1 已见落实；D3.3 最终状态未见直接证据** |
| 3. 增加 93A.3 fitted insertion loss calculation 引用 | 明确要求增加引用 | R1-11 明确写 “using the 93A.3 procedure” | 未检出重新修改或撤销该引用的直接条目 | final responses 无直接条目；最终正文措辞未核验 | **D3.1 已见方法引用；D3.3 最终句法未见直接证据** |

### 4.1 不应使用的推断

以下推断均不成立：

- “D3.1 R1-11 已经出现 fitted-IL shall，所以 D3.3 Table 179-16 必然已经改好。”
- “D3.2 没有相关评论，所以 D3.2 一定没有改动。”
- “D3.3 final responses 没有相关评论，所以 D3.3 正文一定保留 D3.1 原文。”
- “R1-11 的 ACCEPT IN PRINCIPLE 等同于 Response Status CLOSED。”
- “D3.1 中出现的拟合频段和采样步进就是 D3.3 最终要求。”

本轮只对公开证据实际显示的内容作判断。

---

## 5. D3.1 之后是否又有改动

### 5.1 与 CA 本体 fitted insertion loss 直接相关

| 阶段 | 条目 | 主题 | 公开答复 | 本轮判断 |
|---|---|---|---|---|
| D3.0 | I-168 | Table 179-16 与 179.11.2 的 ILdd 改为 ILdd fit，并引用 93A.3 | ACCEPT IN PRINCIPLE / C | 源头编辑指令已确认 |
| D3.1 | R1-11 | 179.11.2 fitted-IL shall 的拟合频率参数及编辑注释 | ACCEPT IN PRINCIPLE / W | D3.1 已有拟合要求和 93A.3 procedure；参数答复未 Closed |
| D3.2 | 无检出的 179.11.2 / ILdd fit / 93A.3 条目 | 未发现对 CA 本体拟合插损的再次修改 | 无直接条目 | 未见再次修改证据 |
| D3.3 | final responses 文件无相关条目 | 未检出对该要求的最终评论答复 | 无直接条目 | D3.3 正文仍待核对 |

### 5.2 不要混入的治具条目

D3.1 / D3.2 还涉及 Clause 179B 的 fixture fitted insertion loss、reference insertion loss accounting 等问题。

这些条目与 CA 本体的 179.11.2 不是同一个被测对象：

- **CA 本体**：线缆组件自身，判定量是 cable assembly fitted insertion loss。
- **测试治具**：HCB / MCB 或 mated test fixture，讨论的是实际治具与参考治具之间的差异、FOM_ILD 或其 accounting。

D3.2 R2-55 对 179B.3.1 的 `shall be accounted for` 提出规范强度不一致问题，答复改回 `are to be accounted for`。D3.2 R2-100 对提供参考 S 参数模型的建议被拒绝。

这两项均不构成撤销或改变 #168 对 CA 本体拟合插损要求的证据。

### 5.3 R1-11 的关键参数争议如何记录

R1-11 公开答复讨论了 D3.1 179.11.2 中的拟合参数，并说明为何使用更细的频率步进以捕捉线缆两端反射产生的 ILdd ripple。

但 R1-11 同时指出，编辑曾从 178A.1.3 推断拟合参数，而 178A.1.3 的 sweep 范围不等于 93A.3 的拟合参数；D3.1 另一个拟合 IL 位置也有不同的最低频率。

因此应将这组参数仅记为：

> **D3.1 草案参数及 R1-11 讨论对象，不作为 D3.3 最终参数。**

本文件不重复填写这些参数作为 D3.3 限值，不以它们关闭 V05、V06、V07、V09 或 V10。

---

## 6. Annex 93A 的 normative 标注核查

### 6.1 IEEE SA 官方公开页面能确认什么

**来源 E6｜IEEE SA 官方标准目录：IEEE 802.3bj-2014**

https://standards.ieee.org/ieee/802.3bj/5551/

官方页面公开文字包括：

> IEEE 802.3bj-2014

> IEEE Standard for Ethernet Amendment 2: Physical Layer Specifications and Management Parameters for 100 Gb/s Operation Over Backplanes and Copper Cables

以及标准范围说明：

> 100 Gb/s Physical Layer (PHY) specifications and management parameters for operation on electrical backplanes and twinaxial copper cables are added by this amendment to IEEE Std 802.3-2012.

官方页面还列出 Board Approval 和 Published 日期。

**但该公开目录页面没有显示 802.3bj-2014 的完整目录，也没有显示 Annex 93A 的标题行或 `(normative)` 标注。**

因此，不能将这张官方书目页引用为“官方页面明确证明 Annex 93A normative”。

### 6.2 IEEE SA 官方规范编写规则能确认什么

**来源 E7｜IEEE SA Standards Board Operations Manual，Clause 8.1.3**

https://standards.ieee.org/about/policies/opman/sect8/

官方原文：

> Normative annexes are official parts of the standard that are placed after the body of the standard for reasons of convenience or to create a hierarchical distinction.

以及：

> A normative annex shall be referred to as such (Annex A, Annex B, etc.) in its title, the table of contents, and the text.

该规则说明：如果一个附录是规范性的，其标题、目录和正文应明确标注 normative。

但该规则**不能证明某个具体标准的 Annex 93A 实际标注为 normative**。

### 6.3 IEEE SA 官方 Clause 6 规则

**来源 E8｜IEEE SA Standards Board Operations Manual，Clause 6.4**

https://standards.ieee.org/about/policies/opman/sect6/

官方原文：

> Normative material is information that defines conformance to, or is needed to implement, either mandatory or optional portions of the standard.

该页面还区分了 table notes 与 table footnotes 的规范效力。

它是解释规范性材料的一般规则，不是 802.3bj Annex 93A 的专属目录证据。

### 6.4 本轮结论及修订建议

**结论：IEEE SA 官方公开目录页没有提供足以确认 Annex 93A normative 标注的目录原文。**

因此，上一轮文档中以下断言应降级：

- V08 行中“93A.3 是 IEEE Std 802.3bj-2014 Annex 93A 的规范性部分”；
- 第 3.1 节中“附录性质：normative（规范性）”。

建议暂时不要保留无保留的 normative 断言。以下两句可以直接替换。

**替换句 1：V08 摘要行**

原句：

> 93A.3 是 IEEE Std 802.3bj-2014 Annex 93A 的规范性部分，早于 802.3ck。

建议替换为：

> 93A.3 的公开工作组资料指向 IEEE Std 802.3bj-2014 Annex 93A；其在 802.3bj-2014 官方目录中的 normative / informative 标注，本轮未能通过 IEEE SA 官方公开目录核实，暂列待核对。该方法的年代早于 802.3ck-2022。

**替换句 2：第 3.1 节附录性质**

原句：

> 附录性质：normative（规范性）。

建议替换为：

> 附录性质：待核对。IEEE SA 官方公开书目页未显示 Annex 93A 的目录标注；依据 IEEE SA Standards Board Operations Manual，规范性附录应在标题、目录和正文明确标注为 normative，但本轮未取得 802.3bj-2014 的 IEEE 官方公开目录页面来确认其实际标注。

不引用、也不建议把非 IEEE 托管的标准全文副本链接入库作为正式证据。

---

## 7. V01 / V02 / V04 / V08 状态更新

| 项目 | 更新状态 | 已有证据 | 剩余关闭条件 |
|---|---|---|---|
| V01：D3.3 精确子条款 | **部分关闭** | D3.0 I-168 位于 179.11；D3.1 R1-11 直接指向 179.11.2 | D3.3 正文或官方编辑差异记录确认最终子条款编号和文本 |
| V02：组件插损参数表 | **部分关闭** | D3.0 I-168 明确要求改 Table 179-16；D3.1 R1-11 证明正文 fitted shall 已存在 | D3.3 同版 Table 179-16（或最终新表号）完整表头、CA-A/B/C/D 行、共享上下限行和全部脚注 |
| V04：CA-B 类别定义 | **部分关闭** | 前序 D2.2 公开编辑材料记录 CA-B 类别及预期 reach 背景 | D3.3 最终类别定义和适用条件；本轮没有新证据 |
| V08：93A.3 拟合方法引用 | **部分关闭，证据增强** | D3.0 I-168 要求增加引用；D3.1 R1-11 明确称 179.11.2 shall requirement 使用 93A.3 procedure | D3.3 最终正文引用句法、规范效力、参数适配；Annex 93A 的 normative 标注仍待官方目录核实 |

### 7.1 其他待核对项状态

| 编号 | 事项 | 本轮状态 |
|---|---|---|
| V05 | D3.3 判定频点 | 待核对；不把 D3.1 参数提升为 D3.3 参数 |
| V06 | D3.3 CA-B 上限 | 待核对 |
| V07 | D3.3 公共下限 | 待核对 |
| V09 | D3.3 拟合方程及系数 | 待核对 |
| V10 | D3.3 拟合频段与采样间隔 | 待核对 |
| V11 | 是否存在额外频段上限 | 待核对 |
| V12 | MCB 与参考治具定义 | 本轮未推进 |
| V13 | 治具差异处理 | 本轮只确认 D3.2 对 179B accounting 有独立修改；不扩展判定 |
| V14 | 端口与终接条件 | 本轮未推进 |
| V15 | 逐线对与方向要求 | 本轮未推进 |

---

## 8. 未核实清单

1. D3.3 Clause 179.11.2 的最终正文是否仍明确写出 fitted insertion loss shall requirement。
2. D3.3 Table 179-16 是否仍为最终表号。
3. D3.3 表格中 CA-A/B/C/D 行是否全部由 `ILdd` 改为 `ILdd fit`。
4. D3.3 表格的公共最小插损行是否保留、删除或改为 fitted quantity。
5. D3.3 表内类别说明、脚注和 ERL 例外是否发生变化。
6. D3.1 R1-11 的 Written response 是否在后续编辑记录中正式关闭。
7. D3.3 是否保留 D3.1 的拟合参数，是否重新定义频率单位、频段或采样间隔。
8. Annex 93A 在 IEEE Std 802.3bj-2014 官方目录中实际标注为 normative 还是 informative。
9. D3.3 对 93A.3 的最终引用是直接规范性引用、经 fitted insertion loss 定义间接引用，还是单纯交叉引用。
10. 本轮没有新证据可以关闭 CA-B 的 D3.3 判定频点、上限、下限或拟合系数。

---

## 9. 来源列表

### 9.1 IEEE 802.3 工作组官方公开材料

**E1｜D3.0 Initial SA ballot closed comments，2026-05-12**

https://www.ieee802.org/3/dj/comments/D3p0/8023dj_D3p0_closedcomments_id_260512.pdf#page=28

- PDF 第 28 页，Comment #168。
- 原始三项编辑指令及 ACCEPT IN PRINCIPLE / CLOSED 答复。

**E2｜D3.1 First SA recirculation ballot Final Responses Listed by ID，2026-07-16**

https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_final_id.pdf#page=4

- PDF 第 4 页，Comment R1-11。
- D3.1 已出现 fitted insertion loss shall requirement 的直接描述。
- 明确引用 93A.3 procedure。
- 答复 ACCEPT IN PRINCIPLE，Response Status W。

**E3｜D3.2 Second SA recirculation ballot Final Responses Listed by ID，2026-09-15**

https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_comments_final_id.pdf

- 重点检索 Clause 179B R2-55、R2-100。
- 这些是治具插损 accounting 相关问题，不是 CA 本体 179.11.2 fitted insertion loss 的直接改动。
- 未检出 `179.11.2`、`ILdd fit` 或 `93A.3` 的直接后续答复条目。

**E4｜D3.3 Final Responses Listed by ID，2026-10-14**

https://www.ieee802.org/3/dj/comments/D3p3/8023dj_D3p3_comments_final_id.pdf

- PDF 共 2 页。
- 未检出 Clause 179.11.2 或 ILdd fit 相关答复。

**E5｜P802.3dj Draft Comment Index**

https://www.ieee802.org/3/dj/comments/index.html

- Draft 3.1 Final Responses：2026-07-16。
- Draft 3.2 Final Responses：2026-09-15。
- Draft 3.3 Final Responses：2026-10-14。
- 用于核对各版评议答复文件的公开存在、类别和日期。

### 9.2 IEEE SA 官方公开资料

**E6｜IEEE SA 官方书目：IEEE 802.3bj-2014**

https://standards.ieee.org/ieee/802.3bj/5551/

- 确认标准正式名称、修订范围、Board Approval 和 Published 日期。
- 公开页面未显示 Annex 93A 的目录行，因此不能据此确认 normative 标注。

**E7｜IEEE SA Standards Board Operations Manual，Clause 8**

https://standards.ieee.org/about/policies/opman/sect8/

- 8.1.3 Normative annexes。
- 官方说明 normative annex 的定义，以及标题、目录、正文的标注要求。
- 这是一般规则，不是 802.3bj Annex 93A 的具体分类证明。

**E8｜IEEE SA Standards Board Operations Manual，Clause 6**

https://standards.ieee.org/about/policies/opman/sect6/

- 6.4.1 Normative and informative。
- 用于解释规范性材料的定义。
- 不作为 Annex 93A 实际标注的直接证据。

### 9.3 公开二手总结

本轮不需要引用公开二手总结来证明 #168 的落实状态或 Annex 93A 标注。关键结论均直接来自 IEEE 802.3 工作组公开评议答复或 IEEE SA 官方页面。

---

## 10. 本轮结论与下一小步

本轮能够把证据链推进到 D3.1：

- D3.0 I-168：明确要求 Table 179-16 和 179.11.2 使用 `ILdd fit`，并增加 93A.3 引用。
- D3.1 R1-11：直接确认 179.11.2 已有 fitted insertion loss 的规范性 shall 要求，并使用 93A.3 procedure。
- D3.1 R1-11 的答复状态仍为 Written，不能标为 Closed。
- D3.2 / D3.3 的公开评议答复中未找到同一 CA 本体参数行的后续直接确认。
- D3.3 最终表格和正文仍待合法可公开核验的同版正文或编辑差异证据。
- Annex 93A 的 normative 标注在上一版文档中证据过强，应按本文件第 6.4 节两句替换为待核对表述。

**下一步仍只做一件事：** 若能取得合法公开的 D3.3 Clause 179 正文或 IEEE 官方编辑差异记录，逐字核对 179.11.2 与 Table 179-16，关闭“表行、正文、93A.3 引用”三项中的剩余缺口；若无法取得，则继续保持“D3.1 已见、D3.3 未见直接证据”，不推断。


---

## 验收注（Mop Five，2026-12-13）

- D3.1 R1-11 已由 Mop Five 在官方评议 PDF 原文复核：Cl 179 / SC 179.11.2 / P448，Comment Type TR、Comment Status A、Response Status W、答复 ACCEPT IN PRINCIPLE，与本文一致；R1-11 所述 D3.1 拟合参数仅为草案讨论对象，未作为 D3.3 参数或限值采信。
- 第 6 节来源编号已与第 9 节对齐（E6/E7/E8），原文 §6 编号与 §9 重复冲突，验收时订正，内容未改。
- 第 6.4 节两处替换句已实际应用到 docs/step2-ca-b-row-93a3.md（V08 行与 3.1 节），Annex 93A 规范性断言降为待核对，两处口径对齐。
