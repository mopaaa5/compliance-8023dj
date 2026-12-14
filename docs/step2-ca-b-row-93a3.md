# IEEE 802.3dj 一致性测试专题
## Step 2.2：Clause 179 的 CA-B 参数行、表格脚注与 93A.3 拟合插损方法

- **建议路径**：`docs/step2-ca-b-row-93a3.md`
- **规范基线**：IEEE P802.3dj/D3.3（Draft / Active PAR；最终批准与出版待核对）
- **对象**：200GBASE-CR1 线缆组件，类别 CA-B
- **本轮边界**：只核对 Clause 179 的组件插损参数行、类别定义及 93A.3 引用关系；不推进其他测试项。
- **核对日期**：2026-12-12
- **证据原则**：只使用公开材料；不绕过 IEEE 付费或会员访问限制。工作组提案、评议答复和编辑报告不冒充规范正文。

---

## 1. 本小步结论摘要

| V 项 | 本轮状态 | 结论 |
|---|---|---|
| V01：D3.3 精确子条款 | **部分关闭** | D3.0 评论 #168 明确定位 Clause 179、179.11，且建议修改 179.11.2；D2.2 公开编辑材料也将组件插损挂在 179.11.2。D3.3 最终正文的精确子条款号仍待同版正文确认。 |
| V02：组件插损参数表 | **部分关闭** | D2.2 编辑材料明确展示 Table 179–16 的旧式结构、CA-A 至 CA-D 最大值行、共享最小值行及脚注。D3.0 #168 要求把 Table 179-16 中的 `ILdd` 改为 `ILdd fit`。但 D3.3 的最终表号、表头、CA-B 行及全部脚注未能从公开同版正文确认。 |
| V04：CA-B 类别定义 | **部分关闭** | D2.2 公开材料说明 CA-B 的预期 reach 为 1 m，但合规组件可以更长，长度本身不代表满足规范。它不是“长度等于 1 m”的硬性定义。D3.3 的正式类别定义及 CA-B 分类条件仍待核对。 |
| V08：93A.3 拟合方法引用关系 | **部分关闭** | D3.0 评论 #168 的正式答复明确要求实施修改，并增加对 93A.3 fitted insertion loss calculation 的引用。93A.3 的公开工作组资料指向 IEEE Std 802.3bj-2014 Annex 93A；其在 802.3bj-2014 官方目录中的 normative / informative 标注，2026-12-13 第五轮未能通过 IEEE SA 官方公开目录核实，暂列待核对（见 docs/step2-d33-168-implementation-check.md 第 6 节）。该方法的年代早于 802.3ck-2022。D3.3 正文最终采用直接 `shall` 引用、定义性引用还是编辑性交叉引用，以及参数是否适配，仍待核对。 |

### 本轮最重要的发现

**D3.0 的 I-168 并非只在会议讨论中提出拟合插损，而是获得 `ACCEPT IN PRINCIPLE / CLOSED` 的正式评论答复，并明确要求把 Table 179-16 与 179.11.2 的 `ILdd` 改为 `ILdd fit`，同时增加 93A.3 计算方法引用。**

但这不等于我们已经看到了 D3.3 的最终正文。特别是 D3.0 对另一项“拟合实际治具插损并修正参考治具差异”的提议（评论 #238）给出的答复是拒绝。因此，不能把“组件插损改用拟合量”扩大解释为“治具参考插损也必须拟合或去嵌重嵌”。

---

## 2. CA-B 参数行与表格脚注核对

### 2.1 可确认的历史表格结构：D2.2

IEEE 802.3dj Task Force 的 D2.2 电气编辑材料展示了：

**Table 179–16 — Cable assembly characteristics summary**

| Description | Reference | Value | Unit |
|---|---|---:|---|
| Insertion loss at 53.125 GHz, `ILdd` (max) — CA-A | 179.11.2 | 19 | dB |
| CA-B | 179.11.2 | 24 | dB |
| CA-C | 179.11.2 | 29 | dB |
| CA-D | 179.11.2 | 34 | dB |
| Insertion loss at 53.125 GHz, `ILdd` (min) | 179.11.2 | 16 | dB |
| Minimum cable assembly ERLᵃ | 179.11.3 | 8.25 | dB |
| Differential-mode to common-mode return loss, `RLcd` | 179.11.4 | Equation (179–20) | dB |
| Common-mode to common-mode return loss, `RLcc` | 179.11.5 | Equation (179–12) | dB |
| Minimum COM | 179.11.6 | 3 | dB |
| Channel signal to common-mode ratio, `SMCRCH` (min) | 179.11.7 | 20 | dB |

