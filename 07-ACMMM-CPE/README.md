# 获奖论文引用出错并申请撤稿-西安电子科技大学-Xiaohan Wang

[简体中文](README.md) | [English](README.en.md)

**先是“大胆复现”，后来是“我们决定撤稿”——两次回应出自同一位通讯作者。**

两句回应见[前途科技的报道](https://www.accesspath.com/ai-models/acm-mworamqzofb6)，下文附撤稿声明配图和此前的实验争议。

CPE获ACM MM最佳论文后受到复现与引用质疑，通讯作者郑卓然回应“大胆复现”，随后表示团队已申请撤稿。

> **综合评价（主观）**　获奖之后的可复核性，同样值得认真检查。

**主人公**　通讯作者郑卓然（Zhuoran Zheng）、第一作者Xiaohan Wang。

ACM MM 2026 的低光增强论文 CPE 获奖后，争论从实验能否复现转到文末引用。对照原论文和公开书目，至少两条引用有明确出入。

## 11 月 14 日前后，争议从性能对比开始

[ACM MM 官方获奖名单](https://2026.acmmm.org/site/awards.html)列出 17 篇最佳论文。其中一篇是 Xiaohan Wang 等人的[CPE 论文](https://guangweigao.github.io/paper/26-ACMMM-CPE.pdf#page=1)，研究如何实时提亮超高清暗光图像。通讯作者回应质疑时使用的“大胆复现”一语，随后成为讨论焦点。

## 11 月 17 日至 18 日，通讯作者作出回应

据[前途科技的报道](https://www.accesspath.com/ai-models/acm-mworamqzofb6)，通讯作者郑卓然（Zhuoran Zheng）先回应“大胆复现”，随后表示“由于我的监管不到位，我们决定撤稿”。他在采访中否认算法造假，并表示团队已提交撤稿申请。

## 一句“大胆复现”之后，作者怎样解释

通讯作者郑卓然对质疑的回应，由“大胆复现”发展到撤稿决定。[PaperWeekly梳理的转载页](https://www.shuwu5.cn/article/7131.html)附上了其公开声明截图。

![PaperWeekly报道所附Zhuoran Zheng撤稿声明原图](assets/withdrawal-statement.jpg)

图中的发帖账号为 **Zhuoran Zheng**，声明将论文问题归因于自己的监管不到位，并表示决定撤稿。该声明由通讯作者发布，第一作者Xiaohan Wang与发言人的角色在这里分别标明。

[前途科技转述的采访](https://www.accesspath.com/ai-models/acm-mworamqzofb6)还记录了郑卓然对“论文工厂”指控的否认，其中使用了 **“我可以发毒誓”** 一语。他同时表示没有收费，是出于友情指导第一作者。面对引用问题，他解释自己指导学生较多，未能逐条检查所有参考文献。前述说法属于他的回应与解释，实验争议则继续由论文、权重和复现条件检验。

## 哪些结果有人做出来了

据[PaperWeekly 的复现梳理](https://www.shuwu5.cn/article/7131.html)，第三方使用已有的预训练权重取得了接近原文的效果。该尝试支持类似架构的可行性，仍未回答各基线是否公平训练、几何模块究竟贡献多少。

## 逐条核对参考文献

第 47 条可对照同题论文的[DBLP 书目](https://dblp.org/rec/journals/twc/LiZZC20.html)，第 51 条可对照原始的[ECCV 论文目录](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4080_ECCV_2022_paper.php)。第12条引用的异常见PaperWeekly报道。

| 编号 | CPE 文末所列信息 | 与公开记录对照 |
| --- | --- | --- |
| [12] | 移动设备图像细节增强，标为 ECCV 2024 | PaperWeekly报道指出，在ECCV 2024目录中未找到对应题名。 |
| [47] | Chien-Sheng Wu 等，2023 年，第 45–58 页 | En Li 等，2020 年，第 447–457 页。第一作者、年份和页码均不符。 |
| [51] | Jiawei Shen 和 Jiawei Zhang | ECCV 2022 原作者名单对应位置为 Jiajun Shen 和 Jia Li。 |

## 处理进度

据前途科技报道，会议主席团已收到作者的撤稿申请。作者在采访中承认引用问题，并否认算法造假。报道记载的进度为提交申请，会议最终处理应以正式公告为准。

## 论文定位

Clifford-Algebra-Based Geometric Feature Fusion for Real-Time UHD Low-Light Image Enhancement

DOI 10.1145/3767308.3835165

## 来源及使用范围

- [ACM MM 官方获奖名单](https://2026.acmmm.org/site/awards.html)（会议名单）　列有 17 篇最佳论文，包含 CPE。

- [CPE 论文](https://guangweigao.github.io/paper/26-ACMMM-CPE.pdf#page=1)（研究论文）　DOI 10.1145/3767308.3835165，核对文末三条引用。

- [前途科技的报道](https://www.accesspath.com/ai-models/acm-mworamqzofb6)（采访转述）　含通讯作者回应和主席团收到申请的报道。

- [PaperWeekly 的复现梳理](https://www.shuwu5.cn/article/7131.html)（转载与配图）　11 月 19 日。涉及复现条件和引用疑问。

- [DBLP 书目](https://dblp.org/rec/journals/twc/LiZZC20.html)（文献数据库）　第 47 条同题记录，DOI 10.1109/TWC.2019.2946140。

- [ECCV 论文目录](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4080_ECCV_2022_paper.php)（会议论文目录）　第 51 条原论文的两位作者拼写。

## 思考

最佳论文奖意味着更高的关注，也应带来更充分的证据展示。错误引用、对比设置和复现差异，需要分别核查，作者承认什么、解释什么、会议如何处理，都应有清楚记录。共同作者的署名也意味着在分工范围内承担审核与纠错责任，不能把全部核查留给获奖后的公众。若会议把代码检查、文献核验、实验抽查与争议处理纳入常规流程，奖项的公信力就能建立在可重复验证的研究之上。发现错误后的及时更正、充分解释和适当问责，同样是科研质量的一部分。
