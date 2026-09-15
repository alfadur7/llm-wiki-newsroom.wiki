# Overview

> ⚠️ **Sample.** An AI-generated demo of [LLM Wiki Newsroom](https://github.com/alfadur7/llm-wiki-newsroom) — the "open source AI" topic is just the example corpus.

<!-- AUTO:STATS BEGIN -->
This wiki is a knowledge base comprising **4 source documents** (2024~2025), **5 entities**, **6 concepts**, **3 field overviews**, **1 analysis reports**, **0 associative trails**, and **0 timelines**.

Sources are automatically classified into 3 topic clusters via Leiden topology clustering: **Open-Source AI Definition(4)**, **Open Weights(1)**, **Licensing & Open-Washing(3)**. A single source may span multiple clusters (listed in every catalog where its weight is ≥0.3); for the full cluster list and members, see [index](Home) or `graph/_clusters.json`.
<!-- AUTO:STATS END -->

This wiki maps the debate over what "open source" should mean for AI systems. The corpus gathers the [OpenSourceInitiative](OpenSourceInitiative)'s 2024 attempt to fix a definition, the endorsement and criticism it drew, and the looser "open weights" releases that dominate the market in practice. Three groupings organize the field: the formal definition and its data dispute, the weights-only middle ground, and the licensing terms and open-washing that surround both. The strongest evidence base sits with the definition grouping, where the [OpenSourceInitiative](OpenSourceInitiative) is the recurring claimant across multiple sources.

## Recent Changes

- 2025-05-19 — A legal primer frames the open-weights middle ground against the strict definition, using [DeepSeek](DeepSeek) R1 as its leading example.
- 2025-01 — [DeepSeek](DeepSeek) releases R1 with MIT-licensed weights but withheld training data, the defining open-weights case.
- 2024-12-05 — Criticism of the definition's omission of open training data is rounded up, led by critics from Debian, the Software Freedom Conservancy, and OSI co-founder Bruce Perens, with the [FreeSoftwareFoundation](FreeSoftwareFoundation) anchoring the position.
- 2024-10-28 — The [OpenSourceInitiative](OpenSourceInitiative) releases the Open Source AI Definition 1.0; [Mozilla](Mozilla) endorses it the same day, and [Meta](Meta)'s Llama 2 is judged non-compliant.

## 1. [Open-Source AI Definition](open-source-ai-definition)

On 2024-10-28 the [OpenSourceInitiative](OpenSourceInitiative) released the Open Source AI Definition 1.0, the first binary standard for open AI: a system either grants the four freedoms — use, study, modify, share — or it does not, and qualifying requires data information, source code, and parameters. OSI validated Pythia, OLMo, Amber, CrystalCoder, and T5, and judged Llama 2 non-compliant.

The grouping's actors split three ways. The [OpenSourceInitiative](OpenSourceInitiative) is the standard-setter; [Mozilla](Mozilla) is the prominent endorser, framing openness as an AI-safety precondition; the [FreeSoftwareFoundation](FreeSoftwareFoundation) anchors a broader critic coalition building a stricter alternative. The anchor concept is [OpenSourceAI](OpenSourceAI), and the contested component is [TrainingData](TrainingData).

The central collision is whether a workable binary standard or a maximalist open-data requirement should define "open." OSI and [Mozilla](Mozilla) back the imperfect-but-clear definition as a workable floor — Mozilla with a stated intent to raise the data bar over time. The critics call the missing training data disqualifying now rather than a defect to refine later. The procedural fact that a 10-person board, not the full membership, approved the definition feeds the dispute.

Details: [the Open-Source AI Definition field](open-source-ai-definition).

## 2. [Open Weights](open-weights)

[DeepSeek](DeepSeek)'s R1, released 2025-01 under the MIT license with public weights but a withheld training corpus, is the defining case of the weights-only middle ground. It drew attention partly on a roughly $6 million training-cost claim — a fraction of what similarly performing LLMs cost to train — that made a cheap-to-adapt release commercially compelling.

The grouping centers on [DeepSeek](DeepSeek) as provider and on two concepts: [OpenWeights](OpenWeights), the posture of publishing parameters while keeping data secret, and [FineTuning](FineTuning), the adaptation capability that makes such a release useful. It is defined by contrast with the fuller [OpenSourceAI](OpenSourceAI) standard rather than by the size of its roster; the source counts three further releases as open weights that this wiki does not yet document.

The tension is practical adaptability against genuine transparency. Publishing weights lets users fine-tune without retraining, but the withheld data and algorithms mean the model cannot be fully audited, reproduced, or inspected for bias — which is precisely the partial release the strict definition was written to exclude.

Details: [the Open Weights field](open-weights).

## 3. [Licensing & Open-Washing](licensing-open-washing)

This grouping covers the terms and rhetoric of "open" AI. [Meta](Meta)'s Llama, released in early 2023 under a custom community license with usage restrictions, is the reference case the [OpenSourceInitiative](OpenSourceInitiative) cites as non-compliant and as the canonical example of open-washing.

Licensing is where open-source AI diverges from software: permissive families (MIT, Apache) and copyleft families (GPL) were written for code, but a model adds data and weights that no software license covers. [ModelLicensing](ModelLicensing) and [OpenWashing](OpenWashing) are the anchor concepts; [Meta](Meta) is the contested issuer, with [OpenSourceInitiative](OpenSourceInitiative) judging and [Mozilla](Mozilla) advocating.

The collision is whether a familiar permissive license is sufficient signal of openness or whether component completeness is the real test. [DeepSeek](DeepSeek) R1's MIT-licensed-but-data-less release shows the two are independent, and as "open source" enters regulation, a soft line lets restricted models claim benefits meant for open ones.

Details: [the Licensing & Open-Washing field](licensing-open-washing).

## Cross-Domain Threads

**One word, three standards.** The whole corpus is a fight over a single phrase. The definition grouping wants "open source" to mean the four freedoms plus reproducible components; the open-weights grouping uses "open" to mean runnable-and-adaptable; the licensing grouping shows how the word gets attached to releases that satisfy neither. The [OpenSourceInitiative](OpenSourceInitiative)'s binary definition is the attempt to collapse these three readings into one, and the resistance to it — from the [FreeSoftwareFoundation](FreeSoftwareFoundation) on one flank and from market practice on the other — is what keeps the field unsettled.

**Training data as the fault line.** [TrainingData](TrainingData) is the component that recurs across all three groupings. The definition grouping fights over whether it must be released, the open-weights grouping is defined by withholding it, and the licensing grouping shows that a permissive license says nothing about it. Whether "open" requires open data is therefore the single question that, once answered, would resolve most of the surrounding disputes at once.

