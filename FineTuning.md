# Fine-Tuning

> ⚠️ **Sample.** A small knowledge base mapping the debate over what "open source" should mean for AI (the example corpus shipped in this repo — kept deliberately small so the whole thing is readable end-to-end).

## Overview

Fine-tuning adapts a pre-trained model to a specific domain or task by continuing training on additional data, modifying or adding to the model's internal weights and parameters. It is the primary capability an [OpenWeights](OpenWeights) release enables: because the weights are published, a user can tailor the model with its own data and deploy a customized system rapidly, avoiding the significant cost of training from scratch. This makes open-weights models attractive to organizations that need a customized model but lack the resources or expertise to build one. Fine-tuning does not require access to the original [TrainingData](TrainingData), which is why it remains possible even when a provider withholds its training corpus.

## Connections
- [OpenWeights](OpenWeights) — the release model that makes fine-tuning practical
- [ModelLicensing](ModelLicensing) — license terms govern whether fine-tuned derivatives may be shared
- [TrainingData](TrainingData) — fine-tuning adds data without access to the original corpus
- [OpenSourceAI](OpenSourceAI) — fine-tuning is one of the four freedoms (modify)

