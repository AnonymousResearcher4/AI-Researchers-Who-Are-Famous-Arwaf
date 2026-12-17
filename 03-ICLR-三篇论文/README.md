# 三篇同署名ICLR稿件撤稿-清华AIR-Dongting Li、Jianzhu Ma

[简体中文](README.md) | [English](README.en.md)

**同一组作者、五档一模一样的耗时，三篇稿件如今都显示已撤稿。**

下图为三篇论文列表，实验原表及计时文字在正文逐项对照。

![同一组作者的PODA、RAFA和MOSAIC均显示Withdrawn Submission](dd0b37e33da473f89cd0b2cc88ca77ca.png)

PODA、RAFA和MOSAIC均显示已撤稿，相同署名、实验数字与持续公开的归档记录将三篇论文联系在一起。

> **综合评价（主观）**　共享实验应该讲清来源，撤稿状态也应该如实记录。

**主人公**　三篇论文共同署名作者Dongting Li、Xinheng He、Jingjie Ning、Jianzhu Ma。

**博士导师**　第一作者Dongting Li的博士导师为Jianzhu Ma（马剑竹）。

三篇稿件各自提出不同方法，却在 20 至 400 步的五档测试中报告了完全相同的每样本耗时。最值得核对的细节，藏在表格下方的计时说明里。

## 三篇均已撤稿，公开截图保留同一组作者

新增的OpenReview论文列表截图同时列出 **PODA、RAFA和MOSAIC**。三条记录的作者顺序一致，均为Dongting Li、Xinheng He、Jingjie Ning、Jianzhu Ma；三篇均标为 **ICLR 2027 Conference Withdrawn Submission**，即已撤稿。截图中的修改日期均为12月17日，这一字段记录的是页面修改时间，没有交代撤稿原因和提交撤稿请求的具体时刻。


