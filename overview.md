# Overview

> ⚠️ **Sample.** An AI-generated demo of [LLM Wiki Newsroom](https://github.com/alfadur7/llm-wiki-newsroom) — the "open source AI" topic is just the example corpus.

<!-- AUTO:STATS BEGIN -->
This wiki is a knowledge base comprising **66 source documents** (2023~2026), **15 entities**, **12 concepts**, **3 field overviews**, **1 analysis reports**, **0 associative trails**, and **0 timelines**.

Sources are automatically classified into 3 topic clusters via Leiden topology clustering: **Open Weights(51)**, **Open-Model Governance(5)**, **Open-Source AI Definition(39)**. A single source may span multiple clusters (listed in every catalog where its weight is ≥0.3); for the full cluster list and members, see [index](Home) or `graph/_clusters.json`.
<!-- AUTO:STATS END -->

This wiki maps the argument over what "open source" should mean for AI models. At its center is the OSI ([Open Source Initiative](OpenSourceInitiative)), whose 2024 [Open Source AI Definition](OpenSourceAI) drew an endorsement from [Mozilla](Mozilla) and a stricter rival test from the [Free Software Foundation](FreeSoftwareFoundation). Around it sit [open-weights](OpenWeights) releases from [Meta](Meta), [DeepSeek](DeepSeek), [OpenAI](OpenAI) and [Moonshot AI](MoonshotAI), with the [licenses](ModelLicensing) they ship under and the [open-washing](OpenWashing) charges they draw. Between the two sit the rules and builders that give the label force: the [EU AI Act](EUAIAct), the [Linux Foundation](LinuxFoundation)'s [OpenMDW](OpenMDW) license, and fully open releases from [Ai2](Ai2) and [EleutherAI](EleutherAI).

By 2026 two older fights had reached the same pitch as the definition dispute. One asks whether published weights serve or threaten [safety](AISafety), and brings in [Anthropic](Anthropic). The other asks when [distillation](Distillation) of a rival's model becomes theft, a charge US labs and officials level at Chinese labs. [Training data](TrainingData) is the component every camp returns to, and nearly two years after the definition the record holds no revision of it.

## Recent Changes

- 2026-09-16 — An OSI blog post by Katie Steen-James sorts AI systems into closed, open-weight and Open Source, placing open weights one rung below the definition. [OpenSourceInitiative](OpenSourceInitiative)
- 2026-09-15 — A Register column quotes former OSI executive director Stefano Maffulli calling the OSI's review of the OpenMDW license "tainted by an ideological bias". [StefanoMaffulli](StefanoMaffulli)
- 2026-09-10 — Anthropic reports nearly 200 million exchanges across five distillation campaigns against its Claude models, the largest of which it attributes to Alibaba. [Distillation](Distillation)
- 2026-08-21 — LWN (Linux Weekly News) reports that the OSI's list discussion of OpenMDW wound down with no approval in sight. [OpenMDW](OpenMDW)
- 2026-08-10 — Meta releases the 30-billion-parameter Muse Glimmer under Apache 2.0, without its training data or training code. [Meta](Meta)
- 2026-08-04 — TechCrunch reports a SaferAI finding that Z.ai's open-weight model refused none of the offensive cyber or biology tasks it was given. [AISafety](AISafety)
- 2026-07-27 — Moonshot AI opens the Kimi K3 weights, and Anthropic CEO Dario Amodei writes that Anthropic has never advocated a ban on open-weights models. [MoonshotAI](MoonshotAI)

## 1. [Open-Source AI Definition](open-source-ai-definition)

On 2024-10-28 the OSI published version 1.0 of the OSAID ([Open Source AI Definition](OpenSourceAI)), 16 months after a kickoff at [Mozilla](Mozilla)'s San Francisco office. The [reference text](osi-open-source-ai-definition) makes it a pass/fail test: a system must grant the freedoms to use, study, modify and share it without asking permission. Those freedoms rest on detailed data information, complete code and the model parameters, not on the [training data](TrainingData) itself. Mozilla [endorsed the text](mozilla-celebrates-osaid) the same day.

The [OSI](OpenSourceInitiative) is the steward, and [Stefano Maffulli](StefanoMaffulli), then its executive director, was its public voice through the release. [Open Future](open-future-osaid-step-forward) accepts the floor but would have reserved "open source" for systems with open data. The data-required critics gather around the FSF ([Free Software Foundation](FreeSoftwareFoundation)), joined by OSI co-founder Bruce Perens and a [Debian proposal](debian-ai-models-dfsg) by Mo Zhou, [withdrawn before a vote](debian-ai-gr-withdrawn) on 2025-05-08. The form critics, such as [Yaniv Benhamou and Michel Reymond](osaid-take-it-or-leave-it) of the University of Geneva, prefer graded openness such as the [Model Openness Framework](ModelOpennessFramework).

The text drew disputes over substance, form and standing. The OSI's FAQ (frequently asked questions), as [The New Stack](case-against-osaid) quotes it, wants open-source AI to exist "in fields where data cannot be legally shared, for example medical AI". The FSF's [draft criteria](fsf-free-ml-application-criteria) answer that an application is not free unless its data and processing scripts respect the four freedoms. On standing, Debian developer Sam Johnston notes that the OSI's 10-person board, not its membership, approved the text, and the Software Freedom Conservancy's [Bradley M. Kühn](sfc-osaid-erodes-open-source) ran for that board to have it repealed.

The OSI calls its validation results, which failed Llama 2 among others, "not certifications of any kind," and says it "will not validate or review individual AI systems". Its rulings on [Meta](Meta)'s Llama rest instead on the older OSD ([Open Source Definition](OpenSourceDefinition)): a [2023 post](osi-meta-llama-2-license-not-open-source) found the Llama 2 license fails its non-discrimination points 5 and 6. A [2025 follow-up](osi-meta-llama-license-still-not-open-source) says Llama 3.x still fails, without needing the newer definition. The opposition has outlasted the release: in 2026-09 [The Register](open-weights-not-open-source-label-dispute) carried Kühn and Red Hat's Richard Fontana calling for repeal, in a statement it does not date.

Details: [the Open-Source AI Definition field](open-source-ai-definition).

## 2. [Open-Model Governance](open-model-governance)

On 2025-07-31 the European Commission issued its guidelines for general-purpose AI providers, and on 2026-08-02 its enforcement powers began. That rule, a license seeking the OSI's approval and a set of fully open builders form a bridge between the other two groupings rather than a debate of its own. What they share is the power to make an "open" label count in those neighbors' arguments. Of the wiki's 66 sources, one, [TechCrunch's report on EleutherAI's Common Pile](eleutherai-common-pile-dataset), belongs chiefly here and 31 others bear on it; five, that one included, bear closely enough to be catalogued under it.

The rules center on the [EU AI Act](EUAIAct): under the Commission's [guidelines](eu-gpai-provider-guidelines), models "released under a free and open-source license" can be spared some GPAI (general-purpose AI) duties. The sources record no enforcement action since the Commission's powers began. A [guide by Cailean Osborne and co-authors](eu-ai-act-gpai-guide-open-source-developers), hosted by [Hugging Face](HuggingFace), lists three conditions: an open license, public weights and architecture, and no monetization. It states that it is not legal advice, much as the Commission calls its guidelines not legally binding.

The [Linux Foundation](LinuxFoundation) asked the OSI to approve [OpenMDW](OpenMDW), one permissive grant over weights, code, documentation and data that [NVIDIA plans to adopt](openmdw-1-1-nvidia-adoption). On the OSI's list, as [LWN reports](lwn-openmdw-license-review), Pamela Chestek called its rights-clearing duty "an impossibility generally," and LWN's Jonathan Corbet concluded that the OSI did not appear ready to approve it. The builders are [Ai2](Ai2), [EleutherAI](EleutherAI) and the Swiss team behind [Apertus](apertus-fully-open-multilingual-llm), who publish data and code to show what a full release looks like. EleutherAI's benchmark results for the Common Pile and Apertus's "fully open" claim are their makers' own, with no outside test in the sources.

Three tensions, each imported from a neighbor, run through the bridge. On legal payoff vs label discipline, the guide's authors welcome the exemption as easing compliance, while [Steven J. Vaughan-Nichols](open-secret-of-open-washing) calls the reward an incentive to [open-wash](OpenWashing). On one grant vs who bears risk, the Linux Foundation's Mike Dolan defends OpenMDW's termination clause as symmetry, while OSI reviewers say it puts rights-clearing and litigation risk on recipients. On whether open data suffices, EleutherAI's Stella Biderman rejects "the common idea that unlicensed text drives performance". Open Future's Alek Tarkowski and Paul Keller had argued in 2024 that open resources are too thin for large models.

Details: [the Open-Model Governance field](open-model-governance).

## 3. [Open Weights](open-weights)

[Open weights](OpenWeights) means publishing a model's trained parameters while keeping its training data and training code private. [Meta](Meta) shipped [Llama 2](llama-2-meta-microsoft) that way in 2023-07, [DeepSeek](DeepSeek) put [R1](deepseek-r1-release) under the MIT License in 2025-01, and [OpenAI](OpenAI)'s [gpt-oss](welcome-gpt-oss-openai) followed in 2025-08 under Apache 2.0. A [legal primer](open-source-ai-models-how-open) from the law firm Hunton notes that users can [fine-tune](FineTuning) such a model but cannot fully understand or reproduce it, biases included, without its data and algorithms.

The grouping pairs the releasers Meta, DeepSeek, OpenAI, [Mistral AI](MistralAI) and [Moonshot AI](MoonshotAI) with [Anthropic](Anthropic), the frontier lab arguing the risk side and accusing Chinese labs of distilling its models. By 2026 Chinese open-weight models led in use: [VentureBeat](meta-muse-glimmer-apache-2-0) reports that they took roughly 61% of the tokens consumed on OpenRouter, a service routing requests to many models, by 2026-05. Of the 51 sources on this grouping, 39 belong chiefly to it; about half are press reports and columns, and only two are academic papers. Its evidence grade is therefore mostly analysis, with facts resting on license texts, release specifications, company-run counts and a few outside evaluations.

Licensing is the layer where the release label and the terms part ways. The [Llama 3.1 Community License](llama-3-1-community-license) withholds its grant above 700 million monthly active users and binds use to an Acceptable Use Policy, which Meta defends as a guardrail. Since 2025 the big releases have moved toward standard grants, Meta's own Muse Glimmer among them, though [Chinmayi Sharma](open-weight-diplomacy-digital-silk-road) reports that the Kimi K3 license makes large hosts sign a separate agreement. In their [FAccT '24 survey](rethinking-open-source-generative-ai) (Conference on Fairness, Accountability, and Transparency), Radboud's Liesenfeld and Dingemanse find roughly the bottom third of text generators share only weights.

