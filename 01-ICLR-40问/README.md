# “40个问题”审稿争议-单位未公开-匿名评审R29m

[简体中文](README.md) | [English](README.en.md)

**一篇投稿，80项意见；给出4分的评审，还选择了最高档置信度5分。**

开场数字见[VGR原评审R29m](https://openreview.net/forum?id=kDhAiaGzrn)的两组列表及评分栏。

40条弱点加40个问题引发评审争议，原始评语、领域主席的处理说明与最终录用结果共同记录了事情经过。

> **综合评价（主观）**　评审的价值在于抓住关键，列得长也应当问得准。

**主人公**　VGR论文的匿名评审R29m，公开评审记录未披露其姓名和单位。

**案例原文**　VGR论文页面的评审代号为 **R29m**，可据此定位完整评审。

一篇投稿收到一份特殊的评审，弱点列了40条，问题又列了40条。从模型设计、数据处理到额外实验，作者面前摆着一张80项的清单。这场争议有可直接打开的评审原文，也有后来领域主席的处理说明。

## 先看原文，40加40确实存在

[Reddit最初讨论](https://www.reddit.com/r/MachineLearning/comments/1oyce03/d_a_reviewer_posted_40_weaknesses_and_40_questions/)列出三个论坛。发帖人还主动更正，先前的帖子有一条链接给错了。

其中， [VGR: Visual Grounded Reasoning，投稿号23089](https://openreview.net/forum?id=kDhAiaGzrn)。评审 **R29m** 的 Weaknesses 和 Questions 两栏各有从(1)到(40)的编号段落，合计80项。当前可见评分为4分，置信度为5。这80项来自VGR的同一份评审。

| 可核对项 | 原文中的内容 | 为什么引起讨论 |
| --- | --- | --- |
| 意见数量 | 40条弱点，40个问题 | 作者需要逐项处理的大量要求 |
| 实验要求 | 涉及不同硬件上的速度、推理链长度、多语言测试等 | 读者可以判断它们与论文主张的关联及补实验成本 |
| 可见评分 | Rating 4，Confidence 5 | 数量、内容和给分依据需要结合完整评审理解 |

相同主题同时出现在弱点和问题中，例如硬件推理速度、推理链长度。因此，80个编号不代表80个互不重叠的技术缺陷。是否属于必要补充，仍可逐项对照论文研究范围讨论。

## 评审具体问到了哪些地方

80项意见覆盖的范围，远不止一句“创新不足”。[R29m评审](https://openreview.net/forum?id=kDhAiaGzrn)的弱点列表第40项提出了多语言测试的问题。

> “Performance in multilingual scenarios is not tested.”

这句话指向多语言场景的测试缺失。同一份评审还要求作者补充不同硬件上的推理速度，并讨论推理链长度与性能的关系。问题栏涉及A100、RTX 3090、RTX 4090乃至CPU上的速度及显存消耗，也要求展示不同裁剪数量下的性能与效率变化。这些都是原评审中的具体要求，读者可以对照论文主张判断其优先级。

这使最受关注的组合更加具体，40条弱点、40个问题、4分评分，以及5分置信度。后一个数字来自评审表单的信心选项，表达对自己评估的把握程度；它与论文获得的评分分别属于两个字段。

## 争议怎样扩散

[虎嗅转载报道](https://m.huxiu.com/aibrief/10047.html)把这类长评称为“40+40魂斗罗套餐”，并介绍作者分享截图后引发的讨论。报道将争议延伸到AI辅助审稿问题，原始评审页面没有披露其写作工具。

原讨论还列出 [8qk6eUnvbH](https://openreview.net/forum?id=8qk6eUnvbH) 与 [GlXyFjUbfN](https://openreview.net/forum?id=GlXyFjUbfN)。三篇论文均出现在原帖的讨论范围内。

## 后来怎样了？VGR最终被录用

截至2026年12月17日，VGR页面显示 **ICLR 2026 Poster**。领域主席的Meta Review说明，评估时跳过相关争论，以减少与论文本身无关的讨论干扰。主席同时指出，这一处理不等于认定原评审存在不专业行为，并反对人身攻击。关于这一过程的说明，可在[同一论文页面](https://openreview.net/forum?id=kDhAiaGzrn)的Meta Review查看。

2025年12月3日的 [ICLR事故公告](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/)确认过匿名信息泄露。公告记录了漏洞发生和处置经过。

## 证据入口

- [VGR原论文、R29m完整评审、Meta Review及录用状态](https://openreview.net/forum?id=kDhAiaGzrn)。
- [Reddit讨论](https://www.reddit.com/r/MachineLearning/comments/1oyce03/d_a_reviewer_posted_40_weaknesses_and_40_questions/)，原帖更正与三个链接。
- [虎嗅转载](https://m.huxiu.com/aibrief/10047.html)，争议传播的二手材料。
- [ICLR官方公告](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/)，信息泄露事件的官方范围。

## 思考

评审的分量，应当来自问题与论文主张的关联，以及足以改变判断的证据。一份列出大量要求的评审，值得逐项追问哪些关系到结论成立、哪些只是研究范围之外的延伸；同样，围绕评审者的争论也应回到可检查的专业判断。会议可以要求评审区分决定性缺陷和可选建议，允许作者集中回应关键问题，并由领域主席解释取舍、纠正失衡。让作者能够申辩，让评审能够更正，让最终决定有据可循，才能减少个人权力与情绪对研究评价的影响。