这张图把此前分散在三个稿件入口的信息放在一起，三篇均已撤稿且共享同一组署名作者。对应页面分别是 [MOSAIC，#16014](https://openreview.net/forum?id=A2g2PMJBk1)、[RAFA，#16081](https://openreview.net/forum?id=aRCnhTjvwp)和 [PODA，#16089](https://openreview.net/forum?id=Ts4GQeHYvY)。

## 撤稿之后，记录仍公开归档

ICLR的[撤稿政策](https://iclr.cc/Conferences/2027/AuthorGuidelines)规定，投稿截止后撤回的稿件会继续保留在OpenReview的公开撤稿栏目，并立即解除作者匿名；提交材料具有归档性质，不能删除。因此，这三篇论文退出评审后，公开记录仍可供回溯。撤稿状态交代了稿件的程序进展，实验来源和关联投稿问题则仍可通过论文、评审及版本记录继续讨论。

## 导师信息来自作者本人主页

[Dongting Li的个人主页](https://ldt29.github.io/)介绍其为清华大学智能产业研究院（AIR）博士生，并明确写明由 **Jianzhu Ma** 指导。[清华AIR官网](https://air.tsinghua.edu.cn/info/1046/1830.htm)列出的中文姓名是 **马剑竹**，职务为副研究员／副教授、博士生导师。新增截图还显示，Jianzhu Ma是这三篇稿件的共同署名作者。导师关系和共同署名是可核对的背景信息，具体研究分工和审核责任应结合贡献声明、研究记录与会议核查判断。

## MOSAIC页面中的作者与单位

[MOSAIC的OpenReview页面](https://openreview.net/forum?id=A2g2PMJBk1)显示 **ICLR 2027 Conference Withdrawn Submission**，最后修改日期为2026年12月17日。页面列出四位作者，署名顺序如下。

| 作者 | 页面上标与对应单位 | 单位中文说明 |
| --- | --- | --- |
| Dongting Li | ¹ Tsinghua University，tsinghua.edu.cn | 清华大学 |
| Xinheng He | ² LinGang lab，lglab.ac.cn | 临港实验室 |
| Jingjie Ning | ³ School of Computer Science，cs.cmu.edu | 卡内基梅隆大学计算机科学学院 |
| Jianzhu Ma | 页面未标上标 | [实验室主页](https://majianzhu.com/)列有其清华大学电子工程系及AIR任职 |

![MOSAIC公开作者、单位和Withdrawn Submission状态，2026-12-17](assets/openreview-authors.jpg)

作者与单位见上方页面截图。以下实验比较依据三篇论文的PDF，页面未列出撤稿原因。

## 三个方法各自测了什么

[#16014 MOSAIC](https://openreview.net/forum?id=A2g2PMJBk1)研究结构记忆，[#16081 RAFA](https://openreview.net/forum?id=aRCnhTjvwp)研究奖励梯度传输，[#16089 PODA](https://openreview.net/forum?id=Ts4GQeHYvY)研究特权教师蒸馏。以下为三篇论文的原表及计时说明。

![MOSAIC 第 22 页表 13 和 D.8 节明确计入记忆检索和模块计算。](timing-1.png)

MOSAIC 第 22 页表 13 和 D.8 节明确计入记忆检索和模块计算。

![RAFA 第 30 页表 13 和第 29 页 E.7 节描述端到端采样。](timing-2.png)

RAFA 第 30 页表 13 和第 29 页 E.7 节描述端到端采样。

![PODA 第 18 页表 8 在第 19 页 D.4 节被描述为基础管线参考计时。](timing-4.png)

PODA 第 18 页表 8 在第 19 页 D.4 节被描述为基础管线参考计时。

## 原文怎么写，为什么这五个数字值得并排看

三张计时表在20、50、100、200和400步下，均列出 **1.963、3.813、6.531、11.346、21.546秒/样本**。相比只看数值，更值得同时阅读的是作者怎样描述测量范围。

MOSAIC在第22页D.8节写明计时包括：

> “including memory retrieval and memory-module computation”

也就是记忆检索和记忆模块计算。PODA第19页D.4节则使用 **“reference timings”**，说明表格给出基础生成管线的参考耗时。RAFA的说明为单张H20、批量为4的端到端采样。上方原表及下方说明摘图保留了这些表述。

共享同一套参考计时可以解释数字重复，MOSAIC明示计入额外记忆模块的文字又提出了进一步的问题：五档完全相同的耗时分别来自哪些运行、哪些操作被计入、共享的是基础管线计时还是各方法的完整计时？这些问题需要与原始计时日志对照，不能单凭表格相同就推断实验造假。

## 相同的数字能说明什么

按七组任务对齐基础模型结果，64 格中有 62 格的主值及所列标准差在三篇中完全相同。改看对应的最终方法，三篇同时相同的有 0 格。这个比例只针对选定表格，不能用作全文重复率。

下表列出64格的选取范围，位置均按PDF物理页码／表号记录。对齐的是MOSAIC（off）、RAFA基线与PODA（base）；一格相同要求主值及附带的标准差均相同，单元格之间可能存在统计依赖。

| 任务／目标数 | MOSAIC页／表 | RAFA页／表 | PODA页／表 | 三篇相同／比较格数 |
| --- | --- | --- | --- | --- |
| 设计／93 | 6／1 | 6／2 | 6／1 | 21／23 |
| 设计／50 | 7／2 | 7／4 | 7／2 | 8／8 |
| 预测／93 | 8／4 | 6／1 | 9／5 | 7／7 |
| 预测／50 | 7／2 | 7／4 | 9／5 | 7／7 |
| 重折叠／93 | 8／3 | 7／3 | 19／10 | 7／7 |
| 重折叠／50 | 24／16 | 31／15 | 19／11 | 7／7 |
| 界面／50 | 23／15 | 8／5 | 7／3 | 5／5 |
| 合计 | — | — | — | 62／64 |


## 会议如何认定

[ICLR 2027 作者指南](https://iclr.cc/Conferences/2027/AuthorGuidelines)限制实质相同的并行投稿，通常在评审期结束时公布作者姓名。是否共享基准、另外披露关联稿或违反规定，仍需日志与会议核查。

## 论文全名

- MOSAIC: Conditional Structural Memory for Antibody and Nanobody Design

- RAFA: Reward-Aligned Flow Tuning for Antibody and Nanobody Design

- PODA: Privileged On-Policy Distillation for Antibody and Nanobody Design

## 计时范围原文补充

![RAFA 第 29 页 E.7 节](timing-3.png)

RAFA 第 29 页 E.7 节

![PODA 第 19 页 D.4 节](timing-5.png)

PODA 第 19 页 D.4 节

## 来源及使用范围

- [Dongting Li个人主页](https://ldt29.github.io/)，博士生身份与导师关系。
- [清华AIR教师介绍](https://air.tsinghua.edu.cn/info/1046/1830.htm)，马剑竹的任职与博导信息。
- [ICLR撤稿政策](https://iclr.cc/Conferences/2027/AuthorGuidelines)，截止后撤稿的公开归档与解除匿名规定。
- 新增OpenReview论文列表截图，见上方原图，三篇均列出相同作者及撤稿状态。

- [#16014 MOSAIC](https://openreview.net/forum?id=A2g2PMJBk1)（稿件入口）　第22页表13依据本地PDF；页面于2026-12-17显示作者及撤稿状态。

- [#16081 RAFA](https://openreview.net/forum?id=aRCnhTjvwp)（稿件入口）　第 30 页表 13。对应论文的计时表。

- [#16089 PODA](https://openreview.net/forum?id=Ts4GQeHYvY)（稿件入口）　第 18 页表 8。对应论文的计时表。

- [ICLR 2027 作者指南](https://iclr.cc/Conferences/2027/AuthorGuidelines)（会议政策）　参见 Dual Submission Policy 与撤稿规定。

## 思考

这组稿件引出的更大问题，是类似疑点在评审材料不公开的会议中，还能有多少机会被外界看见。ICLR的公开页面让人能够并排比较论文、作者、版本和处理状态；如果这些材料只掌握在少数评审者手中，跨稿件、跨会议的相似之处就更依赖偶然发现。要制止重复投稿、实验失实等学术不端，需要会议建立关联投稿披露和跨会议核查机制，要求团队保存实验日志与逐样本结果，由共同作者和导师在投稿前核对关键证据，并为举报、调查、申辩和更正留下可追溯记录。撤稿也应保留必要的学术档案，使尚存的问题得到解释。公开记录提供了监督的入口，公平、持续的调查与责任落实，才能让发现问题真正产生改进。