On risk, both sides of the safety fight accept that published weights cannot be recalled. The [2026-07-24 open letter](open-weights-american-ai-leadership), hosted by Microsoft and signed by more than 270 companies and organizations including Meta, OpenAI and Mozilla, answers with outside scrutiny. [Amodei](anthropic-position-open-weights-models) instead asks that every capable model, open or closed, be [safety](AISafety)-tested first.

Critics such as [David Evan Harris](open-source-ai-uniquely-dangerous) warn that safeguards can be stripped from released weights. SaferAI's test of [Z.ai's GLM-5.2](open-weight-models-frontier-safety-gap) is the one measured risk result, and it probed the safeguards Z.ai shipped, not stripped ones. On [distillation](Distillation), OpenAI and Anthropic accuse Chinese labs of harvesting their outputs, while [Tom Uren](knives-out-open-weight-ai-models) cites OpenAI's head of strategic futures, Dean Ball, doubting it explains Kimi K3's performance.

Details: [the Open Weights field](open-weights).

## Cross-Domain Threads

### One word, several judges

Across all three groupings, the label "open source" has no single owner. [Meta](Meta) applies it to Llama, and its spokesperson told [TechCrunch](techcrunch-osaid-official-definition) that "there is no single open source AI definition". [Mark Zuckerberg](MarkZuckerberg) kept the claim in 2026, writing at Muse Glimmer's release that "Meta is a strong supporter of open source". Against Meta stand the [OSI](OpenSourceInitiative)'s license rulings and the [FSF](FreeSoftwareFoundation)'s finding that the Llama 3.1 license fails freedom 0, the freedom to use the model for any purpose.

