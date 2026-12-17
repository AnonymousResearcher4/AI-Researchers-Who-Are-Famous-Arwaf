# The “40 questions” review controversy — Institution undisclosed — Anonymous reviewer R29m

[简体中文](README.md) | [English](README.en.md)

**One submission, 80 numbered items: the reviewer giving a score of 4 also selected the highest confidence level, 5.**

The opening figures come from the two lists and score fields in [VGR’s review by R29m](https://openreview.net/forum?id=kDhAiaGzrn).

Forty weaknesses and forty questions triggered a debate about reviewing. The original review, the area chair’s explanation, and the eventual acceptance document what happened.

> **Editorial assessment** — A review earns its value by identifying what matters. A long list still needs well-targeted questions.

**Main figure:** VGR’s anonymous reviewer R29m. The public review record does not disclose the reviewer’s name or institution.

**Original record:** R29m identifies the review on the VGR paper’s forum.

A submission received a review listing 40 weaknesses and another 40 questions. Model design, data processing, and additional experiments formed an 80-item response burden. Both the original text and the area chair’s subsequent explanation are publicly traceable.

## The original record really does contain 40 plus 40

The [initial Reddit discussion](https://www.reddit.com/r/MachineLearning/comments/1oyce03/d_a_reviewer_posted_40_weaknesses_and_40_questions/) links three forums. Its author also corrected a link that had been wrong in an earlier post.

One is [VGR: Visual Grounded Reasoning, submission 23089](https://openreview.net/forum?id=kDhAiaGzrn). Reviewer **R29m** numbered both the Weaknesses and Questions sections from (1) to (40), giving 80 items in this single review. The visible rating is 4 and confidence is 5.

| Checkable detail | What the record contains | Why it attracted attention |
| --- | --- | --- |
| Length | 40 weaknesses and 40 questions | A substantial list for the authors to address |
| Experimental requests | Hardware speed, reasoning-chain length, multilingual testing, and more | Readers can assess relevance and the cost of additional experiments |
| Scores | Rating 4; confidence 5 | The scores need to be read alongside the substance of the review |

Some themes, including hardware speed and reasoning-chain length, occur in both lists. Eighty numbered items therefore do not establish 80 independent technical defects. Their necessity can be discussed against the paper’s actual scope.

## What the reviewer asked for

Weakness 40 of [R29m’s review](https://openreview.net/forum?id=kDhAiaGzrn) states:

> “Performance in multilingual scenarios is not tested.”

Other requests concern inference speed on different hardware and how reasoning-chain length affects performance. The questions mention A100, RTX 3090, RTX 4090, and CPU execution, including speed and memory consumption, as well as performance and efficiency under different crop counts. The full paper and review allow readers to assess the priority of these requests.

The combination that drew attention was therefore specific: 40 weaknesses, 40 questions, a rating of 4, and confidence of 5. Confidence expresses the reviewer’s certainty about the assessment; it is a separate field from the paper’s rating.

## How the dispute spread

A [Huxiu repost](https://m.huxiu.com/aibrief/10047.html) described the long-review format with a gaming-inspired “40+40” nickname and covered discussion following the sharing of screenshots. Its discussion extended to AI-assisted reviewing; the original review page does not disclose what writing tools were used.

The initial thread also links [8qk6eUnvbH](https://openreview.net/forum?id=8qk6eUnvbH) and [GlXyFjUbfN](https://openreview.net/forum?id=GlXyFjUbfN). All three papers appeared in that discussion; their inclusion does not establish that they shared a reviewer.

## What happened later: VGR was accepted

As of December 17, 2026, VGR’s page shows **ICLR 2026 Poster**. The area chair’s Meta Review explains that the associated dispute was set aside to reduce discussion unrelated to the paper itself. The chair also says that this treatment does not establish unprofessional conduct by the original reviewer and opposes personal attacks. The explanation is available on the [same forum](https://openreview.net/forum?id=kDhAiaGzrn).

The [ICLR security-incident statement](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/), published December 3, 2025, confirms an anonymity breach and documents the incident and response. It does not identify R29m.

## Evidence and sources

- [VGR paper, full R29m review, Meta Review, and acceptance](https://openreview.net/forum?id=kDhAiaGzrn).
- [Reddit thread](https://www.reddit.com/r/MachineLearning/comments/1oyce03/d_a_reviewer_posted_40_weaknesses_and_40_questions/), including the corrected link and three forums.
- [Huxiu repost](https://m.huxiu.com/aibrief/10047.html), a secondary account of the public discussion.
- [ICLR incident statement](https://blog.iclr.cc/2025/12/03/iclr-2026-response-to-security-incident/), the official account of the anonymity breach.

## Reflection

A review’s weight should come from the relevance of its questions and evidence capable of changing the assessment. A long list invites scrutiny of which requests are decisive and which extend beyond the research scope; debate about a reviewer should likewise return to checkable professional judgments. Conferences can require reviewers to distinguish critical defects from optional suggestions, let authors concentrate on the key issues, and ask area chairs to explain their choices and correct imbalances. Meaningful replies, opportunities to correct mistakes, and reasoned decisions help keep personal authority and emotion from displacing research evaluation.
