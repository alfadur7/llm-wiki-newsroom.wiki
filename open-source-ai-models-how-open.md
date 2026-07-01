# Open Source AI Models: How Open Are They Really? (Part 1)

> ⚠️ **Sample.** An AI-generated demo of [LLM Wiki Newsroom](https://github.com/alfadur7/llm-wiki-newsroom) — the "open source AI" topic is just the example corpus. [What is this?](https://github.com/alfadur7/llm-wiki-newsroom)

## Summary

This Hunton legal primer explains why open-source AI diverges from open-source software: a model needs training data, code, weights, and parameters, not just software. It contrasts the OSI's strict OSAID with the emerging "open weights" middle ground, where providers release weights for fine-tuning but withhold training data — using DeepSeek R1 as a leading example and noting the trade-offs in transparency and reproducibility.

## Key Claims

- [fact] [OpenSourceInitiative](OpenSourceInitiative) — released the OSAID in October 2024, requiring data information, code, and parameters as the preferred form for modification
- [analysis] [OpenWeights](OpenWeights) — releases weights and parameters for [FineTuning](FineTuning) but typically withholds training data and training algorithms
- [analysis] [DeepSeek](DeepSeek) — R1 (January 2025, MIT-licensed weights) is an open-weights release because the weights are public but the [TrainingData](TrainingData) is not
- [forecast] [OpenWeights](OpenWeights) — open-weights releases appear to strike a balance that works for some providers and users at this early stage of LLM development

## Key Quotes

> "An open weights AI release does not enable the user to fully understand, reproduce or adapt the underlying AI model, including any inherent biases, because the user does not have access to the training data or training algorithms." — [OpenWeights](OpenWeights)

## Connections

- defines: [OpenWeights](OpenWeights) — the primer's central concept
- references: [OpenSourceAI](OpenSourceAI) — the stricter standard contrasted with open weights
- references: [DeepSeek](DeepSeek) — the leading open-weights example
- references: [FineTuning](FineTuning) — the capability open weights enables
- references: [TrainingData](TrainingData) — the component open weights withholds
- references: [ModelLicensing](ModelLicensing) — permissive vs copyleft licensing context