出处：D2.2 Electrical Track，November 2025，第 5 页（Comment #303 页，表格为该页右侧截图）；公开材料链接见来源 S1。Mop Five 验收补注：同一页编辑建议对 Comment #303 给出 AIP，拟把 `ILddCA,min` 改为 14 dB——上表 min 16 dB 是修改前的 D2.2 数值，进一步说明 V07 不能用旧表关闭。

**注意：上表是 D2.2 的历史表格内容，不是 D3.3 的最终参数表。** 其中数值仅用于描述旧版表格结构，本轮不将其作为 D3.3 限值，也不用于产品判定。

### 2.2 CA-B 行到底有哪些列

D2.2 表格采用四列：

1. `Description`：参数名称、适用类别和最大/最小属性被组合写在描述栏；
2. `Reference`：指向相应子条款；
3. `Value`：数值；
4. `Unit`：单位。

它**没有**采用常见的独立 `Parameter / Symbol / Min / Max / Units / Condition` 多列结构。CA-A、CA-B、CA-C、CA-D 是最大插损描述下的并列类别行；最小插损则是一个单独的共享行，并未在该表中按 CA-A/CA-B/CA-C/CA-D 分别列出。

D3.0 评论 #168 的建议是把表中的 `ILdd` 改为 `ILdd fit`。若编辑按答复实施，变化首先发生在**判定量的名称/含义**，而不只是把同一原始测量值换个标签。最终表头是否增加独立符号、上下限列或适用条件列，待 D3.3 正文核对。

### 2.3 CA-B 与其他类别如何并列

D2.2 公开表格把四个类别并列在同一个最大插损描述下：

- CA-A：类别独立的一行；
- CA-B：类别独立的一行；
- CA-C：类别独立的一行；
- CA-D：类别独立的一行。

这表明 CA-B 不是单独的一张表，也不是以主机类别 HL/HN/HH 直接替代的类别。主机类别和线缆组件类别在同一 Clause 179 的通道预算中有关联，但不是同一分类字段。

D2.2 另一份 Comment #233 提案曾建议调整 CA-A/CA-B 的插损分配。该提案说明当时有人认为两类组件在制造变差下较难满足，并建议调整预算；**提案本身不能证明修改已经被采纳**。后续 D2.2 编辑答复对相关 MCB 损耗分配修改记载为没有共识，不应把提案中建议的 CA-B 值写成已批准限值。来源 S2、S3。

### 2.4 脚注逐条解释

D2.2 Table 179–16 中可见两条脚注/说明：

**表内 Note（类别 reach 说明）**

> The expected cable assembly reach is 0.5 m for CA-A, 1 m for CA-B, 1.5 m for CA-C, and 2 m for CA-D. Compliant cable assemblies may be longer. The length of a cable assembly does not imply compliance to specifications.

解释：

- 它说明各类别的**预期 reach / 典型长度**；
- 它明确允许满足规范的组件长于该预期长度；
- 它明确禁止仅凭线缆长度推断合规；
- 它不改变插损测量参考面；
- 它不改变插损判定量；
- 它也不构成“CA-B 必须恰好 1 m”的定义。

因此，CA-B 的类别定义不能简化为“长度为 1 m”。长度是类别背景说明，不是单独的合规判据。

**脚注 a（ERL 豁免条件）**

> Cable assemblies with a COM greater than 4 dB are not required to meet minimum ERL.

解释：

- 它改变的是**最小 ERL 要求的适用条件**；
- 当线缆组件 COM 大于脚注规定条件时，免于满足该最小 ERL 要求；
- 它不改变插入损耗的参考面；
- 它不改变插入损耗的测量或拟合方法；
- 它不豁免插入损耗上限；
- 它不能移用为 CA-B 插损的例外条件。

本轮没有在同版 D3.3 正文中确认这两条脚注是否原样保留、是否重编号或是否改写。上述解释仅针对 D2.2 公开表格。

### 2.5 CA-B 类别定义：当前能说到哪里

目前公开证据支持的最窄表述是：

> 在 D2.2 公开材料中，CA-B 是线缆组件类别之一，预期 reach 为 1 m；规范同时明确合规组件可以更长，且长度本身不代表符合规范。

仍不能确认：

