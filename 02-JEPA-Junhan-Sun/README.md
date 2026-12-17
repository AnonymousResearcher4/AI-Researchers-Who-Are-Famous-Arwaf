# 宣称“彻底解决JEPA”的博一生-浙江大学-Junhan Sun

[简体中文](README.md) | [English](README.en.md)

**“I’ve completely solved JEPA.”——一句“彻底解决”，先于这次声明对应的方法发布。**

这句声明见[IT之家报道及配图](https://www.ithome.com/1/042/206.htm)，下文另列后续回复的转载出处。

孙俊涵预告开源后引来杨立昆回应和社区实现，武汉大学Yao Zhang团队随后公开360°-JEPA论文。

> **综合评价（主观）**　话题已经引爆，结论还要由实验接住。

**主人公**　孙俊涵（Junhan Sun），浙江大学博士生。

**360°-JEPA第一作者**　Yao Zhang，武汉大学；项目页同时列有中关村学院、DeepCybo署名，工作完成于DeepCybo实习期间。

**相关研究者**　杨立昆（Yann LeCun）。

浙江大学博士生孙俊涵（Junhan Sun）预告开源后，研究者很快给出了两套自己的实现。要验证最初的说法，首先得知道它们与原方法有多接近。

## 12 月 13 日，开源预告引来追问

据[IT 之家首篇报道](https://www.ithome.com/1/042/206.htm)和[第三方截图存档](https://github.com/hhxpoint/solved-jepa)，孙俊涵在 X 写道，“I’ve completely solved JEPA.” 他还预告多模态时代即将到来，并承诺开源。[X原帖](https://x.com/DavidSunok47/status/2132123317746499813)随后成为相关报道的引用来源。

## 从“已经解决”到“LLM走错路”，发言怎样继续升高

最初的公开声明包含两层信息，孙俊涵宣称已经解决JEPA，同时预告将开源。后半句决定了外界下一步要等待的方法和实验。[IT之家报道](https://www.ithome.com/1/042/206.htm)保留了声明及杨立昆以眼睛表情回应的配图，[X原帖](https://x.com/DavidSunok47/status/2132123317746499813)可供追溯。

追踪站[JEPA.fyi](https://jepa.fyi/pulse/solved-jepa-tracker/)还转录了帖子线程中的后续回复，其中一句谈到大语言模型的研究路线。

> “LLMs really are the wrong path.”

这句将讨论从某个JEPA方法的进展，推进到对大语言模型研究路线的判断。这里引用的是追踪站对回复的转录，发言与已公开论文的实验结果分别呈现。对于读者而言，具体任务上的改进、一个架构方向的前景，以及对另一条研究路线的否定，需要各自的论据。

## 12 月 14 日，杨立昆回应

据[JEPA Guide 的时间线](https://jepaguide.com/is-jepa-solved)，杨立昆（Yann LeCun）先以眼睛表情回应，随后在相关讨论中写道，“We’ll see the results.” 他表示要等结果，未对方法作出有效性判断。

## 12 月 15 日至 16 日，讨论转到中文短视频平台

[12 月 15 日的抖音解说](https://www.douyin.com/video/7719220925048179978)围绕声明的来龙去脉展开，[12 月 16 日的抖音解说](https://www.douyin.com/video/7719867724814046847)追问证据还缺什么。两条视频文案均围绕这次公开声明展开。

## 12 月 17 日，两个代码仓库代表什么

[12 月 17 日的后续报道](https://m.ithome.com/html/1043216.htm)提到 [open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa) 和 [Roll-JEPA](https://github.com/teee000/Roll-JEPA)。前者在说明中明确标注非官方，后者也是第三方尝试。用社区版本跑出的成绩，无法直接检验尚未公开的原方法。

## 武大Yao Zhang接上同一句式，360°-JEPA公开论文

在这轮讨论中，武汉大学博士生 **Yao Zhang** 也使用了“completely solved”的句式，所指对象是360°视觉表征。相关帖文的[公开镜像](https://www.sotwe.com/Sofilyzia_1)保留了这一发言。[X原帖](https://x.com/Sofilyzia_1/status/2132482939594420612)同样预告了开源。

团队的 **360°-JEPA: Latent Prediction Is All You Need** 已在 [arXiv](https://arxiv.org/abs/2612.22573)提供论文。v1于2026年12月14日提交，v2于12月15日更新。按当前[项目页](https://deepcybo-physai.github.io/360-JEPA/)，Yao Zhang署名单位为武汉大学、中关村学院及DeepCybo，Yu Wu和Kai Chen为通讯作者。项目页另列多家合作机构。

![360°-JEPA团队项目PDF首页，含作者、单位及实验示意](assets/360-jepa-first-page.png)

图源为[团队项目页所附PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf)首页，另附[PDF原文](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf)。

| 对照项 | 孙俊涵的12月13日声明 | 360°-JEPA |
| --- | --- | --- |
| 公开主张 | 宣称已解决JEPA，并预告开源 | 研究360°全景视觉表征 |
| 公开材料 | 声明、既往项目及社区尝试 | 论文、作者与单位、项目演示 |
| 方法与结果 | 此次声明预告后续公开方法细节 | 沿同一物理射线预测旋转视图中的教师表征 |
| 结果边界 | 声明尚未附上对应新方法的实验表 | 论文自报约1.5 GPU小时完成适配，15/16种主干的旋转分割获得提升 |

论文利用球面相机旋转时物理视线可对应的性质，训练普通视觉编码器适应全景畸变。它给出了具体任务、数据和测量结果。截至2026年12月17日，项目页已提供论文与交互演示，代码入口仍为占位状态。

这篇论文由Yao Zhang等人署名，与孙俊涵预告的方法分别属于不同研究团队的工作。

可查原始材料包括 [arXiv版本记录](https://arxiv.org/abs/2612.22573)、[团队项目页](https://deepcybo-physai.github.io/360-JEPA/)及[论文PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf)。本节数值为作者报告结果。

## 360°-JEPA也要回答，训练代码何时公开

360°-JEPA已经公开论文和交互演示，但[项目页](https://deepcybo-physai.github.io/360-JEPA/)的Code按钮仍不可用，提示 **“Code has not been released”**。其[GitHub仓库](https://github.com/DeepCybo-PhysAI/360-JEPA)自述为项目展示页，包含论文PDF、网页脚本、样式和演示资源，尚未提供训练与评测实现。网页展示源码已经公开，与能够复现实验的研究代码发布，是两个不同的进度。

作者曾预告开源，后续是否兑现、何时发布、会提供哪些训练配置与模型权重，仍是这项工作需要回答的问题。论文和演示给了外界讨论方法的基础，训练及评测代码则决定同行能否在相同条件下检验其报告的性能。

## 怎样检验“解决”这个说法

JEPA 在表征空间中预测缺失信息。让模型避免对所有输入都给出相似表征，与让机器人在新环境中可靠完成任务，衡量的是不同能力。声明没有给出针对哪一项任务的验收标准。

## 后续看点

12月17日的[IT之家后续报道](https://m.ithome.com/html/1043216.htm)仍在追踪原方法的发布。其任务定义、基线、数据划分及失败案例，将影响外界如何判断“解决JEPA”的具体含义。

## 来源及使用范围

- [360°-JEPA项目页](https://deepcybo-physai.github.io/360-JEPA/)，Code按钮的发布提示。
- [360°-JEPA仓库](https://github.com/DeepCybo-PhysAI/360-JEPA)，项目展示页源码、论文与演示资源。

- [IT 之家首篇报道](https://www.ithome.com/1/042/206.htm)（媒体报道）　12 月 15 日，含声明配图。

- [第三方截图存档](https://github.com/hhxpoint/solved-jepa)（第三方整理）　追踪公开发言及以往项目。

- [X 原帖地址](https://x.com/DavidSunok47/status/2132123317746499813)（原帖定位）　原始声明的帖文地址，另见IT之家报道和公开存档。

- [JEPA Guide 的时间线](https://jepaguide.com/is-jepa-solved)（第三方整理）　核对 12 月 14 日 LeCun 回复的语境。

- [12 月 15 日的抖音解说](https://www.douyin.com/video/7719220925048179978)（抖音公开索引）　相关声明的中文短视频解说。

- [12 月 16 日的抖音解说](https://www.douyin.com/video/7719867724814046847)（抖音公开索引）　相关声明的中文短视频解说。

- [12 月 17 日的后续报道](https://m.ithome.com/html/1043216.htm)（媒体报道）　当日上午已出现两个第三方实现。

- [open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa)（项目声明）　README 明确标注非官方复现。

- [Roll-JEPA](https://github.com/teee000/Roll-JEPA)（第三方项目）　来源为后续报道所列项目，不代表声明者发布。

## 思考

一句“解决了”能够迅速吸引注意，也会让科学交流承担额外的解释责任。JEPA涉及多个任务和评价层面，避免表征坍缩、提升全景感知与实现可靠的具身控制，各自需要具体证据。研究者在传播成果时，可以同步说明解决的问题、适用条件、实验设置和失败案例；媒体也应把作者声明、论文结果和独立复现放在各自的位置。360°-JEPA同样需要接受这一标准。训练和评测代码何时公开，开源承诺是否兑现，都应有明确答复。如果借“彻底解决JEPA”的热度吸引了关注，后续却长期只有论文和展示页面，外界自然会追问，这究竟是持续推进研究，还是也在蹭流量？回应这一疑问，需要可运行的实现、透明的发布安排和可复核的结果。代码暂未发布本身不能证明动机，作者后续的行动会让判断更有依据。公开材料越完整，成果的价值也越能摆脱流量起伏，接受持续检验。
