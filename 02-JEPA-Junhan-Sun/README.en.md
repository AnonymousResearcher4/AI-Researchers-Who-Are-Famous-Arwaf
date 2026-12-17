# The first-year PhD student who said he had “completely solved JEPA” — Zhejiang University — Junhan Sun

[简体中文](README.md) | [English](README.en.md)

**“I’ve completely solved JEPA.” The sweeping claim came before the release of the method it announced.**

The statement appears in [IT Home’s report and accompanying image](https://www.ithome.com/1/042/206.htm). Sources for later replies are identified below.

Junhan Sun’s open-source announcement drew Yann LeCun’s attention and community implementations. A separate team led by Wuhan University’s Yao Zhang subsequently published the 360°-JEPA paper.

> **Editorial assessment** — The attention has arrived; the experiments still have to carry the claim.

**Main figure:** Junhan Sun (孙俊涵), a PhD student at Zhejiang University.

**360°-JEPA first author:** Yao Zhang, Wuhan University; the project also lists Zhongguancun Academy and DeepCybo affiliations, with the work completed during a DeepCybo internship.

**Related researcher:** Yann LeCun.

After Sun announced a forthcoming release, other researchers quickly offered two implementations of their own. Assessing his original claim requires knowing how closely those versions resemble the method he announced.

## December 13: an open-source promise draws questions

According to [IT Home’s initial report](https://www.ithome.com/1/042/206.htm) and a [third-party screenshot archive](https://github.com/hhxpoint/solved-jepa), Sun wrote on X that he had completely solved JEPA, anticipated a new multimodal era, and promised an open-source release. Reports link to [this original post](https://x.com/DavidSunok47/status/2132123317746499813).

## From a JEPA breakthrough claim to a judgment about LLMs

The initial announcement combined a technical claim with a promise to release the work. The latter made a method and experiments the natural next things to expect. [IT Home](https://www.ithome.com/1/042/206.htm) preserved an image of the announcement and LeCun’s eyes-emoji response.

The tracking site [JEPA.fyi](https://jepa.fyi/pulse/solved-jepa-tracker/) also transcribed later replies, including:

> “LLMs really are the wrong path.”

This extended the discussion from progress on a JEPA method to a judgment about the direction of large language model research. The quotation here is attributed to the tracker’s transcription. A task-specific improvement, the promise of an architectural approach, and the rejection of another research direction each require their own evidence.

## December 14: LeCun waits for results

According to [JEPA Guide’s timeline](https://jepaguide.com/is-jepa-solved), LeCun first responded with an eyes emoji and later wrote, “We’ll see the results.” This expressed interest in seeing evidence, rather than a technical endorsement.

## December 15–16: the story reaches Chinese short-video platforms

A [December 15 Douyin explainer](https://www.douyin.com/video/7719220925048179978) discussed the announcement’s background. A [December 16 explainer](https://www.douyin.com/video/7719867724814046847) asked what evidence remained missing. Their publicly indexed descriptions concern this announcement; they do not supply independent experimental validation.

## December 17: what the two repositories represent

A [follow-up report](https://m.ithome.com/html/1043216.htm) identified [open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa) and [Roll-JEPA](https://github.com/teee000/Roll-JEPA). The former explicitly describes itself as unofficial; the latter is also a community attempt. Results from these versions cannot directly validate an original method that has yet to be released.

## Yao Zhang echoes the wording; 360°-JEPA has a paper

Wuhan University PhD student **Yao Zhang** also used the “completely solved” formulation, referring to 360° visual representations. A [public mirror](https://www.sotwe.com/Sofilyzia_1) preserves the wording. The [original X post](https://x.com/Sofilyzia_1/status/2132482939594420612) also announced an intended open-source release.

The team’s **360°-JEPA: Latent Prediction Is All You Need** is available on [arXiv](https://arxiv.org/abs/2612.22573): v1 was submitted on December 14, 2026, and v2 on December 15. The [project page](https://deepcybo-physai.github.io/360-JEPA/) lists Yao Zhang with Wuhan University, Zhongguancun Academy, and DeepCybo affiliations, and Yu Wu and Kai Chen as corresponding authors, alongside other collaborators.

![First page of the team's 360°-JEPA project PDF, showing authors, affiliations, and a method illustration](assets/360-jepa-first-page.png)

Source: the first page of the [team’s project PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf). [Read the original PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf).

| Comparison | Sun’s December 13 announcement | 360°-JEPA |
| --- | --- | --- |
| Public claim | JEPA solved; open-source release promised | 360° panoramic visual representations |
| Available material | Announcement, previous projects, and community attempts | Paper, authors and affiliations, project demonstrations |
| Method and results | Details of the announced method were to follow | Predicting teacher representations across rotated views along the same physical ray |
| Scope of evidence | No experimental table for the announced new method accompanied the claim | The paper reports adaptation in about 1.5 GPU-hours and improved rotated segmentation for 15 of 16 backbones |

The method uses corresponding physical viewing rays under spherical camera rotations to adapt ordinary visual encoders to panoramic distortion. It identifies tasks, data, and measurements. As of December 17, 2026, the project offers a paper and interactive demonstrations, while the research-code entry remains a placeholder. These are the paper authors’ reported results.

Yao Zhang and colleagues’ paper and the method Sun announced are work by different research teams. Primary materials are the [arXiv version history](https://arxiv.org/abs/2612.22573), [project page](https://deepcybo-physai.github.io/360-JEPA/), and [PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf).

## 360°-JEPA also faces a code-release question

The [project page’s](https://deepcybo-physai.github.io/360-JEPA/) Code button is disabled and displays **“Code has not been released”**. Its [GitHub repository](https://github.com/DeepCybo-PhysAI/360-JEPA) describes itself as the project page and contains the paper, web scripts, styles, and demonstration assets, without the training and evaluation implementation. Public website source and runnable research code are distinct release milestones.

The open-source promise leaves concrete questions: when will the implementation appear, and will training configurations and model weights be included? The paper and demonstrations support discussion of the approach; training and evaluation code enable others to test its reported performance under matching conditions.

## How could “solved” be tested?

JEPA predicts missing information in representation space. Avoiding representations that collapse to similar outputs and reliably controlling a robot in a new environment measure different abilities. The announcement did not specify a task-level acceptance criterion for its broad claim.

## What to watch next

[IT Home’s December 17 follow-up](https://m.ithome.com/html/1043216.htm) was still tracking the original method’s release. Its task definition, baselines, data splits, and failure cases will determine how specifically “solving JEPA” can be evaluated.

## Sources and scope

- [360°-JEPA project page](https://deepcybo-physai.github.io/360-JEPA/) and [repository](https://github.com/DeepCybo-PhysAI/360-JEPA): release status, affiliations, demonstrations, and website source.
- [Initial IT Home report](https://www.ithome.com/1/042/206.htm): December 15 media report with announcement images.
- [Screenshot archive](https://github.com/hhxpoint/solved-jepa): third-party collection of public statements and earlier projects.
- [Sun’s X post](https://x.com/DavidSunok47/status/2132123317746499813): original-post locator, also represented in media and archives.
- [JEPA.fyi tracker](https://jepa.fyi/pulse/solved-jepa-tracker/): transcription of later replies; not experimental evidence.
- [JEPA Guide timeline](https://jepaguide.com/is-jepa-solved): context for LeCun’s December 14 reply.
- [December 15](https://www.douyin.com/video/7719220925048179978) and [December 16](https://www.douyin.com/video/7719867724814046847) Douyin explainers: publicly indexed descriptions of the discussion.
- [December 17 follow-up](https://m.ithome.com/html/1043216.htm): the community implementations [open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa) and [Roll-JEPA](https://github.com/teee000/Roll-JEPA), neither an official release of Sun’s announced method.
- [360°-JEPA on arXiv](https://arxiv.org/abs/2612.22573), [project PDF](https://deepcybo-physai.github.io/360-JEPA/360-JEPA.pdf), and [Yao Zhang’s post mirror](https://www.sotwe.com/Sofilyzia_1): paper history, reported results, and the separate public statement.

## Reflection

“Solved” attracts attention and creates an obligation to explain. JEPA encompasses multiple tasks and evaluation levels: avoiding representation collapse, improving panoramic perception, and achieving reliable embodied control each require specific evidence. Researchers can state the problem solved, conditions, experiments, and failures; reporting should distinguish announcements, paper results, and independent reproductions. The same standard applies to 360°-JEPA. The timing and scope of its promised code release deserve a clear answer. If the attention generated by sweeping claims were followed for a long time by only a paper and showcase, readers could reasonably ask whether research progress or publicity was driving the presentation. Runnable implementations, transparent release plans, and checkable results would help answer that question. Unreleased code alone does not establish anyone’s motive; subsequent actions provide a firmer basis for judgment. Complete public evidence lets research value withstand the rise and fall of online attention.