- D3.3 是否保留相同类别名称及完整类别体系；
- CA-B 是否由插损范围、host/channel budget、线缆结构或多个条件共同定义；
- CA-B 与具体 host class 的对应关系是否在 D3.3 有变化；
- 1 m 是典型设计长度、预算假设还是正式类别说明中的其他术语；
- CA-B 是否存在独立的最小插损条件，以及该条件是否继续使用原始插损而非拟合插损。

这些均列入待核对清单。

---

## 3. 93A.3 拟合插损引用关系核对

### 3.1 93A.3 出自哪里

可确认来源为：

- 标准：**IEEE Std 802.3bj-2014**；
- 文件性质：IEEE Std 802.3-2012 的 Amendment 2；
- 附录：**Annex 93A — Specification methods for electrical channels**；
- 附录性质：**待核对**（IEEE SA 官方公开书目页未显示 Annex 93A 的目录标注；规范性附录应在标题、目录和正文明确标注为 normative，但未取得 802.3bj-2014 的 IEEE 官方公开目录页面确认其实际标注，2026-12-13 第五轮核查，见 docs/step2-d33-168-implementation-check.md 第 6 节）；
- 子条款：**93A.3 — Fitted insertion loss**。

93A.3 列为 fitted insertion loss 的说法来自公开工作组资料；Annex 93A 在 802.3bj-2014 官方目录中的 normative 标注未能通过 IEEE SA 官方公开目录核实，暂列待核对（2026-12-13 第五轮订正，此前正文曾断言 normative，与文末验收注口径不一致，现已对齐）。IEEE SA 官方书目确认 802.3bj-2014 是 100 Gb/s backplane 与 twinaxial copper cable 的修订标准。来源 S4、S5。

因此，93A.3 不是 802.3ck 首创，也不是 dj 工作组临时创造的拟合方法。它在 2014 年的 802.3bj 中已经存在，时间上早于 802.3ck-2022。

### 3.2 93A.3 方法的性质

公开的 IEEE 802.3 工作组技术讲解展示了 802.3bj-2014 的 93A.3 方法：

- 先以频率函数表示 fitted insertion loss；
- 根据多个均匀频率采样点的实测插损构造加权矩阵；
- 构造加权插损向量；
- 通过规定的系数求解过程得到拟合系数。

该公开讲解显示的拟合形式为：

`IL_fitted(f) = a0 + a1·sqrt(f) + a2·f + a4·f²`

但本轮**不把这个式子直接指定为 D3.3 的最终公式**，也不填写任何频率单位、频率归一化、采样范围或系数数值。原因是：我们确认了 802.3bj 的 93A.3 方法存在，但尚未取得可公开核验的 D3.3 同版正文，无法证明 dj 对它是完全原样引用，还是通过编辑适配了变量、频段或参数。

来源 S6。

### 3.3 Clause 179 到底怎样引用 93A.3

目前最强的公开证据是 D3.0 Initial SA ballot Comment #168 的正式答复：

- Clause：179；
- Subclause：179.11；
- Page / line：D3.0 第 443 页附近；
- Comment：#168；
- Commenter：Richard Mellitz；
- 主题：`ILdd fit`；
- Suggested Remedy：在 Table 179-16 和 179.11.2 中把 `ILdd` 改为 `ILdd fit`；
- Response：`ACCEPT IN PRINCIPLE`；
- Response Status：`CLOSED`；
- 明确的编辑指示：实施建议，并增加对 93A.3 fitted insertion loss calculation 的引用，允许编辑性处理。

来源 S7。

这能证明工作组对该变更作出了正式的接受原则答复，并指定了 93A.3 作为拟合计算方法的引用来源。

但它**不能单独证明** D3.3 正文最终采用了哪一种句法。需要区分三种可能：

1. **直接规范性引用**：179.11.2 明确写出 `shall` 并要求按 93A.3 计算；
2. **经定义间接引用**：正文先定义 `fitted insertion loss`，再由该定义引用 93A.3；
3. **仅编辑性交叉引用**：表格或条款只标注计算方法出处，而规范要求本身在其他文字中建立。

D3.0 评论答复使用的是“adding a reference to the fitted insertion loss calculation in 93A.3”，尚不足以从语义上判定属于上述哪一种。**D3.3 的确切措辞待核对。**

### 3.4 93A.3 的参数是否原样沿用

当前只能确认“引用了计算方法”，不能确认“全部参数原样沿用”。

