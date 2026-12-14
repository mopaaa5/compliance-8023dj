# IEEE 802.3dj 一致性测试专题
## Step 2.4：D3.1 R1-11 的 Written 状态后续关闭核查

- 建议路径：`docs/step2-r1-11-closure-check.md`
- 基线：IEEE P802.3dj/D3.3（Draft / Active PAR；不写成已批准标准）
- 核对日期：2026-12-14
- 范围：只核查 D3.1 R1-11 的 Response Status W 是否在后续公开记录中转为 C，并说明 IEEE SA 流程含义。
- 不做：不核对或填写 D3.3 的 CA-B 表号、行、脚注、频点、拟合参数或限值。
- 证据边界：仅用 IEEE 802.3 工作组公开材料和 IEEE SA 官方流程文件；不访问付费/会员全文。

---

## 1. 本轮结论摘要

**结论：截至本轮检索的公开记录，未检出 R1-11 的 Response Status 从 `W` 正式变为 `C` 的记录。应写「未检出后续关闭记录」，不能写「已关闭」。**

D3.1 的 R1-11 位于 Clause 179 / Subclause 179.11.2。2026-07-16 的 D3.1 First SA recirculation ballot final responses 中，Comment Status 为 `A`，Response Status 为 `W`。答复为 `ACCEPT IN PRINCIPLE`，并说明 fitted insertion loss 使用 93A.3 procedure；但 W 不是 C。2026-07-14 的 D3.1 closed-comments snapshot 中，该条目的 Response Status 也仍为 W。

后续检索 D3.1 unsatisfied responses、D3.2 closed comments、D3.2 final responses、D3.3 索引所列 final responses，未检出 R1-11 的后续独立条目或状态转为 C 的证据。

**可证实的是：D3.1 已有拟合插损 shall 要求和 93A.3 procedure 的文字证据；不能证实 R1-11 的 Written 状态后来正式关闭。**

## 2. 判据四问：本轮只更新证据状态

| 判据问题 | 既有对象/方法 | 本轮新增核实 | 仍未核实 |
|---|---|---|---|
| 测谁 | CA-B 线缆组件 | R1-11 明确讨论 cable assembly fitted insertion loss | D3.3 最终 CA-B 定义及表行 |
| 给什么激励 | 差分扫频 | R1-11 讨论 93A.3 拟合输入频率步进，仅属 D3.1 草案讨论 | D3.3 频段、采样和预处理 |
| 在哪观察 | TP1 至 TP4 组件参考面 | 本轮无新增参考面证据 | D3.3 最终图号、参考面与治具边界 |
| 怎样通过 | fitted insertion loss 与类别要求比较 | D3.1 179.11.2 已有 fitted-IL shall 文字；状态仍 W | R1-11 是否正式关闭；D3.3 最终判据 |

本轮没有新样品数据，也没有新的数值判据或产品通过/失败结论。

---

## 3. 检索范围与方法

### 3.1 实际检索文件与检索词

| 编号 | 官方公开文件 | 日期/阶段 | 检索词 | 结果 |
|---|---|---|---|---|
| F1 | D3.1 `comments_final_id` | 2026-07-16，First SA recirculation final responses | `R1-11`、`179.11.2`、`fitted insertion loss`、`93A.3` | 找到 R1-11，Response Status W |
| F2 | D3.1 `closedcomments_id_260714` | 2026-07-14，closed-comments snapshot | `R1-11`、`179.11.2`、`fitted insertion loss` | 找到 R1-11，仍为 W |
| F3 | D3.1 `unsatisfied_id` | 2026-07-29 | `R1-11`、`179.11.2`、`fitted insertion loss` | 未检出；此文件仅列 unsatisfied responses |
| F4 | D3.2 `closedcomments_id_260910` | 2026-09-10 | `R1-11`、`179.11.2`、`ILdd fit`、`fitted insertion loss`、`93A.3` | 未检出 R1-11 或同一 CA 本体要求的关闭条目 |
| F5 | D3.2 `comments_final_id` | 2026-09-15 | `179.11.2`、`ILdd fit`、`fitted insertion loss`、`93A.3` | 未检出同一 CA 本体 fitted-IL 条目 |
| F6 | D3.3 索引所列 `comments_final_id` | 索引日期 2026-10-14 | `R1-11`、`179.11.2`、`ILdd fit`、`93A.3` | 未检出后续关闭条目；PDF 标题有版本标注差异 |

D3.2 文件另检索 `179B.3.1`、`R2-55`、`R2-100`，用于区分治具 accounting 与 CA 本体 R1-11。

### 3.2 D3.3 索引/PDF 标题差异

