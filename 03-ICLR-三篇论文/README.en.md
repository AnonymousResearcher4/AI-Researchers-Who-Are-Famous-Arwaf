# Three ICLR submissions with the same authors withdrawn — Tsinghua AIR — Dongting Li and Jianzhu Ma

[简体中文](README.md) | [English](README.en.md)

**The same authors, identical timings at five budgets, and three submissions now listed as withdrawn.**

The screenshot lists all three papers. Their experimental tables and timing descriptions are compared below.

![PODA, RAFA, and MOSAIC list the same authors and are all marked Withdrawn Submission](dd0b37e33da473f89cd0b2cc88ca77ca.png)

Shared authorship, reported numbers, and the continuing public archive connect PODA, RAFA, and MOSAIC after withdrawal.

> **Editorial assessment** — Shared experiments need clear provenance, and withdrawal status needs accurate reporting.

**Authors of all three papers:** Dongting Li, Xinheng He, Jingjie Ning, Jianzhu Ma.

**Doctoral adviser:** First author Dongting Li is advised by Jianzhu Ma (马剑竹).

The papers propose different methods but report exactly the same per-sample runtime at five budgets from 20 to 400 steps. The descriptions beneath the tables are particularly important to interpreting that agreement.

## All three are withdrawn and list the same authors

The OpenReview publication-list screenshot shows **PODA, RAFA, and MOSAIC**, each with the author order Dongting Li, Xinheng He, Jingjie Ning, Jianzhu Ma. All carry the label **ICLR 2027 Conference Withdrawn Submission**. Each modification date is December 17; that field is a page-modification date and does not specify the reason for withdrawal or the exact time a withdrawal was requested.