| 参数维度 | 当前证据 | 状态 |
|---|---|---|
| 拟合函数形式 | 802.3bj-2014 93A.3 有拟合函数；D3.0 #168 要求引用其计算方法 | dj 是否原样采用该函数，待核对 |
| 系数定义 | 802.3bj 的 93A.3 公开讲解包含系数求解过程 | D3.3 系数是否沿用、重定义或受其他参数表约束，待核对 |
| 频率单位 | 旧方法以频率作为自变量 | dj 是否使用相同单位和变量尺度，待核对 |
| 频率归一化 | 旧方法公开讲解的形式与其他标准中的归一化拟合表达不能混为一谈 | D3.3 是否归一化、采用何种基准频率，待核对 |
| 起止频率 | 由旧方法适用文本规定 | D3.3 是否指定新的拟合区间，待核对 |
| 频率采样间隔 | 由旧方法适用文本规定 | D3.3 是否调整采样间隔，待核对 |
| 结果取值频点 | D2.1/D3.0 历史表格出现 53.125 GHz | D3.3 是否仍在该频点判定，待核对 |
| 实测插损的预处理 | 旧方法以测得插损作为拟合输入 | dj 是否要求额外的治具修正或去嵌，待核对 |

**重要边界：** D3.0 评论 #238 针对实际 MCB 的 fitted insertion loss 与 reference insertion loss 差异修正提出了另一项修改建议。该评论的正式答复为 REJECT，原因是当时没有共识修改草案，要求进一步完善提案。因此，#168 对组件插损的拟合修改不能解释为 #238 的治具拟合/去嵌方案也一并通过。来源 S8。

---

## 4. 从 D2.1 到 D3.3 的演变时间线

| 阶段 | 可查到的材料 | CA-B 参数表状态 | 93A.3 引用状态 |
|---|---|---|---|
| D2.1 | 早期工作组评论及后续引用记录 | 有早期 CA-A 至 CA-D 组件分类和插损限值线索；本轮未取得足以确认 D2.1 最终表格全文的独立公开材料 | 未确认 Clause 179 对 93A.3 的正式引用 |
| D2.2 | 2025-11 Electrical Track 编辑材料、Comment #233 提案 | Table 179-16 公开展示 CA-A/B/C/D 最大插损行、共享最小插损行、ERL/return loss/COM/SMCR 条目及脚注 | 仍以 `ILdd` 描述；本轮找到的 D2.2 表格尚未体现 #168 的 fitted 修改 |
| D2.2 编辑答复 | 2025-11 编辑材料 | TP1/TP4、MCB 与 179.11 的关系得到进一步解释；对 MCB 损耗预算修改存在“没有共识”的记录 | 尚未找到 D2.2 正文直接引用 93A.3 的证据 |
| D3.0 提案阶段 | Initial SA ballot proposed comments | Comment #168 建议 Table 179-16 和 179.11.2 将 `ILdd` 改为 `ILdd fit` | 提案明确指向 93A.3 |
| D3.0 正式答复 | Initial SA ballot closed comments，Comment #168 | ACCEPT IN PRINCIPLE / CLOSED | 明确要求实施，并增加 93A.3 fitted insertion loss calculation 的引用 |
| D3.0 另一项治具提案 | Comment #238 | 拟合实际治具插损与参考插损差异修正未被接受 | 不可将其视为 #168 的附带批准 |
| D3.1 | 用户上一轮记录的 R1-11；本轮未能重新定位可公开核验的原始答复文件 | 据上一轮已知信息，拟合修改得到进一步确认；本轮不把无法重新定位的 R1-11 当作新增独立证据 | 据上一轮记录进一步确认 93A.3 方法引用；精确措辞仍待同版正文 |
| D3.2 | 本轮已检索的公开 D3.2 评议材料 | 未找到可直接确认最终 CA-B 行和脚注的 D3.2 同版正文 | 未找到可独立关闭最终引用句法的 D3.2 公开证据 |
| D3.3 | 2026-10 主编报告及公开项目资料 | 主编报告可用于导航，但本轮未取得公开、可核验的 D3.3 Clause 179 参数表全文 | 最终正文引用句法、参数适配及表格脚注均待核对 |

### 4.1 关于 D3.1 R1-11

上一轮文档记录：D3.1 评议 R1-11 进一步确认 fitted insertion loss 的处理。