IEEE 802.3dj 官方评论索引把一份 PDF 列在 Draft 3.3 / Final Responses / 14 Oct 2026 项下。但该 PDF 首页标题写：

> IEEE P802.3dj D3.2 200 Gb/s, 400 Gb/s, 800 Gb/s, and 1.6 Tb/s Ethernet 3rd SA recirculation ballot comments

该 PDF 只有两页，列出 R3-1 至 R3-8，不含 R1-11。故分别记录网页索引分类和 PDF 首页标题，不把它改写成 D3.3 正文证据。

官方索引：https://www.ieee802.org/3/dj/comments/index.html

---

## 4. R1-11 后续关闭证据链

### 4.1 D3.1 First SA recirculation ballot final responses

**F1：** https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_final_id.pdf#page=4

PDF 第 4 页，Clause 179 / SC 179.11.2，D3.1 page 448 line 7，Comment R1-11。

- Comment Type：TR
- Comment Status：A
- Response：`ACCEPT IN PRINCIPLE`
- Response Status：`W`

评论原文：

> A new normative shall-requirement for cable assembly fitted insertion loss (added per comment I-168) computes the value using the 93A.3 procedure with fmin = 0.01 GHz, fmax = 67 GHz, and Df = 0.01 GHz.

评论要求工作组确认拟合参数，并指出编辑注释称这些参数由 178A.1.3 推断、尚未确认；还指出另一处 fitted-IL 计算的最低频率不同。

答复原文：

> ACCEPT IN PRINCIPLE.

> The frequency step Δf is required for the calculation of the fitted insertion loss in 93A.3.

> For cable assemblies, the D3.1 values ... enable capturing ripple in the ILdd due to reflections between the ends of the cable.

答复另要求在 179B.4.1 为 mated test fixture FOM_ILD 补充频率步进说明。该治具项与 CA 本体 R1-11 不应混同。

条目结尾仍为：

> Comment Status A  
> Response Status W

**判断：** 这是 D3.1 草案和答复的直接证据，但没有关闭 W。该条目中提到的参数只记为 D3.1 草案讨论对象，不作为 D3.3 最终参数。

### 4.2 D3.1 Responses to closed comments（2026-07-14）

**F2：** https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_closedcomments_id_260714.pdf#page=4

PDF 第 4 页，同一 R1-11，仍显示 `ACCEPT IN PRINCIPLE`、Comment Status A、Response Status W。

文件名虽含 “closed comments”，但不能据此覆盖条目自身的 Response Status 栏。R1-11 仍为 W。

### 4.3 D3.1 Unsatisfied Responses（2026-07-29）

**F3：** https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_unsatisfied_id.pdf

PDF 29 页。检索 `R1-11`、`179.11.2`、`fitted insertion loss`，未检出 R1-11。该文件只列 unsatisfied responses，不是全量状态历史；未检出不等于已关闭。

### 4.4 D3.2 Responses to closed comments（2026-09-10）

**F4：** https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_closedcomments_id_260910.pdf

PDF 53 页。检索 `R1-11`、`179.11.2`、`fitted insertion loss`、`93A.3`，未检出 R1-11 或 CA 本体 fitted-IL 的关闭条目。

该文件含 Clause 179B 的 R2-55、R2-100，讨论测试治具 reference insertion loss accounting；它们不是 179.11.2 的 CA 本体 R1-11。

### 4.5 D3.2 Second SA recirculation ballot final responses（2026-09-15）

**F5：** https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_comments_final_id.pdf

PDF 69 页。检索 `179.11.2`、`ILdd fit`、`fitted insertion loss`、`93A.3`，未检出 CA 本体 fitted-IL 的 R1-11 后续答复或重新编号条目。

### 4.6 D3.3 索引所列 final responses（2026-10-14）

**F6：**
- 官方索引：https://www.ieee802.org/3/dj/comments/index.html
- 索引所列 PDF：https://www.ieee802.org/3/dj/comments/D3p3/8023dj_D3p3_comments_final_id.pdf

索引显示 Draft 3.3 / Final Responses / 14 Oct 2026；PDF 首页却标为 D3.2 third SA recirculation ballot comments。PDF 共两页，只有 R3-1 至 R3-8，未检出 R1-11、179.11.2、ILdd fit 或 93A.3。

**判断：** 未检出 R1-11 后续关闭记录；该文件不构成 D3.3 Clause 179 正文证据。

---

## 5. R1-11 是否正式关闭：逐项结论

