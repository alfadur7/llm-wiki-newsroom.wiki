# Open-Source AI Definition

> ⚠️ **Sample.** An AI-generated demo of [LLM Wiki Newsroom](https://github.com/alfadur7/llm-wiki-newsroom) — the "open source AI" topic is just the example corpus.

## Overview

On 2024-10-28 the OSI (the [Open Source Initiative](OpenSourceInitiative)) [published version 1.0](techcrunch-osaid-official-definition) of the OSAID ([Open Source AI Definition](OpenSourceAI)), its pass/fail test for when an AI system counts as open source. The [reference page](osi-open-source-ai-definition) requires the freedoms to use, study, modify, and share a system without asking permission. Those freedoms rest on detailed data information, complete code, and the model parameters, but not on the [training data](TrainingData) itself. [Mozilla](Mozilla) [endorsed the text](mozilla-celebrates-osaid) the same day, while the FSF ([Free Software Foundation](FreeSoftwareFoundation)) was [drafting a stricter test](fsf-free-ml-application-criteria) of its own.

[Stefano Maffulli](StefanoMaffulli), then the OSI's executive director, announced the effort in 2023-06. LWN (Linux Weekly News) [reports a kickoff meeting](osi-readies-controversial-osaid) at Mozilla's San Francisco office on 2023-06-21. By 2024-03 the OSI had gathered [a group of about 70](tech-industry-open-source-ai-definition-problem) researchers, lawyers, and activists, with staff from [Meta](Meta), Google, and Amazon among them. Drafts [0.0.8](what-does-open-source-ai-mean) and 0.0.9 followed that year, and [InfoWorld](infoworld-osi-unveils-osaid-1-0) reports that more than 25 organizations took part in the co-design. The 26 source pages grouped here run from the OSI's 2023-07 ruling on Meta's Llama 2 license to [a 2026-09-16 OSI blog post](osi-open-weights-good-open-source-better).

The need, in the OSI's framing, comes from a gap in the old tools. Software licenses cover code, but a model's weights and data sit outside them, so the OSD ([Open Source Definition](OpenSourceDefinition)) cannot be applied unchanged. The OSI names two goals: a common understanding for policymakers, and a line against [open-washing](OpenWashing), the use of the label for restricted releases. Law gives that line a payoff, since the [EU AI Act](EUAIAct) exempts some openly licensed models from certain duties. Yet the OSI has no enforcement mechanism, and Chainguard's Dan Lorenc [points out](open-secret-of-open-washing) that no one can be forced to use its definitions. By evidence grade, 278 of the pages' 528 claims are argument by named claimants and 211 are reported fact, and 18 of the 26 pages record a direct disagreement.

The first of three tension axes is **a data-information floor vs an open-data requirement**, which divides the OSI from the FSF and from Debian's data-requirement camp. The second is **one binary line vs graded or lesser standing**: Mozilla prizes a single test, while [legal scholars](osaid-take-it-or-leave-it) prefer [tiers](ModelOpennessFramework) and [Bradley M. Kühn](sfc-osaid-erodes-open-source) seeks repeal. The third is **the steward's test vs the vendor's label**: Meta rejected the definition, and a 2026 essay [calls Moonshot's Kimi K3 open-washing](open-washing-four-criteria). Meanwhile the OSI's former executive director [calls its review of a new model license biased](open-weights-not-open-source-label-dispute). The newest sources do not settle whether a steward with no power beyond persuasion can hold that line.

## Recent Changes

- 2026-09-16 — An OSI post by Katie Steen-James sorts AI systems into closed, open-weight, and Open Source, placing open weights one rung below the OSAID. [OSI blog](osi-open-weights-good-open-source-better)
- 2026-09-15 — Steven J. Vaughan-Nichols reports in The Register that Kühn and Red Hat's Richard Fontana want the OSAID repealed, and that Maffulli calls the OpenMDW review biased. [The Register](open-weights-not-open-source-label-dispute)
- 2026-08-21 — LWN's Jonathan Corbet writes that the OSI does not appear ready to approve the Linux Foundation's OpenMDW license in its current form. [LWN](lwn-openmdw-license-review)
- 2026-07-25 — JJ Jasser argues in Tech Policy Press that Kimi K3 (a Moonshot AI model) is at best an open-weight model and that calling it open source is "a category error." [Tech Policy Press](open-washing-four-criteria)