本轮检索没有重新取得 R1-11 原始公开答复的可核验页面，因此将它保留为**前序工作记录**，不把它计入本轮独立证据数量。后续若找到 IEEE 802.3dj D3.1 Final Comments 中的 R1-11，应核对：

- 评论编号及其所属 Clause/Subclause；
- 是否为 `ACCEPT`、`ACCEPT IN PRINCIPLE` 或其他状态；
- 是否明确引用 93A.3；
- 是否要求编辑改动表格、正文或两者；
- 是否有编辑实施记录。

### 4.2 不得混淆的两类 fitted insertion loss

| 对象 | D3.0 评论 | 处理结果 | 本轮结论 |
|---|---|---|---|
| 线缆组件自身插损 | #168，179.11 / Table 179-16 | 接受原则，增加 93A.3 方法引用 | 拟合插损方向已正式进入评论答复 |
| 实际测试治具与参考治具之间的插损差异 | #238，179B.4.1 等 | 拒绝，要求进一步工作 | 不能据此宣称已批准治具拟合修正方法 |

这一区分直接影响测量链：组件拟合量的改变，不自动授权测试者对 MCB/fixture 作任意去嵌、再嵌或拟合修正。

---

## 5. 本小步判据四问：更新后的落点

| 判据问题 | 本轮核实到的内容 | 仍未闭合的内容 |
|---|---|---|
| 测谁？ | CA-B 线缆组件；D2.2 表格明确将 CA-A/B/C/D 并列。CA-B 的预期 reach 为 1 m，但更长组件可合规，长度本身不代表合规。 | D3.3 正式类别定义及所有分类条件 |
| 给什么激励？ | 沿用上一小步：差分扫频，获得频域差分传输数据。93A.3 是对多频点测得插损进行拟合的方法。 | D3.3 对 CA-B 拟合输入数据的准确频段、采样间隔、参考阻抗、端口处理要求 |
| 在哪观察？ | 沿用上一小步：TP1 至 TP4 的线缆组件测量跨度；D2.2 编辑材料将 MCB/线缆组件测试与 TP1、TP4 联系起来。 | D3.3 的最终参考面图号、脚注、治具修正及拟合前预处理 |
| 怎样通过？ | 判定量方向已由原始 `ILdd` 转向 `ILdd fit`，且 D3.0 正式答复要求引用 93A.3。 | D3.3 最终表号、CA-B fitted 上限、是否有 fitted 下限、最终判定频点、拟合方程和系数 |

### 5.1 V05 / V06 / V07 状态

- **V05 判定频点：待核对。** 53.125 GHz 只保留为 D2.1/D2.2/D3.0 旧表格历史线索；不能因 D3.0 #168 变更判定量就假设 D3.3 仍使用相同频点。
- **V06 CA-B 上限：待核对。** D2.2 的旧表格和 Comment #233 的建议值不构成 D3.3 最终上限的二源证据。
- **V07 公共下限：待核对。** D2.2 曾将最小插损单独列为共享行；尚未确认 D3.3 是否保留、是否改为拟合量，以及是否适用于所有 CA 类别。

---

## 6. 更新后的 V01–V15 待核对清单

状态说明：`部分关闭` 表示已有可复查的版本性线索，但未能用 D3.3 正文关闭；`待核对` 表示尚缺关键证据；`未涉及` 表示本轮不推进。