The corresponding records are [MOSAIC, #16014](https://openreview.net/forum?id=A2g2PMJBk1), [RAFA, #16081](https://openreview.net/forum?id=aRCnhTjvwp), and [PODA, #16089](https://openreview.net/forum?id=Ts4GQeHYvY).

## Withdrawal leaves a public archive

ICLR’s [withdrawal policy](https://iclr.cc/Conferences/2027/AuthorGuidelines) says that submissions withdrawn after the paper deadline remain publicly hosted, are immediately de-anonymized, and cannot be deleted. The archive therefore remains available after review ends. Withdrawal describes a procedural status; questions about experimental provenance and related submissions require their own examination of papers, reviews, and versions.

## The adviser relationship comes from the author’s homepage

[Dongting Li’s homepage](https://ldt29.github.io/) identifies him as a PhD student at Tsinghua University’s Institute for AI Industry Research (AIR), advised by **Jianzhu Ma**. [Tsinghua AIR’s profile](https://air.tsinghua.edu.cn/info/1046/1830.htm) identifies Ma as 马剑竹 and a doctoral supervisor. The screenshot also lists Ma as a coauthor of all three submissions. These relationships are checkable background; contributions and responsibility for specific work require contribution statements, research records, and the conference’s assessment.

## Authors and affiliations on MOSAIC’s page

[MOSAIC’s OpenReview page](https://openreview.net/forum?id=A2g2PMJBk1) shows the withdrawn-submission label and a last-modified date of December 17, 2026, with this author order:

| Author | Superscript and affiliation shown | Explanation |
| --- | --- | --- |
| Dongting Li | ¹ Tsinghua University; tsinghua.edu.cn | Tsinghua University |
| Xinheng He | ² LinGang lab; lglab.ac.cn | LinGang Laboratory |
| Jingjie Ning | ³ School of Computer Science; cs.cmu.edu | Carnegie Mellon University School of Computer Science |
| Jianzhu Ma | No affiliation superscript on this page | His [lab website](https://majianzhu.com/) lists appointments at Tsinghua’s Department of Electronic Engineering and AIR |

![MOSAIC page showing public authors, affiliations, and Withdrawn Submission status on December 17, 2026](assets/openreview-authors.jpg)

The screenshot records the page’s authors and affiliations. The comparisons below use the three paper PDFs; the page does not state a withdrawal reason.

## What the three methods examine

[#16014 MOSAIC](https://openreview.net/forum?id=A2g2PMJBk1) studies structural memory, [#16081 RAFA](https://openreview.net/forum?id=aRCnhTjvwp) reward-aligned flow tuning, and [#16089 PODA](https://openreview.net/forum?id=Ts4GQeHYvY) privileged on-policy distillation. The source tables and timing descriptions follow.

![MOSAIC page 22, Table 13 and section D.8, explicitly include memory retrieval and memory-module computation](timing-1.png)

MOSAIC: PDF page 22, Table 13 and section D.8.

![RAFA page 30, Table 13, and page 29, section E.7, describe end-to-end sampling](timing-2.png)

RAFA: PDF page 30, Table 13; page 29, section E.7.

![PODA page 18, Table 8, described on page 19 in section D.4 as reference timings for the base pipeline](timing-4.png)

PODA: PDF page 18, Table 8; page 19, section D.4.

## Why the five timings deserve a side-by-side reading

At 20, 50, 100, 200, and 400 steps, all three tables report **1.963, 3.813, 6.531, 11.346, and 21.546 seconds per sample**. The stated measurement boundaries matter alongside the numbers.

MOSAIC’s section D.8 on page 22 says the timing is:

> “including memory retrieval and memory-module computation”

PODA’s section D.4 on page 19 calls its figures **“reference timings”** for the base generative pipeline. RAFA describes end-to-end sampling on a single H20 with batch size 4. The images preserve those descriptions.

A shared reference timing could explain repeated numbers. MOSAIC’s explicit inclusion of its memory module raises a further question: which runs produced the five timings, which operations were included, and do the tables share base-pipeline measurements or represent complete method-specific timings? Original logs could resolve this. Identical tables alone do not establish fabricated experiments.

## What the matching results establish

Aligning selected baseline results across seven task comparisons gives **62 of 64 cells identical across all three papers**, requiring the same printed main value and accompanying standard deviation. For the corresponding final-method entries, **0 of 64** match across all three. This is a comparison of selected table entries, not a whole-paper similarity percentage.

The scope is shown below. Locations are physical PDF page / table number. Baselines are MOSAIC (off), RAFA, and PODA (base). Cells may be statistically dependent.

| Task / targets | MOSAIC page / table | RAFA page / table | PODA page / table | Identical across all three / selected cells |
| --- | --- | --- | --- | --- |
| Design / 93 | 6 / 1 | 6 / 2 | 6 / 1 | 21 / 23 |
| Design / 50 | 7 / 2 | 7 / 4 | 7 / 2 | 8 / 8 |
| Prediction / 93 | 8 / 4 | 6 / 1 | 9 / 5 | 7 / 7 |
| Prediction / 50 | 7 / 2 | 7 / 4 | 9 / 5 | 7 / 7 |
| Refolding / 93 | 8 / 3 | 7 / 3 | 19 / 10 | 7 / 7 |
| Refolding / 50 | 24 / 16 | 31 / 15 | 19 / 11 | 7 / 7 |
| Interface / 50 | 23 / 15 | 8 / 5 | 7 / 3 | 5 / 5 |
| Total | — | — | — | 62 / 64 |

## How conference rules apply

The [ICLR 2027 author guidelines](https://iclr.cc/Conferences/2027/AuthorGuidelines) prohibit substantially similar parallel submissions and ordinarily reveal author names at the end of review. Shared benchmarks, disclosures about related submissions, and any policy violation require records and conference assessment. A withdrawal label is not itself a misconduct finding.

## Full paper titles

- MOSAIC: Conditional Structural Memory for Antibody and Nanobody Design
- RAFA: Reward-Aligned Flow Tuning for Antibody and Nanobody Design
- PODA: Privileged On-Policy Distillation for Antibody and Nanobody Design

## Additional timing descriptions

![RAFA page 29, section E.7](timing-3.png)

RAFA: PDF page 29, section E.7.

![PODA page 19, section D.4](timing-5.png)

PODA: PDF page 19, section D.4.

## Sources and scope

- [Dongting Li’s homepage](https://ldt29.github.io/): doctoral affiliation and adviser.
- [Tsinghua AIR faculty profile](https://air.tsinghua.edu.cn/info/1046/1830.htm) and [Ma Laboratory](https://majianzhu.com/): Ma’s name, appointments, and supervisory role.
- [ICLR author guidelines](https://iclr.cc/Conferences/2027/AuthorGuidelines): dual-submission restrictions, withdrawal archive, and de-anonymization.
- The OpenReview publication-list screenshot above: shared authors and withdrawn status for all three.
- [MOSAIC #16014](https://openreview.net/forum?id=A2g2PMJBk1): author-page screenshot; PDF page 22, Table 13, and the baseline tables identified above.
- [RAFA #16081](https://openreview.net/forum?id=aRCnhTjvwp): PDF page 30, Table 13, page 29, section E.7, and the baseline tables above.
- [PODA #16089](https://openreview.net/forum?id=Ts4GQeHYvY): PDF page 18, Table 8, page 19, section D.4, and the baseline tables above.

## Reflection

The broader question is how often comparable concerns could be noticed at conferences whose review materials are not public. ICLR’s records permit side-by-side comparison of papers, authors, versions, and status. Where only a few reviewers can see those materials, connections across submissions and venues depend more heavily on chance discovery. Preventing duplicate submission and inaccurate experiments calls for related-submission disclosures, cross-venue checks, retained experiment logs and per-sample results, and review of key evidence by coauthors and supervisors before submission. Complaints, investigation, replies, and corrections need traceable records. Withdrawal should retain the academic documentation needed to explain outstanding questions. Public records create an opening for scrutiny; fair, sustained investigation and appropriate accountability turn that scrutiny into improvement.
