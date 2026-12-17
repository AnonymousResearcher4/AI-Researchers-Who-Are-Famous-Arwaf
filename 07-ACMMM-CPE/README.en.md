# An award-winning paper’s citation errors and withdrawal request — Xidian University — Xiaohan Wang

[简体中文](README.md) | [English](README.en.md)

**First “go ahead and reproduce it,” then “we have decided to withdraw”: two responses from the same corresponding author.**

Both responses are reported by [AccessPath](https://www.accesspath.com/ai-models/acm-mworamqzofb6). The statement image and earlier experimental concerns appear below.

After CPE won an ACM MM Best Paper award, reproducibility and citation questions drew responses from corresponding author Zhuoran Zheng, followed by his announcement that the team had requested withdrawal.

> **Editorial assessment** — Verifiability deserves the same scrutiny after an award.

**Main figures:** Corresponding author Zhuoran Zheng (郑卓然) and first author Xiaohan Wang. The Xidian affiliation in the headline refers to Wang.

The dispute around ACM MM 2026 low-light enhancement paper CPE moved from experimental reproduction to its references. Comparing the paper with public bibliographic records reveals clear discrepancies in at least two entries.

## Around November 14: questions begin with performance comparisons

The [official ACM MM awards page](https://2026.acmmm.org/site/awards.html) lists 17 Best Paper awards, including [CPE by Xiaohan Wang and colleagues](https://guangweigao.github.io/paper/26-ACMMM-CPE.pdf#page=1), a method for real-time enhancement of ultra-high-definition low-light images. The corresponding author’s response **“大胆复现”**—roughly, “go ahead and reproduce it”—became a focus of the discussion.

## November 17–18: the corresponding author responds

According to [AccessPath’s report](https://www.accesspath.com/ai-models/acm-mworamqzofb6), Zheng first encouraged reproduction and subsequently said inadequate oversight had led the team to decide on withdrawal. In the interview, he denied algorithm fabrication and said a withdrawal request had been submitted.

## How the author explained the change

A [repost of PaperWeekly’s account](https://www.shuwu5.cn/article/7131.html) includes the public statement image:

![Zhuoran Zheng's withdrawal statement as reproduced in the PaperWeekly report](assets/withdrawal-statement.jpg)

The account is named **Zhuoran Zheng**. Its statement attributes problems in the paper to inadequate supervision and announces a decision to withdraw. The corresponding author made this statement; first author Xiaohan Wang is a separate person.

The [interview described by AccessPath](https://www.accesspath.com/ai-models/acm-mworamqzofb6) also records Zheng denying a “paper mill” allegation and using **“我可以发毒誓”** (“I can swear a solemn oath”). He said he had not charged a fee and had advised the first author as a friend. On citations, he explained that he was advising many students and had not checked every reference. These are his responses and explanations. Experimental concerns remain questions for the paper, weights, and reproduction conditions to address.

## What others reproduced

According to [PaperWeekly’s account](https://www.shuwu5.cn/article/7131.html), a third party using existing pretrained weights achieved results close to those reported. This supports the feasibility of a similar architecture, while leaving questions about fair baseline training and the geometric module’s contribution unresolved.

## Checking the references

Reference 47 can be checked against the same-title paper’s [DBLP record](https://dblp.org/rec/journals/twc/LiZZC20.html), and reference 51 against the original [ECCV proceedings entry](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4080_ECCV_2022_paper.php). The issue with reference 12 is reported by PaperWeekly.

| Entry | Information listed in CPE | Comparison with public records |
| --- | --- | --- |
| [12] | A mobile-device image-detail-enhancement paper, labeled ECCV 2024 | PaperWeekly reports finding no matching title in that conference’s 2024 proceedings. |
| [47] | Chien-Sheng Wu et al.; 2023; pages 45–58 | En Li et al.; 2020; pages 447–457. The first author, year, and page range differ. |
| [51] | Jiawei Shen and Jiawei Zhang | The authors in the corresponding ECCV 2022 record are Jiajun Shen and Jia Li. |

## Procedural status

AccessPath reports that the conference chairs received the authors’ withdrawal request. Zheng acknowledged citation problems and denied algorithm fabrication. This reports an application for withdrawal; a final conference action should be established from an official announcement.

## Paper identification

Clifford-Algebra-Based Geometric Feature Fusion for Real-Time UHD Low-Light Image Enhancement

DOI: 10.1145/3767308.3835165

## Sources and scope

- [Official ACM MM awards](https://2026.acmmm.org/site/awards.html): 17 Best Papers, including CPE.
- [CPE paper](https://guangweigao.github.io/paper/26-ACMMM-CPE.pdf#page=1): DOI 10.1145/3767308.3835165; the cited reference entries.
- [AccessPath report](https://www.accesspath.com/ai-models/acm-mworamqzofb6): interview responses and the reported receipt of a withdrawal request.
- [PaperWeekly account, reposted](https://www.shuwu5.cn/article/7131.html): November 19; reproduction conditions, citation questions, and statement image.
- [DBLP record](https://dblp.org/rec/journals/twc/LiZZC20.html): the same-title paper for reference 47, DOI 10.1109/TWC.2019.2946140.
- [ECCV proceedings](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4080_ECCV_2022_paper.php): author spellings for reference 51.

## Reflection

A Best Paper award brings visibility and should also encourage fuller evidence. Citation errors, comparison settings, and reproduction differences require separate examination, with a clear record of what authors acknowledge, how they explain it, and what the conference decides. Coauthorship entails checking and correction responsibilities within each contributor’s role; scrutiny cannot be left entirely to the public after an award. Routine code inspection, bibliography checks, experimental spot checks, and dispute handling would ground confidence in awards in verifiable research. Timely correction, adequate explanation, and proportionate accountability are also part of research quality.