| 编号 | 待核对事项 | 本轮状态 | 关闭所需证据 |
|---|---|---|---|
| V01 | D3.3 精确子条款 | **部分关闭** | 取得合法公开可核验的 D3.3 正文或编辑报告，确认 179.11.2 是否仍是最终位置 |
| V02 | 组件插损参数表 | **部分关闭** | D3.3 同版 Table 179-16（或最终新表号）完整表头、全部行、全部脚注 |
| V03 | 参考面图号 | **部分关闭** | D3.3 正文中的 TP1/TP4 图及定义；不能只沿用 D2.2 Figure 179-2 |
| V04 | CA-B 类别定义 | **部分关闭** | D3.3 对 CA-B 的正式定义、类别条件、长度说明及适用限制 |
| V05 | 正式判定频点 | **待核对** | 两份独立公开材料确认 D3.3 的最终判定频点及拟合取值方法 |
| V06 | CA-B 插损上限 | **待核对** | 两份独立公开材料确认同版、同对象、同判定量、同参考面的 CA-B 上限 |
| V07 | 公共下限 | **待核对** | D3.3 正文及独立公开交叉材料确认是否保留、适用类别和判定量 |
| V08 | 93A.3 拟合方法引用 | **部分关闭** | D3.0 #168 已明确要求增加引用；仍需 D3.3 最终正文确认引用句法及规范效力 |
| V09 | 拟合方程及系数 | **待核对** | D3.3 正文与独立公开解释材料一致确认方程、系数、单位及变量定义 |
| V10 | 拟合频段与采样间隔 | **待核对** | 同版条款明确起止频率、均匀采样条件、最大步进及任何例外 |
| V11 | 是否存在额外频段上限 | **待核对** | D3.3 表格、图、脚注和相关方程共同确认 |
| V12 | MCB 与参考治具定义 | **部分关闭** | D2.2 已有 TP1/TP4 与 MCB 编辑说明；D3.3 最终结构及适用治具待确认 |
| V13 | 治具差异处理 | **待核对** | 最终正文明确规定实际治具与参考治具差异的处理方法；D3.0 #238 被拒绝，不能当作已批准方法 |
| V14 | 端口与终接条件 | **未涉及** | D3.3 对差分端口、参考阻抗、终接及混合模式转换的明确要求 |
| V15 | 逐线对与方向要求 | **未涉及** | D3.3 对组件各物理线对、两个方向和结果汇总的明确要求 |

### 6.1 关闭规则

1. 不用早期草案数值替代 D3.3 数值。
2. 不用评论提案中的 Suggested Remedy 替代正式答复。
3. 不把 `ACCEPT IN PRINCIPLE` 自动等同于正文已正确实施。
4. 不把一个公开来源的数字标为二源核实。
5. 不把 93A.3 在 802.3bj 中的来源、目录标注或方法内容，自动推导成它在 P802.3dj/D3.3 中的引用句法、规范效力和适用参数；这些事项均须分别依据可核验的同版正文或官方编辑记录确认。（2026-12-14 第六轮按 docs/step2-r1-11-closure-check.md 第 8 节替换，不再预设 Annex 93A 规范性标注。）
6. 不把治具拟合/修正提案 #238 的拒绝，与组件 fitted insertion loss 的接受 #168 混为一谈。

---

## 7. 来源清单

### 7.1 IEEE 官方公开材料

**S1｜IEEE 802.3dj Task Force，D2.2 Electrical Track，November 2025**