The record on this is uneven: Meta's side rests on first-person announcements and one spokesperson statement that never answers the clause-by-clause reading of its license. By [Maffulli](StefanoMaffulli)'s account, talks with the OSI moved Google and Microsoft off the label but not Meta. The charge now reaches Chinese releases too. In a 2026-07-25 essay written before the release, JJ Jasser [calls Kimi K3](open-washing-four-criteria) at best an open-weight model, and calling it open source "a category error."

No party can make its reading stick. Kühn notes that the OSI never secured a trademark on the term, and TechCrunch reports that the OSI has no enforcement mechanism of its own and counts Meta among its funders. After a Sloan Foundation grant of about $250,000 meant to lessen that reliance, Maffulli [told TechCrunch](what-does-open-source-ai-mean) the OSI "could say goodbye to Meta's money anytime". The OSI's [2026-09-16 post](osi-open-weights-good-open-source-better) sorts systems into closed, open-weight and Open Source, a three-rung ladder with its definition as the only top rung.

### Training data as the fault line

[Training data](TrainingData) is the component all three groupings keep returning to. The definition grouping argues over whether it must be released, the weights grouping is defined by withholding it, and the fully open builders publish it. Some critics narrow the objection to the data's legal status: Lightning AI's Luca Antiga says that by neglecting training-data licensing, the OSI leaves "a gaping hole". [Meta](Meta) calls its handling of training-data details a "cautious approach" while rules such as California's training-transparency law evolve.