## Key Entities & Concepts

- **The steward** — the [OSI](OpenSourceInitiative) authors the OSAID, applies the older OSD to model licenses, and reviews new licenses submitted to it. [Maffulli](StefanoMaffulli) led it through the 2024 release and, by 2026-09, had left the executive director post. Carlo Piana chaired [the board that approved version 1.0](infoworld-osi-unveils-osaid-1-0). Jordan Maris wrote [its 2025 Llama post](osi-meta-llama-license-still-not-open-source) and [its 2025 post on the EU rules](osi-eu-code-of-practice-open-source).
- **Endorsers and mediators** — [Mozilla](Mozilla) hosted the kickoff, and its AI strategy lead Ayah Bdeir warns that an "ideologically pristine" standard no builder meets "could end up backfiring." The OSI's website, per The New Stack, lists at least 20 endorsing organizations, and InfoWorld quotes Stanford's Percy Liang and Nextcloud's Frank Karlitschek in support. [Open Future's](open-future-osaid-step-forward) Alek Tarkowski and Paul Keller back the floor but would have given it another name.
- **Data-required critics** — the [FSF](FreeSoftwareFoundation) demands free training data. [Kühn](sfc-osaid-erodes-open-source), Tom Callaway, julia ferraioli, and OSI co-founder [Bruce Perens](case-against-osaid) argue the definition sets the bar too low. Lightning AI's Luca Antiga tells [TechCrunch](techcrunch-osaid-official-definition) that by neglecting the licensing of training data the OSI leaves "a gaping hole." Debian developer [Mo Zhou](debian-ai-models-dfsg) took the fight into distribution policy, and fellow Debian developer Sam Johnston predicted that a Debian statement of disapproval could rally wider opposition.
- **Form and naming critics** — [Yaniv Benhamou and Michel Reymond](osaid-take-it-or-leave-it) of the University of Geneva, and Radboud's [Andreas Liesenfeld and Mark Dingemanse](rethinking-open-source-generative-ai), prefer graded openness. The investor [Joseph Jacks](what-does-open-source-ai-mean) and RedMonk's [Stephen O'Grady](osi-readies-controversial-osaid) doubt the term transfers to AI at all.
- **The labeled** — [Meta](Meta) took part in drafting yet [disagrees with the result](techcrunch-osaid-official-definition). [Moonshot AI](MoonshotAI) makes Kimi K3. Google and Microsoft, by Maffulli's account to [Euronews](euronews-meta-open-source-ai-not-all-it-seems), dropped the label for models that are not fully open.
- **Anchor concepts** — [OpenSourceAI](OpenSourceAI) is the definition itself, and the [OSD](OpenSourceDefinition) is its inherited yardstick. [TrainingData](TrainingData) is the contested component, and the [Model Openness Framework](ModelOpennessFramework) is the tiered rival. [OpenWashing](OpenWashing) names the practice all camps say they oppose.

## Subtopics

The **data-information compromise** is the cluster's core dispute, followed in depth at [the open training-data theme](open-training-data-requirement). The [OSI](OpenSourceInitiative)'s 0.0.9 draft called [training data](TrainingData) "a benefit, not a requirement," because its insights "have already been learned." Its FAQ, as [The New Stack](case-against-osaid) quotes it, wants open-source AI to exist "in fields where data cannot be legally shared, for example medical AI." [Maffulli](StefanoMaffulli) told [TechCrunch](what-does-open-source-ai-mean) that knowing how data was sourced and filtered matters more than holding the plain dataset.

The split was visible early. In [MIT Technology Review's 2024 report](tech-industry-open-source-ai-definition-problem), Open Future's Zuzanna Warso argues openness should extend to data, while Roman Shaposhnik proposes sharing the open corpora a model was trained on. The [FSF](FreeSoftwareFoundation)'s [draft criteria](fsf-free-ml-application-criteria) answer that an application is not free unless its data and processing scripts respect the four freedoms. Yet the FSF allows that using such a system could be "ethically excusable" when data such as medical records cannot be released. [Info-Tech's Brian Jackson](infoworld-osi-unveils-osaid-1-0) accepts the medical case but says it leaves copyrighted training data unaddressed.

The compromise has defenders who name its cost. [Open Future](open-future-osaid-step-forward) frames the choice as "a stronger but narrower standard" against "a weaker but broader" one, and says the OSI took the second. [Mozilla](Mozilla)'s [endorsement](mozilla-celebrates-osaid) grants that the definition "will need refinement over time" and states an aim to make open datasets more commonplace. Maffulli agreed, per [TechCrunch](techcrunch-osaid-official-definition), that the text will need updates, and the OSI set up a committee to monitor how it is applied and to propose amendments.

**Debian's attempt** to write a data rule into its own guidelines stalled before a vote. Mo Zhou's [2025-04 proposal](debian-ai-models-dfsg), which LWN's Joe Brockmeier first judged likely to pass, would have put models without their original data outside the DFSG (Debian Free Software Guidelines). Objectors then noted it could also make spam filters, OCR (optical character recognition) tools, and speech synthesizers non-free, and Zhou [withdrew it](debian-ai-gr-withdrawn) on 2025-05-08. A rival text from Aigars Mahinovs would have adopted the OSAID's data-information standard instead, and none of the counter-proposals reached the ballot.

The **binary form and its standing** make a second dispute, set out at [the binary-definition theme](osaid-form-and-legitimacy). Mozilla calls the binary precise enough for regulators, while Benhamou and Reymond call it [a "take it or leave it" approach](osaid-take-it-or-leave-it) and prefer tiers like the [Model Openness Framework](ModelOpennessFramework). Less than three months before its endorsement, Mozilla had co-signed [a letter](mozilla-eleutherai-hf-sb-1047-letter) asking California for a legal definition covering "the spectrum of openly available AI." Jacks says there is "no such thing as open-source AI," and Maffulli called that point "correct" before keeping the term.

The legitimacy charge centers on who approved it. The New Stack reports Johnston's point that the OSI's 10-person board, not its membership, approved the text, and [Kühn](sfc-osaid-erodes-open-source) notes that the by-laws let the board reject election results. Kühn also argues the process amplified stakeholders who would profit from a retroactive "open source" label.

[TechCrunch](techcrunch-osaid-official-definition) reports that Meta, Google, and Microsoft are among the OSI's funders. After a Sloan Foundation grant of about $250,000 meant to lessen its reliance on industry backers, Maffulli told [TechCrunch in June](what-does-open-source-ai-mean) that the OSI "could say goodbye to Meta's money anytime." In 2026 [The Register](open-weights-not-open-source-label-dispute) reports that Kühn and Fontana still seek repeal, and that Perens accuses the OSI itself of open-washing.

**Open-washing and the vendor's label** show where the definition meets vendor practice; the label dispute is followed at [the Llama label theme](llama-open-source-label). The OSI's [2023 ruling](osi-meta-llama-2-license-not-open-source) found the Llama 2 license fails [OSD](OpenSourceDefinition) points 5 and 6 on user and field-of-use limits. Its [2025 follow-up](osi-meta-llama-license-still-not-open-source) says Llama 3.x still fails, and that there is "no need to bring up" the OSAID to judge it. [Meta](Meta)'s spokesperson told TechCrunch that "there is no single open source AI definition," pointing to the Linux Foundation's suggested definitions and the FSF's criteria as other efforts, and defended the license's acceptable-use policy as a guardrail.

Maffulli told [Euronews](euronews-meta-open-source-ai-not-all-it-seems) that Meta's terms of use and distribution are incompatible with open source, and that talks with Meta produced no result; Meta did not reply to Euronews. Steven J. Vaughan-Nichols [argues](open-secret-of-open-washing) that the AI Act's exemptions give firms a strong incentive to open-wash.

In a 2026-07-25 essay written before the release, Jasser [applies the charge](open-washing-four-criteria) to Kimi K3, whose weights he then expected under a "Modified MIT" license with added conditions; Moonshot is not quoted. The weights shipped on 2026-07-27 with a clause requiring large hosts to sign a separate agreement, as Chinmayi Sharma [reports in Lawfare](open-weight-diplomacy-digital-silk-road); the release itself is covered at [Open Weights](open-weights). Critics also turn the charge back: Open Future reports that open-data advocates see the missing data requirement as [open-washing](OpenWashing) too.

- **Validation, not certification** — the OSI's volunteers ran models through a "Validation phase" to test the text itself. Five passed, and Llama 2, Grok, Phi-2, and Mixtral did not. The [reference page](osi-open-source-ai-definition) calls the results "not certifications of any kind" and says the OSI "will not validate or review individual AI systems." The OSI judges licenses, not systems, and verdicts on individual releases come from outsiders.
- **The definition in rulebooks** — the [OSI reports](osi-eu-code-of-practice-open-source) that the 2025-03-11 third draft of the EU's Code of Practice made acceptable-use policies optional after its objections. Benhamou and Reymond find the OSAID tracks the [AI Act](EUAIAct)'s Article 53(2) and is stricter on data disclosure than the training-content summary template the EU AI Office presented on 2025-01-17. Under the [Commission's guidelines](eu-gpai-provider-guidelines), general-purpose AI duties applied from 2025-08-02, with enforcement powers from 2026-08-02; the sources here record no enforcement action since.
- **Open-data proof points** — [Ai2's 2024-02-01 OLMo 7B release](hello-olmo-truly-open-llm) shipped its three-trillion-token Dolma corpus with the code that builds it. [Apertus](apertus-fully-open-multilingual-llm), released by Swiss public institutions on 2025-09-02, publishes its training data and methods with 8B and 70B models. The OSI's validation list names OLMo without a version, so the sources here do not tie the passing release to the open-data one. The New Stack adds Pleias's open dataset and a fully open model series from AMD, and Jasser counts OLMo among the handful of models that meet his four criteria. Open Future answers that open data lacks the volume and diversity to train large foundation models; [a cross-camp synthesis](open-source-ai-every-camp-standard) tests which releases clear every bar.
- **The steward as license judge** — the Linux Foundation submitted its [OpenMDW](OpenMDW) license to the OSI, and [reviewers](lwn-openmdw-license-review) objected to its rights-clearing disclaimer and its termination clause. Richard Fontana suggests the clause could violate section 9 of the OSD, and the Linux Foundation's Mike Dolan defends it as symmetry. Maffulli says the review appears "tainted by an ideological bias."

## Key Trends & Figures

**The definition took 16 months from kickoff to release**
- 2023-06-21: kickoff meeting at [Mozilla](Mozilla)'s San Francisco office, per [LWN's pre-vote survey](osi-readies-controversial-osaid).
- 2023-07-20: the [OSI](OpenSourceInitiative) [rules the Llama 2 license](osi-meta-llama-2-license-not-open-source) not open source under the [OSD](OpenSourceDefinition).
- 2024-03: [MIT Technology Review](tech-industry-open-source-ai-definition-problem), drawing on Maffulli, names [training data](TrainingData) the biggest sticking point for the OSI's 70-strong working group.
- 2024-06-22: [draft 0.0.8](what-does-open-source-ai-mean) makes the full training dataset an "optional" component.
- 2024-08-22: draft 0.0.9 calls training data "one of the most hotly debated parts of the definition."
- 2024-10-27 / 2024-10-28: scheduled board vote, then [release at All Things Open 2024](infoworld-osi-unveils-osaid-1-0) in Raleigh, North Carolina.

**The requirements set a disclosure floor, not a data release**
- Code used to train and run the system must be under OSI-approved licenses, per [Open Future's summary](open-future-osaid-step-forward) of the text.
- Parameters and data information must be under "OSI-approved terms," which LWN's Brockmeier notes the OSI had not yet defined.
- Data information must list all public and third-party training data, so that "a skilled person" can build "a substantially equivalent system" ([Kluwer Copyright Blog](osaid-take-it-or-leave-it)).
- Liang welcomes the rule that the complete data-processing code be open, calling it "the primary driver of model quality."

**Tested models split three ways, and stricter tests pass fewer**
- Passed, per the [OSI's reference page](osi-open-source-ai-definition): Pythia (EleutherAI), OLMo (Ai2), Amber and CrystalCoder (LLM360), and T5 (Google).
- Would "probably pass" with changed legal terms: BLOOM (BigScience), Starcoder2 (BigCode), and Falcon (Technology Innovation Institute).
- Failed for missing components or incompatible terms: Llama 2 ([Meta](Meta)), Grok (X/Twitter), Phi-2 (Microsoft), and Mixtral (Mistral).
- The [Radboud openness survey](rethinking-open-source-generative-ai), presented at the 2024 Conference on Fairness, Accountability, and Transparency, finds most models billed as open are not, and ranks OLMo near the top.

**Dissent moved from the OSI's forum into other institutions**
- 2024-10-22: the [FSF](FreeSoftwareFoundation) [announces its free machine-learning criteria](fsf-free-ml-application-criteria), after work that began in 2024-05.
- 2024-10-31: Kühn [announces a single-issue run](sfc-osaid-erodes-open-source) for the OSI board.
- 2025-04-19 to 2025-05-08: Zhou's Debian proposal gathers sponsors, then is [withdrawn before a vote](debian-ai-gr-withdrawn).
- 2026-08-21: the [OpenMDW review](lwn-openmdw-license-review) winds down without a clear outcome.
- 2026-09-15: [The Register](open-weights-not-open-source-label-dispute) reports the repeal call still standing; the sources here record no OSAID revision and no output from its amendment committee.

## Adjacent Domains & Scope

- [Open Weights](open-weights) — covers the weights-only releases, their safety debate, [model licensing](ModelLicensing), and the Llama and Kimi license texts. This cluster covers the definition that places those releases below the open-source line, and keeps the OSI's rulings on their terms and the open-washing charge built on them.
- [Open-Model Governance](open-model-governance) — covers the rules and institutions around open models: the EU AI Act, the Linux Foundation's OpenMDW license, and open-data builders such as Ai2 and EleutherAI. This cluster keeps the OSI's own tests, including where it applies them to those laws and licenses.

<!-- AUTO:MEMBERS BEGIN -->
## Key Members (auto-extracted, top 15 by intra-cluster connectivity)

**Entities** (3)
- [OpenSourceInitiative](OpenSourceInitiative)
- [FreeSoftwareFoundation](FreeSoftwareFoundation)
- [Mozilla](Mozilla)

**Concepts** (5)
- [OpenSourceAI](OpenSourceAI)
- [TrainingData](TrainingData)
- [OpenWashing](OpenWashing)
- [ModelOpennessFramework](ModelOpennessFramework)
- [OpenSourceDefinition](OpenSourceDefinition)
<!-- AUTO:MEMBERS END -->

<!-- AUTO:SOURCES BEGIN -->
## Sources

39 total — see [Open-Source AI Definition catalog](catalog-open-source-ai-definition).

Top 15 by weight:
- [case-against-osaid](case-against-osaid) _(w=0.83)_
- [mozilla-celebrates-osaid](mozilla-celebrates-osaid) _(w=0.83)_
- [debian-ai-gr-withdrawn](debian-ai-gr-withdrawn) _(w=0.75)_
- [osi-readies-controversial-osaid](osi-readies-controversial-osaid) _(w=0.75)_
- [fsf-free-ml-application-criteria](fsf-free-ml-application-criteria) _(w=0.75)_
- [osi-meta-llama-license-still-not-open-source](osi-meta-llama-license-still-not-open-source) _(w=0.71)_
- [sfc-osaid-erodes-open-source](sfc-osaid-erodes-open-source) _(w=0.71)_
- [infoworld-osi-unveils-osaid-1-0](infoworld-osi-unveils-osaid-1-0) _(w=0.67)_
- [debian-ai-models-dfsg](debian-ai-models-dfsg) _(w=0.67)_
- [osi-open-weights-good-open-source-better](osi-open-weights-good-open-source-better) _(w=0.60)_
- [what-does-open-source-ai-mean](what-does-open-source-ai-mean) _(w=0.60)_
- [open-future-osaid-step-forward](open-future-osaid-step-forward) _(w=0.58)_
- [lwn-openmdw-license-review](lwn-openmdw-license-review) _(w=0.57)_
- [osi-eu-code-of-practice-open-source](osi-eu-code-of-practice-open-source) _(w=0.57)_
- [osi-open-source-ai-definition](osi-open-source-ai-definition) _(w=0.57)_
<!-- AUTO:SOURCES END -->