| 证据节点 | R1-11 | Response Status | 是否证明关闭 |
|---|---|---|---|
| D3.1 final responses（7/16） | 出现 | W | 否 |
| D3.1 closed-comments snapshot（7/14） | 出现 | W | 否 |
| D3.1 unsatisfied responses（7/29） | 未检出 | — | 否；非全量状态记录 |
| D3.2 closed-comments snapshot（9/10） | 未检出 | — | 否；未检出不等于已关闭 |
| D3.2 final responses（9/15） | 未检出 | — | 否 |
| D3.3 索引所列 final responses（10/14） | 未检出 | — | 否；且有标题版本差异 |

**最终状态：未检出 R1-11 从 W 转为 C 的公开记录。** 不推断工作组内部是否另有未公开处理。

---

## 6. IEEE SA 流程：ACCEPT IN PRINCIPLE + W 的含义

### 6.1 三个字段不能混为一谈

R1-11 同时显示：

- Response text：`ACCEPT IN PRINCIPLE`
- Comment Status：`A`
- Response Status：`W`

IEEE 802.3 评论 PDF 页脚图例定义：

> RESPONSE STATUS: O/open W/written C/closed U/unsatisfied Z/withdrawn

所以 W 明确是 Written，C 才是 Closed。不能因答复文字写了 ACCEPT IN PRINCIPLE 就把状态改读为 C。

### 6.2 接受原则上修改意味着什么

IEEE SA Support Portal 官方说明（引用 RevCom 的 Balloting and Comment Resolution Process Guidelines）：

> Revised – The CRG accepts the proposed change(s) in principle. This means that the CRG makes a change to the draft based on a revision of the proposed change(s).

来源：https://standards-support.ieee.org/hc/en-us/articles/4413721938068-Respond-to-Ballot-Comments-Comment-Resolution
位置：Disposition Status Guidelines，网页第 40–45 行。

即“接受原则上修改”表示 CRG 接受建议方向，并基于修订后的方案改动草案；它不意味着建议逐字照搬，也不自动改变 Response Status。

### 6.3 谁负责审议、记录和关闭

IEEE 802.3 Balloting FAQ：

> The editor(s) will have the responsibility of drafting a proposed response for each of the comments.

> These responses will be accepted or revised as necessary, by the Task Force at its next meeting.

> Once the Task Force reaches agreement on the proposed response, it will be formally accepted by the Task Force, and any required changes to the document will be made in the next draft.

来源：https://www.ieee802.org/3/rules/votes.html
位置：“What happens to comments after I submit them?”，网页约第 129–132 行。

IEEE SA Standards Board Operations Manual 5.4.3 规定，CRG 是 Working Group 或其子组；5.4.3.3 要求 CRG 通过获准的 IEEE SA ballot/public review 工具提供每条评论的处理证据。

来源：https://standards.ieee.org/about/policies/opman/sect5/
位置：5.4.3、5.4.3.3，网页约第 313–342 行。

IEEE SA Support Portal 的 myProject 操作说明列出可更新 disposition 的角色，包括 Standards Committee Chair、Standard Representative、Working Group Chair/Vice Chair、Project/Task Group Chair/Administrator；ballot 必须进入 Comment Resolution 阶段，更新 disposition status/detail 后保存。

来源：https://standards-support.ieee.org/hc/en-us/articles/4413721938068-Respond-to-Ballot-Comments-Comment-Resolution
位置：Respond To Ballot Comments Individually，网页第 48–67 行。

**流程结论：** 编辑准备拟议答复；CRG（WG 或其子组）审议并记录；Task Force/WG 按流程正式同意答复；有权限的流程负责人更新 myProject 中的 disposition 状态和细节；要求的实质修改进入后续草案。若要把 W 改记为 C，需要后续正式状态记录或可追溯的等效关闭证据。仅有 ACCEPT IN PRINCIPLE、后续草案编号或未再出现该条目均不足。

---

## 7. D3.3 Clause 179 正文或官方编辑差异记录

本轮未找到可合法公开核验、可逐字检查 D3.3 Clause 179.11.2 的完整正文或官方编辑差异记录。

D3.3 索引所列 final responses PDF 不是 Clause 179 正文，且首页标题自称 D3.2 third SA recirculation ballot comments。因此不对 D3.3 正文是否保留、修改或关闭 R1-11 作推断。

---

## 8. 可直接替换的修订句

目标文件：`docs/step2-ca-b-row-93a3.md`

原句：

> 不把 93A.3 在 802.3bj 中的规范性，自动推导成它在 D3.3 中的引用句法和适用参数。

建议替换为：

> 不把 93A.3 在 802.3bj 中的来源、目录标注或方法内容，自动推导成它在 P802.3dj/D3.3 中的引用句法、规范效力和适用参数；这些事项均须分别依据可核验的同版正文或官方编辑记录确认。

该句不预设 Annex 93A 在 802.3bj 的 normative / informative 标注，也不预设它在 D3.3 中的引用性质。