Open releases of data exist but stay below frontier scale: [Ai2's OLMo 7B](hello-olmo-truly-open-llm) shipped in 2024-02 with its three-trillion-token Dolma corpus and the code that builds it. The largest in the record, [Apertus](apertus-fully-open-multilingual-llm), reached 70B parameters in 2025-09, trained on 15 trillion tokens across more than 1,000 languages. A [companion analysis](open-source-ai-every-camp-standard) finds no release documented as meeting both the OSI's bar and the open-data one.

### Regulation raises the stakes before the evidence arrives

Law is starting to attach consequences to the label: under the [EU AI Act](EUAIAct), openly licensed models may be exempt from certain duties. The OSI says its definition aims at a common understanding "to educate policy makers" and a line against [open-washing](OpenWashing). The FAccT survey's authors warned in 2024 that the exemption makes open-source status attractive as a way around documentation duties. The OSI [reports](osi-eu-code-of-practice-open-source) that after its objections, the third draft of the EU's Code of Practice made acceptable-use policies optional, an attribution resting on the OSI's own account.

In the United States the argument is about release itself. The NTIA ([National Telecommunications and Information Administration](ntia-open-model-weights-report)) advises monitoring open weights rather than immediately restricting them. [Sayash Kapoor and 24 co-authors](societal-impact-open-foundation-models) find research insufficient to characterize their marginal misuse risk. In 2026 [Anthropic](Anthropic)'s Amodei answered reports of a possible ban on US use of Chinese open-weights models by backing chip controls, a distillation crackdown and mandatory testing instead.

[Distillation](Distillation) carried the dispute from technique to trade policy. [OpenAI](OpenAI) told a House committee in a [2026-02-12 memo](openai-deepseek-free-riding-distillation) that accounts tied to DeepSeek employees pulled its outputs through obfuscated routers. After Kimi K3's launch, White House adviser Michael Kratsios accused Moonshot AI of "covert industrial distillation," and Anthropic's [2026-09 report](anthropic-distillation-campaigns-alibaba-moonshot) followed.

The counts are the accusers' own. DeepSeek denied before Nature's referees that [R1](secrets-of-deepseek-r1-landmark-paper) copied OpenAI outputs, an answer to the 2025 suspicion; no source records a reply to the 2026 accusations. The open letter asks policymakers not to "conflate legitimate model-development techniques with misappropriation."

## What the Record Can Settle

Neither side in any grouping yet has the evidence to settle its central premise. Nearly every claim rests on attribution to a named claimant, and the evidence grade is mostly analysis and forecast rather than measured fact. The measured material is thin: the FAccT survey's scores, SaferAI's single evaluation, and company counts such as Anthropic's, which no outside party has verified in the sources.

The record is also uneven in time. The release, safety and distillation sources run into 2026-09, as do the repeal call and the OpenMDW dispute, while the newest source on the definition's data clause dates from 2025-06. As of 2026-09-30 the record holds no revision of the definition and no output from its amendment committee. Debian's proposal was withdrawn before a vote, the OpenMDW review wound down without approval, and Kühn's board run has no recorded outcome.