[ran_3dj_01b_2511.pdf](https://www.ieee802.org/3/dj/public/25_11/ran_3dj_01b_2511.pdf#page=5)

- PDF 第 5 页（Comment #303 页，含 Table 179-16 截图与 min 改 14 dB 的编辑建议）。
- Table 179-16 的公开表格内容。
- 包括 CA-A/B/C/D 最大插损并列行、公共最小插损行、ERL/return loss/COM/SMCR 条目及两条脚注。
- 这是 D2.2 编辑材料，不是 D3.3 正文。

**S2｜IEEE 802.3dj Task Force，Cable Assembly Insertion Loss D2.2 Comment #233，September 2025**

[heck_3dj_02_2511.pdf](https://www.ieee802.org/3/dj/public/25_11/heck_3dj_02_2511.pdf#page=3)

- PDF 第 3 页。
- 记录 CA-A/CA-B 制造变差与插损分配的提案及建议修改。
- 仅作为提案证据，不代表建议数值已被采纳。

**S3｜IEEE 802.3dj Task Force，D2.2 Electrical Track，November 2025**

[ran_3dj_01a_2511.pdf](https://www.ieee802.org/3/dj/public/25_11/ran_3dj_01a_2511.pdf#page=12)

- PDF 第 12 页。
- 179B.3 Cable assembly test fixture 编辑建议。
- 说明 MCB 用于 179.11 的线缆组件测试，涉及 TP1、TP4 和配接结构。
- 属于公开编辑建议，不作为 D3.3 最终正文证明。

**S4｜IEEE SA 官方标准书目：IEEE Std 802.3bj-2014**

[IEEE SA 802.3bj-2014](https://standards.ieee.org/ieee/802.3bj/5551/)

- 官方书目说明该修订增加 100 Gb/s backplane 与 twinaxial copper cable PHY。
- 记录 Board Approval 与正式出版日期。
- 用于确认 802.3bj 的标准身份及年代。

**S5｜IEEE Std 802.3bj-2014 目录核对（链接不入库）**

- ChatGPT 本轮经一份非 IEEE 官方托管的标准文本副本目录页核对到 `Annex 93A (normative) Specification methods for electrical channels` 与 `93A.3 Fitted insertion loss` 两条目录项。
- Mop Five 验收处理：该副本来源非官方、疑似未经授权转载，链接不写入仓库，也不作为证据引用；Annex 93A 的规范性标注待以 IEEE 官方目录/书目复核后才算关闭。标准身份与年代以 S4 的 IEEE SA 官方书目为准。

**S6｜IEEE 802.3 工作组公开技术讲解：93A.3 Fitted insertion loss**

[diminico_SPMD_02_0321.pdf](https://www.ieee802.org/3/da/public/0321/diminico_SPMD_02_0321.pdf#page=10)

- PDF 第 10 页。
- 公开展示 IEEE Std 802.3bj-2014 的 93A.3 拟合形式、加权矩阵和系数求解步骤。
- 属于工作组公开技术讲解，不替代标准正文。

**S7｜IEEE P802.3dj D3.0 Initial SA ballot closed comments**

[8023dj_D3p0_closedcomments_id_260512.pdf](https://www.ieee802.org/3/dj/comments/D3p0/8023dj_D3p0_closedcomments_id_260512.pdf#page=28)

- PDF 第 28 页，Comment #168。
- Clause 179 / Subclause 179.11。
- `ACCEPT IN PRINCIPLE`，Response Status `CLOSED`。
- 明确要求在 Table 179-16 和 179.11.2 中将 `ILdd` 改为 `ILdd fit`，并增加对 93A.3 fitted insertion loss calculation 的引用。
- 本轮最关键的直接证据。

**S8｜IEEE P802.3dj D3.0 Initial SA ballot closed comments**

[8023dj_D3p0_closedcomments_id_260506.pdf](https://www.ieee802.org/3/dj/comments/D3p0/8023dj_D3p0_closedcomments_id_260506.pdf#page=28)

- PDF 第 28 页，Comment #238。
- 针对实际测试治具与参考插损差异拟合修正的提议，答复为 `REJECT`，指出当时没有共识改变草案，并建议进一步完善方案。
- 用于区分组件拟合要求与治具拟合修正提议。

**S9｜IEEE P802.3dj D3.0 Electrical Track**

[ran_3dj_01a_2605.pdf](https://www.ieee802.org/3/dj/public/26_05/ran_3dj_01a_2605.pdf#page=28)

- PDF 第 28 页附近。
- 可用于追踪 Clause 179 其他参数与附录方法的公开编辑讨论。
- 不是 D3.3 最终组件插损表的直接证据。

**S10｜IEEE P802.3dj D2.2 Electrical Track（历史材料）**

[ran_3dj_01b_2511.pdf](https://www.ieee802.org/3/dj/public/25_11/ran_3dj_01b_2511.pdf)

- 用于历史编辑背景。
- 本轮未从该材料中取得 D3.3 最终 CA-B fitted 参数行或最终引用句法，故不用于关闭 V01/V02/V05/V06/V07/V08。

### 7.2 公开二手总结

**S11｜公开二手技术资料：DesignCon 2025 proceedings**

[DesignCon 2025 proceedings excerpt](https://fliphtml5.com/mddwo/rsnb/DesignCon_2025_Compiled_Paper_Proceedings/1283/)

- 第 1283 页附近的表格比较多个 IEEE 802.3 代际的 HCB reference insertion loss。
- 可用于理解 802.3bj、802.3ck、802.3dj 的代际背景。
- 该资料并非 IEEE 正式标准或 D3.3 正文；不用于确认 CA-B 参数行和 93A.3 最终引用关系。

---

## 8. 下一步一小步建议

下一步仍只围绕 CA-B 插损，不扩展 COM、ERL、串扰或其他 PHY 项目。

**建议任务：取得可合法公开核验的 D3.3 Clause 179.11 与相关表格编辑记录，逐行比对 D3.0 #168 的编辑指示是否落实。**

只回答四个问题：

1. D3.3 最终表号是否仍为 Table 179-16？
2. CA-A/B/C/D 的参数描述是否确实改为 fitted insertion loss？
3. 原共享最小插损行和两条脚注是否保留、改变或删除？
4. 179.11.2 是否明确引用 Annex 93A.3，且最终正文如何表达该引用？

若无法取得同版正文，则保持本轮 `部分关闭` 状态，不补写任何推测性数字。
