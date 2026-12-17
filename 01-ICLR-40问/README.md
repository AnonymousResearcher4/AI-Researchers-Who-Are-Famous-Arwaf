# “40个问题考考你”--武汉理工大学--Wenbo Zheng

[简体中文](README.md) | [English](README.en.md)

**一篇投稿，80项意见；给出4分的评审，还选择了最高档置信度5分。**

开场数字见[VGR原评审R29m](https://openreview.net/forum?id=kDhAiaGzrn)的两组列表及评分栏。

40条弱点加40个问题引发评审争议，原始评语、领域主席的处理说明与最终录用结果共同记录了事情经过。

> **综合评价（主观）**　评审的价值在于抓住关键，列得长也应当问得准。

**争议人物**　网络曝光与讨论指向**武汉理工大学副教授郑文博**；本文同时保留VGR评审代号 **R29m**，方便对照原始评语。[头条帖子及配图](https://www.toutiao.com/w/1850034904519680/?wid=1797497928378)｜[校方教师介绍](https://ai.whut.edu.cn/szdw/jsml/202509/t20250919_1349693.shtml)

**维护日期**　2026年12月17日；本次补充人物、社交平台帖子与报道来源。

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

## 从80项意见到姓名曝光：郑文博进入舆论中心

讨论很快从“这份评审问了什么”，转向“是谁在这样审稿”。2025年11月28日，[英明果断山雀发布的头条帖子](https://www.toutiao.com/w/1850034904519680/?wid=1797497928378)将事件描述为武汉理工一名教师在匿名信息泄露后卷入的审稿风波，质疑其使用AI、给出80项意见，并将相似评语用于三篇投稿。帖子转发的评论截图中出现了 **Wenbo Zheng** 和 **Wuhan University of Technology** 的资料字段，网络讨论由此指向郑文博。[校方教师介绍](https://ai.whut.edu.cn/szdw/jsml/202509/t20250919_1349693.shtml)列明，他是武汉理工大学计算机与人工智能学院副教授。

小红书上的讨论则呈现了争议的情绪温度。[踏月寻梦的帖子](https://www.xiaohongshu.com/search_result/691b2518000000001b032dd1?xsec_token=AB16rYVJzM2QwZZdxzwmcEkyCaA2T9XituMrD0axo20Tc=&xsec_source=pc_search)围绕40条建议及评论区交锋展开，其更新文字称，相关评审后来上调了评分，其中一篇被加到10分。这是发帖人对后续变化的描述；本文前述VGR的4分记录仍单独对应R29m评审。[Tree自爆小卡的另一篇帖子](https://www.xiaohongshu.com/search_result/69298843000000001e02df6f?xsec_token=ABToOCfg-9XTud8Jp-3mu3oANUrdEXLxagSRDsBZ04Exg=&xsec_source=pc_search)则聚焦评论区激烈的嘲讽与人身攻击。大量问题、低分与高置信度的组合，让本来发生在论文论坛里的专业分歧变成了社交平台上的围观事件。

11月29日，[搜狐号“蝴蝶花雨话教育”的文章](https://www.sohu.com/a/959786835_121183483)继续报道这场风波，可见正文将人物称为武汉理工大学“副教授郑某”，标题把焦点放在AI生成评审意见上。AI是否取代了专业判断、同一套要求是否被机械复用，成为这些帖子与报道的主要质疑。对于评审质量的讨论，最终仍需要回到具体意见与论文内容的对应关系。

## 后来怎样了？VGR最终被录用

截至2026年12月17日，VGR页面显示 **ICLR 2026 Poster**。领域主席的Meta Review说明，评估时跳过相关争论，以减少与论文本身无关的讨论干扰。主席同时指出，这一处理不等于认定原评审存在不专业行为，并反对人身攻击。关于这一过程的说明，可在[同一论文页面](https://openreview.net/forum?id=kDhAiaGzrn)的Meta Review查看。

2025年12月3日的 [ICLR事故公告](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/)确认过匿名信息泄露。公告记录了漏洞发生和处置经过。

## 证据入口

- [武汉理工大学教师介绍：郑文博](https://ai.whut.edu.cn/szdw/jsml/202509/t20250919_1349693.shtml)，姓名、职称与工作单位。
- [头条：英明果断山雀，2025年11月28日](https://www.toutiao.com/w/1850034904519680/?wid=1797497928378)，事件叙述及含姓名、单位字段的转发截图。
- [小红书：踏月寻梦的40条建议帖子](https://www.xiaohongshu.com/search_result/691b2518000000001b032dd1?xsec_token=AB16rYVJzM2QwZZdxzwmcEkyCaA2T9XituMrD0axo20Tc=&xsec_source=pc_search)，评审争议与发帖人关于调分的更新。
- [小红书：Tree自爆小卡的相关讨论](https://www.xiaohongshu.com/search_result/69298843000000001e02df6f?xsec_token=ABToOCfg-9XTud8Jp-3mu3oANUrdEXLxagSRDsBZ04Exg=&xsec_source=pc_search)，社交平台上的评论交锋。
- [搜狐号：蝴蝶花雨话教育，2025年11月29日](https://www.sohu.com/a/959786835_121183483)，关于“副教授郑某”和AI审稿争议的报道；部分内容需登录查看。
- [VGR原论文、R29m完整评审、Meta Review及录用状态](https://openreview.net/forum?id=kDhAiaGzrn)。
- [Reddit讨论](https://www.reddit.com/r/MachineLearning/comments/1oyce03/d_a_reviewer_posted_40_weaknesses_and_40_questions/)，原帖更正与三个链接。
- [虎嗅转载](https://m.huxiu.com/aibrief/10047.html)，争议传播的二手材料。
- [ICLR官方公告](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/)，信息泄露事件的官方范围。

## 思考

评审的分量，应当来自问题与论文主张的关联，以及足以改变判断的证据。一份列出大量要求的评审，值得逐项追问哪些关系到结论成立、哪些只是研究范围之外的延伸；同样，围绕评审者的争论也应回到可检查的专业判断。会议可以要求评审区分决定性缺陷和可选建议，允许作者集中回应关键问题，并由领域主席解释取舍、纠正失衡。让作者能够申辩，让评审能够更正，让最终决定有据可循，才能减少个人权力与情绪对研究评价的影响。