---

## 9. 未核实清单

1. R1-11 是否在 IEEE myProject 内部记录中更新为 C，但尚未出现在可检索公开文件中。
2. 是否存在尚未公开的 D3.1 后续编辑记录，明确记录 R1-11 关闭。
3. D3.3 Clause 179.11.2 的最终正文及其对 R1-11 的处理。
4. D3.3 最终 CA-B 参数表、脚注、判定频点、拟合参数和限值；本轮不核对、不填写。
5. D3.3 索引所列 final responses PDF 为什么首页仍标为 D3.2 third recirculation；保留差异，不自行更正。
6. R1-11 的 D3.1 参数仅是草案与评议讨论对象，不是 D3.3 判据。

---

## 10. 来源列表

### 10.1 IEEE 802.3 工作组官方公开材料

- **F1｜D3.1 First SA recirculation ballot final responses，2026-07-16**  
  https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_final_id.pdf#page=4  
  PDF 第 4 页，R1-11；W 状态与 93A.3 procedure 讨论。

- **F2｜D3.1 Responses to closed comments，2026-07-14**  
  https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_closedcomments_id_260714.pdf#page=4  
  PDF 第 4 页，R1-11 仍为 W。

- **F3｜D3.1 Unsatisfied Responses，2026-07-29**  
  https://www.ieee802.org/3/dj/comments/D3p1/8023dj_D3p1_comments_unsatisfied_id.pdf  
  PDF 29 页；未检出 R1-11，非全量状态历史。

- **F4｜D3.2 Responses to closed comments，2026-09-10**  
  https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_closedcomments_id_260910.pdf  
  PDF 53 页；未检出 R1-11；第 18–19 页的 R2-55/R2-100 属 179B 治具 accounting。

- **F5｜D3.2 Second SA recirculation ballot final responses，2026-09-15**  
  https://www.ieee802.org/3/dj/comments/D3p2/8023dj_D3p2_comments_final_id.pdf  
  PDF 69 页；未检出 179.11.2 / ILdd fit / 93A.3 后续条目。

- **F6｜P802.3dj Draft comment index**  
  https://www.ieee802.org/3/dj/comments/index.html  
  各轮评议文件的公开类别与日期。

- **F7｜Draft 3.3 索引所列 Listed by ID PDF**  
  https://www.ieee802.org/3/dj/comments/D3p3/8023dj_D3p3_comments_final_id.pdf  
  PDF 两页；首页标题为 D3.2 third SA recirculation；R3-1 至 R3-8，无 R1-11。

### 10.2 IEEE SA 官方流程文件

- **P1｜IEEE 802.3 Balloting FAQ**  
  https://www.ieee802.org/3/rules/votes.html  
  “What happens to comments after I submit them?”，约第 129–132 行：编辑起草答复、Task Force 审议、正式接受答复及下一版改稿。

- **P2｜IEEE SA Standards Board Operations Manual，Clause 5**  
  https://standards.ieee.org/about/policies/opman/sect5/  
  5.4.3 / 5.4.3.3，约第 313–342 行：CRG 组织方式及评论处置证据义务。

- **P3｜IEEE SA Support Portal：Respond to Ballot Comments (Comment Resolution)**  
  https://standards-support.ieee.org/hc/en-us/articles/4413721938068-Respond-to-Ballot-Comments-Comment-Resolution  
  第 40–45 行：Revised / 接受原则上修改的定义；第 48–67 行：myProject disposition 更新角色与操作。

### 10.3 二手来源

本轮未使用二手总结。R1-11 状态结论直接来自 IEEE 802.3 工作组公开评议文件，流程解释来自 IEEE SA 官方文件。

---

## 11. 本轮最终结论与下一小步

- D3.1 R1-11 的可见状态是 `ACCEPT IN PRINCIPLE`、Comment Status A、Response Status W。
- D3.1 2026-07-14 closed-comments snapshot 仍显示 W。
- 后续检索的 D3.1 unsatisfied、D3.2 closed-comments、D3.2 final responses、D3.3 索引所列 final responses，均未检出 R1-11 转为 C 的记录。
- R2-55/R2-100 是 Clause 179B 治具 accounting，不能与 CA 本体 R1-11 混同。
- 本轮未找到可公开核验的 D3.3 Clause 179 正文或官方编辑差异记录。

**建议台账状态：** `R1-11：未检出后续公开关闭记录（last publicly observed status = W）`。

**下一小步：** 只查找 IEEE 802.3dj Task Force 会议纪要或后续编辑状态报告中是否有 R1-11 / fitted IL 的明确关闭记录；若仍无公开记录，则保留 W 的最后可见状态，不再推断。
