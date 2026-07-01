# Open-Source AI Definition

> ⚠️ **Sample.** An AI-generated demo of [LLM Wiki Newsroom](https://github.com/alfadur7/llm-wiki-newsroom) — the "open source AI" topic is just the example corpus. [What is this?](https://github.com/alfadur7/llm-wiki-newsroom)

## Overview

On 2024-10-28 the [OpenSourceInitiative](OpenSourceInitiative) released the [Open Source AI Definition](OpenSourceAI) (OSAID) 1.0, the first attempt to settle what "open source" means once a system is a trained model rather than software alone. The definition is deliberately binary: a system either grants the four freedoms — to use, study, modify, and share for any purpose without permission — or it does not. To qualify, a release must provide three components: data information, complete source code, and model parameters. OSI validated a short list of compliant models (Pythia, OLMo, Amber, CrystalCoder, T5) and judged [Meta](Meta)'s Llama non-compliant.

The definition matters because traditional software licenses never anticipated [TrainingData](TrainingData), weights, and the cost of reproducing a model from scratch. OSI frames a clear binary standard as the precondition for two things its leadership cares about: informing regulators who increasingly write "open source" into law, and curbing [OpenWashing](OpenWashing), the practice of claiming the open-source brand while withholding components. The 4 source pages in this cluster are dominated by `[fact]`- and `[analysis]`-grade claims, with [OpenSourceInitiative](OpenSourceInitiative) as the recurring claimant on the definitional side.

The OSAID was produced through a multi-year co-design process and was endorsed by at least 20 organizations, [Mozilla](Mozilla) prominent among them. Yet the same document that compliant-model validation rests on was approved by OSI's 10-person board rather than a full membership vote — a procedural fact critics return to. The most contested design choice is that OSAID requires "data information" (enough detail to recreate a substantially equivalent system) rather than the raw dataset itself, on the argument that some data, such as medical records, cannot be legally shared.

The cluster therefore organizes around one tension axis: **a workable binary standard vs. a maximalist open-data requirement**. Endorsers ([Mozilla](Mozilla), OSI) argue a shared, imperfect-but-clear definition is more useful to developers and regulators today than waiting for a stricter one; critics led by the [FreeSoftwareFoundation](FreeSoftwareFoundation) hold that without the raw training data the label is hollow, since the data is effectively the source code. How that axis resolves will shape whether "open source AI" converges on one standard or fractures into competing definitions.

## Recent Changes

- 2024-12-05 — Coverage rounds up the growing criticism of the OSAID over its omission of open training data, with [FreeSoftwareFoundation](FreeSoftwareFoundation) figures leading the dissent.
- 2024-10-28 — [OpenSourceInitiative](OpenSourceInitiative) publishes OSAID 1.0 and the validated-model list; [Mozilla](Mozilla) endorses it the same day.
- Stable period since: no new material has entered this cluster in the months following the launch debate.

## Key Entities & Concepts

The cluster splits into three roles. The **standard-setter** is [OpenSourceInitiative](OpenSourceInitiative), author and steward of the OSAID. The **endorser** wing is led by [Mozilla](Mozilla), which frames openness as an AI-safety precondition and defends the data-information requirement as already stricter than most releases. The **dissenter** is the [FreeSoftwareFoundation](FreeSoftwareFoundation), building a stricter open-data alternative. The two anchor concepts are [OpenSourceAI](OpenSourceAI) (the definition itself) and [TrainingData](TrainingData) (the component the camps fight over); [OpenWashing](OpenWashing) is the practice the definition is meant to constrain.

## Subtopics

The **data-information compromise** is the heart of the cluster. OSAID requires enough detail to recreate a substantially equivalent system rather than the raw [TrainingData](TrainingData), a deliberate concession to fields like medical AI where datasets cannot be legally shared. Endorsers read this as pragmatic; the [FreeSoftwareFoundation](FreeSoftwareFoundation) reads it as fatal, holding that data and processing scripts must respect the four freedoms or the model is not free. This axis is analysed in depth in [the open-training-data dispute](open-training-data-requirement).

The **binary-vs-spectrum question** is the second axis. [OpenSourceAI](OpenSourceAI) is intentionally all-or-nothing so that regulators and civil society can tell genuinely open systems from marketing, and so [OpenWashing](OpenWashing) has a clear line to fall on the wrong side of. Critics counter that a binary that admits data-less models simply moves the open-washing line rather than removing it.

- **Procedural legitimacy** — the OSAID was approved by OSI's 10-person board rather than a full membership vote, which critics including OSI co-founder Bruce Perens cite when arguing the standard lacks community mandate.
- **Validation as enforcement** — by publishing a compliant list (Pythia, OLMo, Amber, CrystalCoder, T5) and a non-compliant verdict on [Meta](Meta)'s Llama, OSI turned the definition into a working test rather than an abstract principle.
- **Proof-of-viability models** — fully open-data releases such as OLMo (AI2) and Pythia (EleutherAI) are offered as evidence the open-data path is achievable, undercutting the "niche-only" defense.

## Key Trends & Figures

**Definition milestones**
- 2024-10-28: OSAID 1.0 released by [OpenSourceInitiative](OpenSourceInitiative) after a multi-year co-design process.
- Endorsed by at least 20 organizations on launch, including [Mozilla](Mozilla).

**Compliance verdicts**
- Validated as compliant: Pythia, OLMo, Amber, CrystalCoder, T5.
- Judged non-compliant: [Meta](Meta)'s Llama, for missing components and conflicting license terms.

**Governance signals**
- Approved by a 10-person board rather than full membership.
- 2024-12: a campaign announced to run for the OSI board on a platform to repeal the OSAID.

## Adjacent Domains & Scope

- [Licensing & Open-Washing](licensing-open-washing) — covers the license-term mechanics and the Llama open-washing case; this cluster covers the definition that judges those terms, not the terms themselves.
- [Open Weights](open-weights) — covers the weights-only middle ground that the OSAID explicitly does not accept as fully open; the boundary is the definitional line between "open weights" and "open source."

<!-- AUTO:MEMBERS BEGIN -->
## Key Members (auto-extracted, top 15 by intra-cluster connectivity)

**Entities** (3)
- [OpenSourceInitiative](OpenSourceInitiative)
- [FreeSoftwareFoundation](FreeSoftwareFoundation)
- [Mozilla](Mozilla)

**Concepts** (2)
- [TrainingData](TrainingData)
- [OpenSourceAI](OpenSourceAI)
<!-- AUTO:MEMBERS END -->

<!-- AUTO:SOURCES BEGIN -->
## Sources

4 total — see [Open-Source AI Definition catalog](catalog-open-source-ai-definition).

Top 4 by weight:
- [case-against-osaid](case-against-osaid) _(w=0.67)_
- [mozilla-celebrates-osaid](mozilla-celebrates-osaid) _(w=0.67)_
- [open-source-ai-models-how-open](open-source-ai-models-how-open) _(w=0.43)_
- [osi-open-source-ai-definition](osi-open-source-ai-definition) _(w=0.43)_
<!-- AUTO:SOURCES END -->

