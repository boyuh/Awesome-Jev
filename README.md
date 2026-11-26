# Awesome Jev

![Awesome Jev](assets/awesome-jev/banner.svg)

<p align="center">
  <a href="https://awesome.re/"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="README.md"><img src="https://img.shields.io/badge/English-Click-yellow" alt="English" /></a>
  <a href="README.zh-CN.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E7%82%B9%E5%87%BB%E6%9F%A5%E7%9C%8B-orange" alt="简体中文" /></a>
  <a href="https://github.com/boyuh/Awesome-Jev/blob/main/jev-survey.pdf"><img src="https://img.shields.io/badge/Survey-Paper-2E7D32" alt="Survey" /></a>
  <a href="https://github.com/boyuh/Awesome-Jev"><img src="https://visitor-badge.laobi.icu/badge?page_id=boyuh.Awesome-Jev" alt="Visitors" /></a>
</p>

> [!NOTE]
> 🔥**We've released our survey on Jev-style decision models.**

------

### ✨Overview

[Jev](https://docs.typesafe.ai/introduction) is a decision model introduced by TypeSafe AI. Given evidence, questions, and answer criteria, Jev returns probabilities for tasks such as candidate selection, ordinal scoring, and Boolean judgment.

Awesome Jev brings together papers, models, and APIs for Jev and other models with comparable decision interfaces. Research entries are organized around four topics.

- **[Models & Architectures](#models--architectures)** groups models by how they compute decision scores, covering language probability readout, candidate-based scoring, and decision-native modeling.
- **[Training & Inference](#️training--inference)** covers model training and adaptation, adaptive inference, and reuse of computation, including distillation, recurrent refinement, and model cascades.
- **[Evaluation & Reliability](#evaluation--reliability)** collects general benchmarks and studies of decision consistency, probability calibration, and uncertainty.
- **[Applications](#applications)** covers general decision models and 11 specialized domains, including retrieval, tool use by agents, multimodal perception, and clinical decisions.

[Other Surveys and Awesome Lists](#other-surveys-and-awesome-lists) provides supplementary reading and further resource collections.

> [!IMPORTANT]
> **Authors: share your official description**
>
> - **What to submit**: Summarize the main contribution of your paper or project in **1–2 sentences**.
> - **Contact**: Email `hanboyu23z@ict.ac.cn`, **Issues**, or **Pull requests**.
> - **Entry updates**: We will update the description and add the ![Author Verified](assets/awesome-jev/author-verified.svg) badge.
>
> Help readers understand your work accurately and discover research and projects worth following.

------

### ✒️ Citation

If you draw on this survey's taxonomy or literature review in your research, please cite it using the BibTeX entry below.

```bibtex
@misc{han2026jev,
  title={A Survey of Jev-Style Decision Models: Foundations, Architectures, and Applications},
  author={Boyu Han and Qianqian Xu and Shilong Bao and Zhiyong Yang and Qingming Huang},
  year={2026},
  howpublished={GitHub},
  url={https://github.com/boyuh/Awesome-Jev/blob/main/jev-survey.pdf}
}
```

------

### 📚Contents

- [✨Overview](#overview)
- [✒️ Citation](#️-citation)
- [🔧Closed-Source APIs](#closed-source-apis)
- [⭐Models & Architectures](#models--architectures)
  - [Language Probability Readout](#language-probability-readout-13)
  - [Candidate-Based Scoring](#candidate-based-scoring-14)
  - [Decision-Native Modeling](#decision-native-modeling-7)
- [🖥️Training & Inference](#️training--inference)
  - [Training](#training-15)
  - [Inference](#inference-7)
- [📏Evaluation & Reliability](#evaluation--reliability)
  - [Benchmarks and General Capabilities](#benchmarks-and-general-capabilities-7)
  - [Decision Consistency](#decision-consistency-2)
  - [Calibration and Probability Reliability](#calibration-and-probability-reliability-3)
- [🌐Applications](#applications)
  - [General Decision Models](#general-decision-models-13)
  - [Retrieval and Data Services](#retrieval-and-data-services-26)
  - [Recommendation and Personalization](#recommendation-and-personalization-5)
  - [Agents and Tool Decisions](#agents-and-tool-decisions-25)
  - [Multimodal Perception and Embodied Decisions](#multimodal-perception-and-embodied-decisions-17)
  - [Medical and Clinical Decisions](#medical-and-clinical-decisions-16)
  - [Legal and Compliance Decisions](#legal-and-compliance-decisions-5)
  - [Financial and Economic Decisions](#financial-and-economic-decisions-2)
  - [Security Screening and Authorization](#security-screening-and-authorization-24)
  - [Communication Control and Edge Services](#communication-control-and-edge-services-5)
  - [Industrial Monitoring and Evidence Acquisition](#industrial-monitoring-and-evidence-acquisition-6)
  - [Social Simulation and Behavioral Measurement](#social-simulation-and-behavioral-measurement-9)
- [📖Other Surveys and Awesome Lists](#other-surveys-and-awesome-lists)
  - [Other Surveys](#other-surveys-6)
  - [Other Awesome Lists](#other-awesome-lists-20)

------

### 🔧Closed-Source APIs

| Company | API | Capabilities |
|:---|:---|:---|
| TypeSafe AI | **[Jev](https://docs.typesafe.ai/introduction)** | Selects an answer from given options (Choice), rates content on a specified scale (Score), or assesses whether a statement is true (Noul), with corresponding probabilities. |
| OpenAI | **[Responses API](https://developers.openai.com/api/docs/guides/structured-outputs)** | Structured Outputs constrain generated decision fields using JSON Schema, including enums, numbers, and Boolean values. |
| Anthropic | **[Claude API](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)** | JSON Schema-constrained responses support structured classification; strict tool use constrains tool arguments. |
| Google | **[Gemini API](https://ai.google.dev/gemini-api/docs/structured-output)** | Schema-constrained outputs support classification with enumerated categories and structured inputs for agent workflows. |

------

### ⭐Models & Architectures

#### Language Probability Readout (13)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](https://arxiv.org/abs/2610.22131)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22131v1) | Reads legal option-token logits in parallel and deterministically serializes multimodal decision fields. | [GitHub](https://github.com/InternLM/Intern-Decision) ![Star](https://img.shields.io/github/stars/InternLM/Intern-Decision.svg?style=social&label=Star) |
| **[Prism-1: Position- and Rival-Independent Scoring for System One Models](https://arxiv.org/abs/2610.22066)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22066v1) | Reads Yes/No probabilities from a language-model output head to score isolated candidate blocks. | — |
| **[StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](https://arxiv.org/abs/2610.17309)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17309v1) | Combines immediate probability readout with selectively invoked deliberation. | [GitHub](https://github.com/StartLuxLabs/StartLux-Decision) ![Star](https://img.shields.io/github/stars/StartLuxLabs/StartLux-Decision.svg?style=social&label=Star) |
| **[LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02076v1) | Computes typed decision probabilities from the likelihoods of prefix-free numeric candidate identifiers. | [GitHub](https://github.com/Athe-kunal/llm-as-jev) ![Star](https://img.shields.io/github/stars/Athe-kunal/llm-as-jev.svg?style=social&label=Star) |
| **[Mammoth-1 and Elephant-1: frontier decision models](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models)** | Technical Report | [2026-10](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models) | Adapts Qwen3.5 with modified attention masks for single-pass decisions from language-head scores. | [Huggingface](https://huggingface.co/baselabs) |
| **[AnyJev Technical Report](https://arxiv.org/abs/2610.00831)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00831v1) | Combines restricted label readout, prior correction, and cyclic option-layout aggregation. | [GitHub](https://github.com/nokia-applied-research/AnyJev) ![Star](https://img.shields.io/github/stars/nokia-applied-research/AnyJev.svg?style=social&label=Star) |
| **[From Text Decisions to Pixels: An Study of Jev-Style Visual Choice Model](https://arxiv.org/abs/2609.29283)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29283v1) | An investigation of JEV-style visual candidate selection. | — |
| **[OmniJev Technical Report](https://github.com/shapsider/OmniJev/blob/main/docs/TECHNICAL_REPORT.md)** | Technical Report | [2026-09-24](https://github.com/shapsider/OmniJev/commit/6cf572a2f440fe14bd43a29a7046eabfff36820e) | Option-letter readout with a corrective residual head, LoRA adaptation, and Brier training. | [GitHub](https://github.com/shapsider/OmniJev) ![Star](https://img.shields.io/github/stars/shapsider/OmniJev.svg?style=social&label=Star) |
| **[Visual Jev: Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.25845v1) | Visual decision making with shared visual context and language-probability readout. | [GitHub](https://github.com/guanxuyu-sv/Visual-Jev) ![Star](https://img.shields.io/github/stars/guanxuyu-sv/Visual-Jev.svg?style=social&label=Star) |
| **[this-that-model-1.0: A typed decision model that decides in 30 ms, for a millionth of a cent](https://arxiv.org/abs/2609.23886)** | arXiv | [2026-09-20](https://arxiv.org/abs/2609.23886v1) | Uses shared state and trained answer slots to read option probabilities from single tokens. | [GitHub](https://github.com/FLock-io/this-that-model) ![Star](https://img.shields.io/github/stars/FLock-io/this-that-model.svg?style=social&label=Star) |
| **[Bespoke Nimble](https://github.com/bespokelabsai/nimble/blob/main/README.md)** | — | [2026-09-18](https://github.com/bespokelabsai/nimble/commit/95aa24c35865dfd91e9dbd31a3595afe6fa4fe19) | Adapts language models to answer-token decisions through LoRA and decision-task supervision. | [GitHub](https://github.com/bespokelabsai/nimble) ![Star](https://img.shields.io/github/stars/bespokelabsai/nimble.svg?style=social&label=Star) |
| **[decider: one-pass typed decisions with calibrated probabilities](https://github.com/Mapika/decider/blob/main/README.md)** | — | [2026-09-16](https://github.com/Mapika/decider/commit/325155771c77562ed362a2ca6bcae1f0499dd9c5) | Unifies typed decision readout from trained checkpoints and frozen instruction models. | [GitHub](https://github.com/Mapika/decider) ![Star](https://img.shields.io/github/stars/Mapika/decider.svg?style=social&label=Star) |
| **[SemIf (formerly OpenJev)](https://github.com/TheoLeeCJ/SemIf-OpenJev/blob/master/README.md)** | — | [2026-09-16](https://github.com/TheoLeeCJ/SemIf-OpenJev/commit/5508e7b0227bb4505e2a1d6ac88846760199f0e9) | Builds typed decision interfaces from option probabilities of frozen language models. | [GitHub](https://github.com/TheoLeeCJ/SemIf-OpenJev) ![Star](https://img.shields.io/github/stars/TheoLeeCJ/SemIf-OpenJev.svg?style=social&label=Star) |

#### Candidate-Based Scoring (14)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation](https://arxiv.org/abs/2610.35654)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35654v1) | Uses span readouts and selective adaptation for entailment-based reranking. | [GitHub](https://github.com/Mei-TN/Jev-reranking) ![Star](https://img.shields.io/github/stars/Mei-TN/Jev-reranking.svg?style=social&label=Star) |
| **[RubriX: A Fast, Fine-Tunable Non-Autoregressive Rubric Judge](https://arxiv.org/abs/2610.34875)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34875v1) | A nonautoregressive rubric judge with reusable level embeddings. | — |
| **[Decision-Native Recommendation with Large Language Models](https://arxiv.org/abs/2610.34124)** | arXiv | [2026-10-25](https://arxiv.org/abs/2610.34124v1) | Scores recommendation candidates with a shared head over candidate-local representations. | — |
| **[MJev-Spatial: System One Spatial Intelligence via Native Attention Matching](https://arxiv.org/abs/2610.22276)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22276v1) | Reuses pretrained query and key projections to match hierarchical spatial candidates. | [GitHub](https://github.com/Fr0zenCrane/MJev-Spatial) ![Star](https://img.shields.io/github/stars/Fr0zenCrane/MJev-Spatial.svg?style=social&label=Star) |
| **[Jeva: System One Models from First Principles](https://arxiv.org/abs/2610.18773)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18773v1) | Separates semantic encoding, decision computation, and candidate-coverage checks in a typed decision architecture. | [GitHub](https://github.com/LiQiiiii/Jeva) ![Star](https://img.shields.io/github/stars/LiQiiiii/Jeva.svg?style=social&label=Star) |
| **[FunDM: Cheap & Label-Free Decision Models from Frozen Language Models](https://arxiv.org/abs/2610.17175)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17175v1) | Distills candidate-scoring projections from frozen intermediate language-model representations. | [GitHub](https://github.com/Ujjawal-K-Panchal/FunDM) ![Star](https://img.shields.io/github/stars/Ujjawal-K-Panchal/FunDM.svg?style=social&label=Star) |
| **[MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface](https://arxiv.org/abs/2610.11316)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11316v1) | Scores multimodal candidates through normalized state-candidate similarities in a bi-encoder. | [GitHub](https://github.com/meta/meta-encoder-eval) ![Star](https://img.shields.io/github/stars/meta/meta-encoder-eval.svg?style=social&label=Star) |
| **[ufakzeka-karar: An Open Turkish Typed-Decision Model with Order-Invariant Option Scoring](https://arxiv.org/abs/2610.06744)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.06744v1) | Scores Turkish decision candidates using isolated candidate blocks and a shared scalar scorer. | [GitHub](https://github.com/ufakai/ufakzeka-karar) ![Star](https://img.shields.io/github/stars/ufakai/ufakzeka-karar.svg?style=social&label=Star) |
| **[Bongard: Training Machine Intuition](https://arxiv.org/abs/2609.39111)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.39111v1) | Uses shared evidence encoding and learned candidate interactions for question-conditioned decisions. | [GitHub](https://github.com/AgentBull/bongard) ![Star](https://img.shields.io/github/stars/AgentBull/bongard.svg?style=social&label=Star) |
| **[JevAny: Toward General Decision Intelligence](https://raw.githubusercontent.com/SimpleJev/JevAny/7832fd7ba3b0ba4205bf9f6d3457a7256e11e24e/reports/JevAny_Tech_Report.pdf)** | Technical Report | [2026-09-30](https://github.com/SimpleJev/JevAny/commit/b6a3780b6513e58bced10e95aae80272d77c5ba0) | A shared interface supporting residual pointer heads and direct token-readout configurations. | [GitHub](https://github.com/SimpleJev/JevAny) ![Star](https://img.shields.io/github/stars/SimpleJev/JevAny.svg?style=social&label=Star) |
| **[Can a Cacheable Decision Model Follow Rules?](https://arxiv.org/abs/2609.37832)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.37832v1) | Rule sensitivity and counterfactual training in a cacheable decision model. | — |
| **[Dyad: Extending Large Language Models with Native Typed Decision-Making](https://arxiv.org/abs/2609.36116)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36116v1) | Adds a candidate-matching action branch to a pretrained language policy for decisions over available actions. | — |
| **[MoJev: Schema-Conditioned Causal Decision Learning with Large Language Models](https://raw.githubusercontent.com/molemo-lab/mojev/a74d58cd19ec573e83e8e27f9fecd837b8d830fb/paper/mojev-preprint.pdf)** | Technical Report | [2026-09-23](https://github.com/MoLeMo-Lab/mojev/commit/a74d58cd19ec573e83e8e27f9fecd837b8d830fb) | Shared typed heads, branching attention, option supervision, and preference training. | [GitHub](https://github.com/MoLeMo-Lab/mojev) ![Star](https://img.shields.io/github/stars/MoLeMo-Lab/mojev.svg?style=social&label=Star) |
| **[Kev](https://github.com/jaredpalmer/kev/blob/main/README.md)** | — | [2026-09-17](https://github.com/jaredpalmer/kev/commit/a0cc50e8526e72fce6333f8b99182192403791f0) | Uses a trainable pointer readout to select among dynamically specified candidates. | [GitHub](https://github.com/jaredpalmer/kev) ![Star](https://img.shields.io/github/stars/jaredpalmer/kev.svg?style=social&label=Star) |

#### Decision-Native Modeling (7)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[From Laya to Vega: Open Non-Autoregressive Decision Models with Calibrated Probabilities](https://www.preprints.org/manuscript/202611.0781)** | Preprints.org | [2026-11-09](https://www.preprints.org/manuscript/202611.0781) | Describes Laya's encoder with dedicated decision heads and Vega's scoring module over a frozen language model. | [GitHub](https://github.com/NandhaKishorM/laya) ![Star](https://img.shields.io/github/stars/NandhaKishorM/laya.svg?style=social&label=Star) |
| **[Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions](https://arxiv.org/abs/2610.25553)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.25553v1) | Combines set-conditioned candidate scoring with an absolute-adequacy decision pathway. | — |
| **[Verdict: Encode Once, Decide Many](https://arxiv.org/abs/2610.20778)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20778v1) | Combines shared state encoding with learned decision heads and optional candidate-set interactions. | — |
| **[Chinese-Jev: Bringing System One Model to Chinese-Language Tasks](https://arxiv.org/abs/2609.36965)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.36965v1) | Uses candidate-marker heads on encoders for Chinese-language typed decisions. | [GitHub](https://github.com/gulucaptain/Chinese-Jev) ![Star](https://img.shields.io/github/stars/gulucaptain/Chinese-Jev.svg?style=social&label=Star) |
| **[Decima: A Small, Calibrated, Permutation-Invariant Decision Model via Late-Interaction Distillation](https://github.com/amyrmahdy/decima/blob/main/docs/TECHNICAL-REPORT.md)** | Technical Report | [2026-09-27](https://github.com/amyrmahdy/decima/commit/4b0bea4ff327c0c81453102e50baf2ad343c9b75) | Trains an encoder-only decision model with late interaction and distillation while preserving candidate permutation equivariance. | [GitHub](https://github.com/amyrmahdy/decima) ![Star](https://img.shields.io/github/stars/amyrmahdy/decima.svg?style=social&label=Star) |
| **[LAVOIR: Teaching a Single-Pass Decision Encoder When and What to Ask with Amortized Value of Information](https://arxiv.org/abs/2609.30706)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.30706v1) | Learning when and what missing information a decision encoder should request. | — |
| **[WaterSheep 0.1.0: Typed Decisions with Calibrated Probabilities from a Single Encoder Pass](https://doi.org/10.13140/rg.2.2.28606.45122)** | ResearchGate | — | Adapts ModernBERT with a dedicated decision head for typed probabilistic prediction. | [GitHub](https://github.com/SamratDuttaOfficial/WaterSheep) ![Star](https://img.shields.io/github/stars/SamratDuttaOfficial/WaterSheep.svg?style=social&label=Star) |

------

### 🖥️Training & Inference

#### Training (15)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](https://arxiv.org/abs/2611.15592)** | arXiv | [2026-11-11](https://arxiv.org/abs/2611.15592v1) | Compares scoring heads for typed decisions under a shared backbone and training protocol. | — |
| **[Predict the Reward, Not the World: World Reward Models for ML Agents](https://arxiv.org/abs/2610.38439)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38439v1) | A typed reward selector trained on executed program pairs. | — |
| **[Decision Model Factory: Building Specialized Sovereign Decision Models](https://arxiv.org/abs/2610.34956)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34956v1) | Building specialized sovereign decision models from explicit requirements. | — |
| **[Jev-DLC: Decision-Level Continual Learning from Typed Feedback](https://arxiv.org/abs/2610.31521)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31521v1) | Continual personalization from typed corrections using bounded preference state above a frozen scorer. | — |
| **[Our Own Jev: Typed Decisions in One Forward Pass, from an In-House Judge to Open LoRA Models](https://arxiv.org/abs/2610.29052)** | arXiv | [2026-10-21](https://arxiv.org/abs/2610.29052v1) | Adapts a judging model through LoRA for single-pass typed predictions. | — |
| **[Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17205v1) | Compares decision-readout adaptation with backbone adaptation for typed decision modeling. | [GitHub](https://github.com/j-geuter/Jeff) ![Star](https://img.shields.io/github/stars/j-geuter/Jeff.svg?style=social&label=Star) |
| **[Large Decision Models: Repurposing Large Language Models as Single-Pass Decision Makers](https://arxiv.org/abs/2610.15501)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15501v1) | Trains single-pass option-token decisions from reasoning-model answer distributions. | [GitHub](https://github.com/JianhuiWei7/LDM) ![Star](https://img.shields.io/github/stars/JianhuiWei7/LDM.svg?style=social&label=Star) |
| **[SanSi: A Looped Typed Decision Model for System 1.5 Thinking](https://arxiv.org/abs/2610.07730)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07730v1) | Uses recurrent decision computation with option-token readout and loop-specific probability corrections. | — |
| **[From Probabilities to Decisions: Search and Multi-Teacher Distillation with Jev](https://arxiv.org/abs/2610.09188)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.09188v1) | Search and multi-teacher distillation transfer Jev judgments offline. | — |
| **[From Retrieval to Typed Decisions: Calibrated System One Models from Biomedical Sentence Encoders](https://arxiv.org/abs/2610.02486)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02486v1) | Adapts biomedical sentence encoders to typed decisions through probability-oriented training. | [GitHub](https://github.com/pritamdeka/sbert2s1) ![Star](https://img.shields.io/github/stars/pritamdeka/sbert2s1.svg?style=social&label=Star) |
| **[Beyond Outcome Rewards: Post-Rationale Distribution Optimization for Selective Prediction in Reasoning Models](https://arxiv.org/abs/2609.38850)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.38850v1) | Optimizes the answer distribution after a sampled rationale using a proper scoring rule. | [GitHub](https://github.com/ZimmyGao/openjev-rlcd) ![Star](https://img.shields.io/github/stars/ZimmyGao/openjev-rlcd.svg?style=social&label=Star) |
| **[Koa-decision: Fast and Consistent Structured Decision Making with Generative LLMs](https://arxiv.org/abs/2609.36115)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36115v1) | Compares structured decisions from generative backbones with Jev on matched tasks. | — |
| **[PACT: Pairwise-Anchored Calibrated Tuning for Single-Token Typed Decisions](https://arxiv.org/abs/2609.35865)** | arXiv | [2026-09-26](https://arxiv.org/abs/2609.35865v1) | Uses pairwise relations, ordinal constraints, and perturbation supervision to calibrate single-token decisions. | [GitHub](https://github.com/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions) ![Star](https://img.shields.io/github/stars/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions.svg?style=social&label=Star) |
| **[JevSoup: System-One Routing for Training-Free LoRA Composition](https://arxiv.org/abs/2609.30922)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.30922v1) | Jev selects described LoRA experts before training-free composition. | [GitHub](https://github.com/Leowang980/JevSoup) ![Star](https://img.shields.io/github/stars/Leowang980/JevSoup.svg?style=social&label=Star) |
| **[NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness](https://arxiv.org/abs/2609.08183)** | arXiv | [2026-09-08](https://arxiv.org/abs/2609.08183v1) | Staged supervision and on-policy distillation for routing, including a prefill-only decision branch. | [GitHub](https://github.com/TokenRhythm/NeoHorse) ![Star](https://img.shields.io/github/stars/TokenRhythm/NeoHorse.svg?style=social&label=Star) |

#### Inference (7)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[ThinkJev: One Thought, Every Budget for Calibrated Typed Decisions](https://arxiv.org/abs/2610.37732)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.37732v1) | One cached reasoning trace supports multiple typed-decision budgets. | — |
| **[Truncated Reasoning Under a Budget: Evaluating System-1 Models as Decision-Makers](https://arxiv.org/abs/2610.25768)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25768v1) | Offline evaluation of decision models reading truncated reasoning traces. | — |
| **[LEV: Thinking Fast and Deep with Looped Decision Models](https://arxiv.org/abs/2610.20951)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20951v1) | Combines looped computation, pointer readouts, and adaptive stopping in a decision model. | [GitHub](https://github.com/OpenLAIR/lev) ![Star](https://img.shields.io/github/stars/OpenLAIR/lev.svg?style=social&label=Star) |
| **[Selective Reasoning for Typed Decision Models: When to Start, Read, and Stop](https://arxiv.org/abs/2610.19644)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19644v1) | Separates policies for starting reasoning, requesting probability readouts, and accepting decisions. | — |
| **[JevCascade: Readout Stability and Inference-Time Compute Allocation for Prefill-Only Decision Models](https://arxiv.org/abs/2610.07716)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07716v1) | Candidate-menu readout stability and inference-budget allocation. | [GitHub](https://github.com/rlisml/jev-cascade) ![Star](https://img.shields.io/github/stars/rlisml/jev-cascade.svg?style=social&label=Star) |
| **[JET: Justification Evaluation in Transformer](https://arxiv.org/abs/2609.33874)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33874v1) | Shared-prefix likelihood scoring for local candidate decisions. | — |
| **[REFLEX with Jev for Efficient Selective Control in LLM Agents](https://arxiv.org/abs/2609.26532)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.26532v1) | Combines bounded action selection with generative fallback for selective Agent control. | — |

------

### 📏Evaluation & Reliability

#### Benchmarks and General Capabilities (7)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[System1-Arena: Which Decisions Can Be Left to System 1?](https://arxiv.org/abs/2610.21244)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21244v1) | Introduces a benchmark covering static, closed-loop, and real-time decision tasks. | [GitHub](https://github.com/TianyuCodings/S1-Arena) ![Star](https://img.shields.io/github/stars/TianyuCodings/S1-Arena.svg?style=social&label=Star) |
| **[Typed Decision Models on Tabular Data](https://arxiv.org/abs/2610.19536)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19536v1) | Evaluation of typed decision models on tabular inputs. | — |
| **[Jev-ToM: Evaluating Theory of Mind in Typed Decision Models](https://arxiv.org/abs/2610.18610)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18610v1) | Theory-of-mind evaluation through typed semantic decisions. | [GitHub](https://github.com/HKUST-KnowComp/Jev-ToM) ![Star](https://img.shields.io/github/stars/HKUST-KnowComp/Jev-ToM.svg?style=social&label=Star) |
| **[Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks](https://arxiv.org/abs/2610.11978)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11978v1) | Comparing Jev on knowledge, reasoning, and multilingual tasks. | — |
| **[General Decision Models: Benchmarking and Insights Beyond Jev](https://arxiv.org/abs/2610.03935)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03935v1) | JEVal cross-domain benchmarking, system-level evaluations, and reasoning-to-readout self-distillation. | [GitHub](https://github.com/amazingljy1206/SII-Decision) ![Star](https://img.shields.io/github/stars/amazingljy1206/SII-Decision.svg?style=social&label=Star) |
| **[Benchmarking System One decision models against trained classifiers and language models for automated decision gates](https://arxiv.org/abs/2610.00346)** | arXiv | [2026-09-29](https://arxiv.org/abs/2610.00346v1) | Decision-gate comparisons against trained classifiers and language models. | — |
| **[Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.37647v1) | Evaluates Jev task accuracy, probability behavior, and inference efficiency. | [GitHub](https://github.com/AppliedMachineLearning-Lab/jev-benchmarking) ![Star](https://img.shields.io/github/stars/AppliedMachineLearning-Lab/jev-benchmarking.svg?style=social&label=Star) |

#### Decision Consistency (2)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Correct Choices, Failed Sequences: Choice2Seq Benchmarks Correctness Retention Across Output Interfaces](https://arxiv.org/abs/2610.16191)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16191v1) | Correctness retention when candidate choices are composed into output sequences. | — |
| **[The Company a Question Keeps: Auditing Open Jev-Style Models for Retrieval](https://arxiv.org/abs/2610.14631)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14631v1) | Effects of neighboring questions on retrieval-oriented decision requests. | — |

#### Calibration and Probability Reliability (3)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models](https://arxiv.org/abs/2611.12521)** | arXiv | [2026-11-09](https://arxiv.org/abs/2611.12521v1) | Audits calibration under input perturbations, interference between questions, and attribution faithfulness. | [GitHub](https://github.com/j2launay/jev-decision-models-xai) ![Star](https://img.shields.io/github/stars/j2launay/jev-decision-models-xai.svg?style=social&label=Star) |
| **[Typed Decision Models under Prevalence Shift and Label Budgets: Decision Training, Calibration, and Implicit Priors](https://arxiv.org/abs/2610.26325)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26325v1) | Studies calibration, implicit priors, and decision training under changes in class prevalence and label budgets. | [GitHub](https://github.com/AbdulRahmanIqbal/tdm-prevalence-shift) ![Star](https://img.shields.io/github/stars/AbdulRahmanIqbal/tdm-prevalence-shift.svg?style=social&label=Star) |
| **[ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty](https://arxiv.org/abs/2610.17016)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17016v1) | Introduces an exact-probability benchmark for evaluating uncertainty and calibrating decision models. | [GitHub](https://github.com/ishida-lab/ProbabilityBench) ![Star](https://img.shields.io/github/stars/ishida-lab/ProbabilityBench.svg?style=social&label=Star) |

------

### 🌐Applications

#### General Decision Models (13)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32955v1) | Matched multilingual inbox comparisons against classical and generative baselines. | — |
| **[How Well Do Decision Models Transfer to Vietnamese? An Empirical Study of Text Classification](https://arxiv.org/abs/2610.31422)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31422v1) | Empirical transfer of decision models to Vietnamese text classification. | — |
| **[Does System One Transfer? Calibrated Typed-Decision Models, Label Budgets, and Translation for Indonesian Regional Languages](https://arxiv.org/abs/2610.14112)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.14112v1) | Typed-decision transfer, translation, and labeling budgets for Indonesian regional languages. | — |
| **[Can Decision Models Understand Stance? Evaluating Jev Against General-Purpose LLMs](https://arxiv.org/abs/2610.11901)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11901v1) | Tests Jev's dependence on stance and topic cues in classification. | — |
| **[Can a System-One LLM Perform Knowledge Tracing When Few or No Learners Are Logged?](https://arxiv.org/abs/2610.11135)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11135v1) | Decision-model knowledge tracing with scarce learner histories. | — |
| **[JEV versus LLMs: Accuracy, Cost and Calibration on Seven Political Science Replications](https://arxiv.org/abs/2610.06625)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.06625v1) | Accuracy, calibration, and cost across seven political-science replications. | — |
| **[HakemBench: A Turkish Benchmark of Typed Decisions](https://arxiv.org/abs/2610.02293)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02293v1) | Introduces a Turkish benchmark for candidate selection, ordinal scoring, and Boolean judgments. | [GitHub](https://github.com/ufakai/hakembench) ![Star](https://img.shields.io/github/stars/ufakai/hakembench.svg?style=social&label=Star) |
| **[Decide, Don't Generate: Competitive Dimensional ABSA with Jev's Typed Decisions](https://arxiv.org/abs/2609.35293)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.35293v1) | Typed Jev judgments and supervised calibration for dimensional sentiment analysis. | [GitHub](https://github.com/ZhangYiqun018/jev-dimabsa) ![Star](https://img.shields.io/github/stars/ZhangYiqun018/jev-dimabsa.svg?style=social&label=Star) |
| **[Emo-Jev: Probabilistic Reasoning for Emotion Classification with Jev](https://arxiv.org/abs/2610.08829)** | arXiv | [2026-09-27](https://arxiv.org/abs/2610.08829v1) | Atomic and multi-path Jev judgments for emotion classification. | — |
| **[NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees](https://arxiv.org/abs/2609.28587)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.28587v1) | Numerical decoding through repeated multiway decisions. | [GitHub](https://github.com/Bring-AI/JevNext) ![Star](https://img.shields.io/github/stars/Bring-AI/JevNext.svg?style=social&label=Star) |
| **[Universal Fractal Natural Language Decision Map: Real-Time Edge Triage Across Heterogeneous Domains](https://arxiv.org/abs/2609.25498)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.25498v1) | Presents a non-neural semantic decision engine with a typed interface for heterogeneous domains. | [GitHub](https://github.com/pCwOrM/werr) ![Star](https://img.shields.io/github/stars/pCwOrM/werr.svg?style=social&label=Star) |
| **[Evaluating Decision Models for Text Annotation in Computational Social Science](https://arxiv.org/abs/2609.24574)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24574v1) | Evaluates decision models for text annotation in computational social science. | — |
| **[Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences](https://arxiv.org/abs/2609.24965)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24965v1) | Scientific-choice evaluation linking semantic judgments to downstream consequences. | [GitHub](https://github.com/bydeng01/scientific-decision-eval) ![Star](https://img.shields.io/github/stars/bydeng01/scientific-decision-eval.svg?style=social&label=Star) |

#### Retrieval and Data Services (26)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Predicting What Answer Engines Cite: Open Decision Models, Rerankers and a Distilled 4B Student on Ten Engines under Controlled Retrieval](https://arxiv.org/abs/2610.38090)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38090v1) | Decision models and rerankers predict citations under controlled retrieval. | — |
| **[Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG](https://arxiv.org/abs/2610.36915)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36915v1) | Decision models classify why retrieved knowledge sources conflict. | [GitHub](https://github.com/Parv17k/decision-models-conflict-typing) ![Star](https://img.shields.io/github/stars/Parv17k/decision-models-conflict-typing.svg?style=social&label=Star) |
| **[Decision Models as Judges for Hallucination Detection](https://arxiv.org/abs/2610.37229)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.37229v1) | Evaluates decision models for hallucination judgment, confidence estimation, and model cascades. | — |
| **[Retriever-Free Retrieval: Navigating Documents with Decision Models](https://arxiv.org/abs/2610.35868)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35868v1) | Uses decision-model judgments to navigate document branches during retrieval. | — |
| **[Can System-1-Style Decision Models Replace Dedicated Rerankers in RAG? A Systems Evaluation](https://arxiv.org/abs/2610.34816)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34816v1) | Systems comparisons of System One models and dedicated RAG rerankers. | — |
| **[Entity Matching using Decision Models](https://arxiv.org/abs/2610.34626)** | arXiv | [2026-10-25](https://arxiv.org/abs/2610.34626v1) | Direct probabilistic decisions for entity matching. | [GitHub](https://github.com/wbsg-uni-mannheim/decision-models-4-entity-matching) ![Star](https://img.shields.io/github/stars/wbsg-uni-mannheim/decision-models-4-entity-matching.svg?style=social&label=Star) |
| **[System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32318v1) | Task quality and cost comparisons with dedicated rerankers. | [GitHub](https://github.com/KanishkaGD/decision-rerank) ![Star](https://img.shields.io/github/stars/KanishkaGD/decision-rerank.svg?style=social&label=Star) |
| **[Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG](https://arxiv.org/abs/2610.28957)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28957v1) | Evidence retention, answer quality, and reuse cost in long-document retrieval. | — |
| **[Multimodal Reranking Is a System One Decision](https://arxiv.org/abs/2610.28435)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28435v1) | Multimodal reranking through direct System One candidate judgments. | [GitHub](https://github.com/Ryenhails/rerank-as-decision) ![Star](https://img.shields.io/github/stars/Ryenhails/rerank-as-decision.svg?style=social&label=Star) |
| **[Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking](https://arxiv.org/abs/2610.23346)** | arXiv | [2026-10-16](https://arxiv.org/abs/2610.23346v1) | Brazilian Portuguese information-retrieval relevance assessment and reranking. | — |
| **[SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and Decision Models](https://arxiv.org/abs/2610.22588)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22588v1) | BM25 retrieval and Jev evidence decisions for embedding-free multi-hop search. | [GitHub](https://github.com/Zleap-AI/SAG-Benchmark) ![Star](https://img.shields.io/github/stars/Zleap-AI/SAG-Benchmark.svg?style=social&label=Star) |
| **[Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents](https://arxiv.org/abs/2610.20927)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20927v1) | Jev filters unsupported summary entries during agent context compaction. | [GitHub](https://github.com/GuanghuiMin/sjc) ![Star](https://img.shields.io/github/stars/GuanghuiMin/sjc.svg?style=social&label=Star) |
| **[JevGPT: Thinking Fast and Slow in Autonomous Research](https://arxiv.org/abs/2610.18272)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18272v1) | Combines decision-model judgments and deliberative reasoning in autonomous research workflows. | — |
| **[Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments](https://arxiv.org/abs/2610.18497)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18497v1) | Studies how reference information and derivation requirements affect tool-argument verification. | [GitHub](https://github.com/SarielMa/DeRef_release) ![Star](https://img.shields.io/github/stars/SarielMa/DeRef_release.svg?style=social&label=Star) |
| **[Cheap, Consistent, Calibrated, but Biased? Typed Decision Models as Judges](https://arxiv.org/abs/2610.18122)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18122v1) | Bias, consistency, calibration, and cost in typed-model judging. | [GitHub](https://github.com/fabian-lu/TDM_as_a_Judge) ![Star](https://img.shields.io/github/stars/fabian-lu/TDM_as_a_Judge.svg?style=social&label=Star) |
| **[Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate](https://arxiv.org/abs/2610.15710)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15710v1) | Tests Jev judgments about memory supersession under a preregistered protocol. | — |
| **[When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries](https://arxiv.org/abs/2610.08089)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08089v1) | Formal cost-accuracy optimization for queries using decision-model probabilities. | — |
| **[CLM-as-a-Judge: Evaluating an Open Contrastive Decision Model on Public Judge Benchmarks](https://arxiv.org/abs/2610.07177)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.07177v1) | Evaluates a contrastive decision model on reference-labeled judgment tasks. | — |
| **[SearchJev: A Calibrated System-1 Model for Search Agents](https://arxiv.org/abs/2610.05107)** | arXiv | [2026-10-04](https://arxiv.org/abs/2610.05107v1) | Calibrated relevance and search-action decisions for research agents. | [GitHub](https://github.com/EvoScientist/SearchJev) ![Star](https://img.shields.io/github/stars/EvoScientist/SearchJev.svg?style=social&label=Star) |
| **[Prune First, Decide Fast: Scalable Semantic Query Processing with JEVDB](https://arxiv.org/abs/2610.02046)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02046v1) | Prunes database candidates before semantic judgments for SQL query processing. | — |
| **[Jev-as-a-Judge for RAG Claim Verification: Confidence-Gated Cascading Between a Non-Generative Verifier and a Frontier LLM](https://arxiv.org/abs/2610.20634)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.20634v1) | Combines Jev and a language-model verifier through confidence-based escalation. | — |
| **[When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34227v1) | Preregistered comparisons of raw-turn selection and extracted agent memories. | — |
| **[Mnemon: Raw Records, Fast Judgments, Slow Thoughts](https://arxiv.org/abs/2609.36059)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36059v1) | Combines raw-record memory with Jev judgments and language-model search planning. | — |
| **[Decide, Don’t Generate: Grounded Information Extraction with Typed Decisions, and What It Costs in Quality](https://raw.githubusercontent.com/gabazureus/jevextract/b13a30a4741e75b7c24e65bc8f6b81afee2d2314/paper/main.pdf)** | Technical Report | [2026-09-25](https://github.com/gabazureus/jevextract/commit/7d3b4b50014c188c1e8d322302fccbf77aea84ec) | Formulates grounded information extraction as selection among source-linked candidates. | [GitHub](https://github.com/gabazureus/jevextract) ![Star](https://img.shields.io/github/stars/gabazureus/jevextract.svg?style=social&label=Star) |
| **[Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](https://arxiv.org/abs/2609.29769)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29769v1) | Compares decision models and generative language models as ordinal rubric judges. | — |
| **[JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.26550v1) | Uses confidence thresholds to route judgments between Jev and a fallback evaluator. | — |

#### Recommendation and Personalization (5)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[JevRec: Linguistic Encoding with Jev-like Decision Modeling for LLM-based Generative Recommendation](https://arxiv.org/abs/2610.36937)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36937v1) | Adds a Jev-inspired identifier-length decision head to a generative recommender. | — |
| **[Decision4Rec: A Jev-Inspired Framework of Decision Models on Knowledge and Active Graphs for Multi-Agent Recommender Systems](https://arxiv.org/abs/2610.26035)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26035v1) | Combines graph-based recommendation and residual ranking with typed semantic selection. | [GitHub](https://github.com/marcopoli/decision4rec) ![Star](https://img.shields.io/github/stars/marcopoli/decision4rec.svg?style=social&label=Star) |
| **[A Cue's Hidden Price: Auditing Seller Influence on AI Shoppers](https://arxiv.org/abs/2610.25843)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25843v1) | Audits the influence of seller-provided cues on AI shopping decisions. | [GitHub](https://github.com/Flexxbo/price-equivalent-auditing) ![Star](https://img.shields.io/github/stars/Flexxbo/price-equivalent-auditing.svg?style=social&label=Star) |
| **[Decision-Oriented Recommendation Reranking: An Empirical Study of Its Promise and Limitations](https://arxiv.org/abs/2609.40241)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.40241v1) | Studies recommendation reranking under controlled candidate construction and decision readout. | — |
| **[Whom Do AI Agents Serve? Role-Induced Sponsorship Bias in Decision Models and Generative LLMs](https://arxiv.org/abs/2609.17989)** | arXiv | [2026-09-16](https://arxiv.org/abs/2609.17989v1) | Sponsorship and principal-role effects in shopping decisions. | — |

#### Agents and Tool Decisions (25)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[OneCodeReviewBench: Typed Decisions for Code Review and Search](https://arxiv.org/abs/2610.33389)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33389v1) | Synthetic typed-decision benchmarks for multilingual code review and search. | — |
| **[SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models](https://arxiv.org/abs/2610.26793)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26793v1) | System One monitoring and interventions during System Two reasoning. | — |
| **[Claim Laundering: When Agent Decision Models Trust Records Over Reality](https://arxiv.org/abs/2610.25947)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25947v1) | Studies misleading execution records as an attack channel for Agent decisions. | — |
| **[NIOCIS: Typed-Decision Next-Hop Routing with Node-Conditioned Option Spaces for Tool-Use Agents](https://arxiv.org/abs/2610.25985)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25985v1) | Next-hop decisions over node-conditioned action graphs. | [GitHub](https://github.com/geilihan/niocis) ![Star](https://img.shields.io/github/stars/geilihan/niocis.svg?style=social&label=Star) |
| **[What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](https://arxiv.org/abs/2610.24929)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.24929v1) | Probes one-pass decision models through controlled changes to state updates and interfering records. | — |
| **[P(Yes): 15× Improvements via Test-Time Scaling of Decision Models](https://arxiv.org/abs/2610.25474)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.25474v1) | Uses decision probabilities as candidate-scoring energies in test-time search. | [GitHub](https://github.com/tear-labs/pyes-search) ![Star](https://img.shields.io/github/stars/tear-labs/pyes-search.svg?style=social&label=Star) |
| **[Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success](https://arxiv.org/abs/2610.24649)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24649v1) | Studies how decision controllers affect Agent task completion and total workflow cost. | [GitHub](https://github.com/namanvats/decision-model-controllers) ![Star](https://img.shields.io/github/stars/namanvats/decision-model-controllers.svg?style=social&label=Star) |
| **[Jarvis: Coordination Deserves a Brain of Its Own in Agentic Interactive Models](https://arxiv.org/abs/2610.23804)** | arXiv | [2026-10-16](https://arxiv.org/abs/2610.23804v1) | Typed coordination decisions over live tasks in interactive audio and vision systems. | [GitHub](https://github.com/JensenYX/Jarvis) ![Star](https://img.shields.io/github/stars/JensenYX/Jarvis.svg?style=social&label=Star) |
| **[Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21411v1) | Separating bounded coordination from generation in multi-agent workflows. | — |
| **[JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21412v1) | Studies decision-model roles in Agent replacement, assistance, guardrails, and cascades. | [GitHub](https://github.com/JevAgentHarness/JevAgentHarness) ![Star](https://img.shields.io/github/stars/JevAgentHarness/JevAgentHarness.svg?style=social&label=Star) |
| **[The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock](https://arxiv.org/abs/2610.20665)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20665v1) | Evaluates and trains Agents under time constraints in continuously running environments. | — |
| **[JevCoder: When Does Decision Delegation Pay Off in Code Repair?](https://arxiv.org/abs/2610.19596)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19596v1) | Studies decision delegation to Jev within code-repair workflows. | — |
| **[Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops](https://arxiv.org/abs/2610.18579)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18579v1) | Pairs factual and action-selection questions to diagnose decision errors in Agent loops. | — |
| **[BLADE: Auditing Information Use for Failure Attribution in LLM Multi-Agent Systems](https://arxiv.org/abs/2610.18780)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18780v1) | Jev audits source use to locate failures in multi-agent trajectories. | [GitHub](https://github.com/GXG-CS/BLADE) ![Star](https://img.shields.io/github/stars/GXG-CS/BLADE.svg?style=social&label=Star) |
| **[When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows](https://arxiv.org/abs/2610.13092)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.13092v1) | Examines the relationship between decision latency and end-to-end Agent task performance. | — |
| **[Token-Efficient Multi-Agent Collaboration via System One-Guided Computational Division of Labor](https://arxiv.org/abs/2610.08155)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08155v1) | System One coordination and evidence reading in multi-agent collaboration. | — |
| **[Fast Models, Slow Evidence: A Paired and Self-Audited Evaluation of System-1 Decision Models for LLM Agent Harnesses](https://arxiv.org/abs/2610.02267)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02267v1) | Uses paired comparisons and self-auditing to evaluate decision models in Agent harnesses. | [GitHub](https://github.com/David-DL-Space/sys1-eval) ![Star](https://img.shields.io/github/stars/David-DL-Space/sys1-eval.svg?style=social&label=Star) |
| **[JevSpawn: Adaptive Agentic Inference through Compositional Action Spaces](https://arxiv.org/abs/2610.00437)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00437v1) | Composing finite action fields for adaptive agent inference. | [GitHub](https://github.com/Hoyant-Su/JevSpawn) ![Star](https://img.shields.io/github/stars/Hoyant-Su/JevSpawn.svg?style=social&label=Star) |
| **[SeLMRoute: Probabilistic Semantic Evidence for Large Language Model Routing](https://arxiv.org/abs/2609.34736)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34736v1) | Combines semantic probability features and candidate-performance estimates for cost-aware model routing. | [GitHub](https://github.com/Indigma-Innovations/SeLMRoute) ![Star](https://img.shields.io/github/stars/Indigma-Innovations/SeLMRoute.svg?style=social&label=Star) |
| **[You Only Edit Once: Incentivizing In-Context Capability of LLMs via Local Demonstration Refinement](https://arxiv.org/abs/2609.33609)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33609v1) | Learns local demonstration edits from downstream task feedback. | — |
| **[ScopeAct: Scoping Decision Models for Reliable Multi-Step Execution in Mobile GUI Agents](https://arxiv.org/abs/2609.30186)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.30186v1) | Studies the scope of decisions in multi-step mobile interface workflows. | — |
| **[Harness Tokenomics: A Router for the Enterprise Agentic Control Plane](https://arxiv.org/abs/2609.28919)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.28919v1) | Jev routing at cache-aware boundaries in enterprise coding harnesses. | — |
| **[JEV-Star: Fast, Low-Cost StarCraft II Control with Language-Model Planning](https://arxiv.org/abs/2609.27331)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27331v1) | Combines Jev action selection with language-model planning for StarCraft II control. | [GitHub](https://github.com/sc2musa/Jev_Star) ![Star](https://img.shields.io/github/stars/sc2musa/Jev_Star.svg?style=social&label=Star) |
| **[Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents](https://arxiv.org/abs/2609.23986)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.23986v1) | Uses System One decisions to control memory operations in an Agent workflow. | [GitHub](https://github.com/libingzheren/Jev-Mem) ![Star](https://img.shields.io/github/stars/libingzheren/Jev-Mem.svg?style=social&label=Star) |
| **[Redundant or Necessary? A Benchmark for Detecting Redundant Steps in Agent Trajectories](https://arxiv.org/abs/2605.29893)** | arXiv | [2026-05-28](https://arxiv.org/abs/2605.29893v1) | Benchmarking Jev and LLMs as redundant-step detectors for agent trajectories. | — |

#### Multimodal Perception and Embodied Decisions (17)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models](https://arxiv.org/abs/2610.36595)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36595v1) | Learns task formalizations for execution by typed decision models. | — |
| **[JevVLA: Jev-Inspired Energy-Based Adaptation for Vision-Language-Action Policies](https://arxiv.org/abs/2610.35010)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35010v1) | Uses conditional energy scoring to adapt vision-language-action policies for discrete and continuous decisions. | [GitHub](https://github.com/ZJU4EmbodiedAI/JevVLA) ![Star](https://img.shields.io/github/stars/ZJU4EmbodiedAI/JevVLA.svg?style=social&label=Star) |
| **[Seeing the Options: What Should a Visual Candidate See?](https://arxiv.org/abs/2610.33702)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33702v1) | Studies what visual candidates should attend to when computing decision scores. | — |
| **[RoboJev: An Open Vision-Language Judge for Robot Success Detection](https://arxiv.org/abs/2610.33718)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33718v1) | Uses vision-language judgments to detect robot task completion. | [GitHub](https://github.com/josefchen/robojev) ![Star](https://img.shields.io/github/stars/josefchen/robojev.svg?style=social&label=Star) |
| **[EditJev: System One Routing for Image Editing Models](https://arxiv.org/abs/2610.32635)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32635v1) | System One routing among candidate image-editing models. | — |
| **[CovNav: Conformal Prediction-Guided Adaptive Inference for Object Goal Navigation](https://arxiv.org/abs/2610.27677)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.27677v1) | Uses conformal uncertainty to route navigation judgments between spatial and reasoning models. | — |
| **[UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models](https://arxiv.org/abs/2610.25784)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25784v1) | Studies accuracy supervision and probability calibration in trimodal decision models. | [GitHub](https://github.com/wjnwjnwj/UniJev) ![Star](https://img.shields.io/github/stars/wjnwjnwj/UniJev.svg?style=social&label=Star) |
| **[Qwen-Audio-Jev: A Unified Interface for Audio Decisions](https://arxiv.org/abs/2610.21614)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21614v1) | A unified interface for audio-conditioned decisions. | — |
| **[Audio System One Model: Typed Probabilistic Perception of Emotion in Speech](https://arxiv.org/abs/2610.22401)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.22401v1) | Runtime choice, score, and Boolean questions about speech emotion. | — |
| **[VideoJev: System One Model for Video Understanding and Interaction](https://arxiv.org/abs/2610.18615)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18615v1) | Uses candidate projections and task-specific event normalization for video decisions. | [GitHub](https://github.com/MCG-NJU/VideoJev) ![Star](https://img.shields.io/github/stars/MCG-NJU/VideoJev.svg?style=social&label=Star) |
| **[Proactive Physical AI through Continuous Observation and Timely Intervention](https://arxiv.org/abs/2610.16967)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16967v1) | StreamingJev decides when a physical agent should intervene. | — |
| **[Embodied Skill Bench: Benchmarking How Well Agents with Embodied Skills Perform on Physical Tasks](https://arxiv.org/abs/2610.16238)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16238v1) | Evaluating Jev motion and gripper decisions within embodied skills. | [GitHub](https://github.com/HanZhi306/EmbodiedSkill-Bench) ![Star](https://img.shields.io/github/stars/HanZhi306/EmbodiedSkill-Bench.svg?style=social&label=Star) |
| **[Visual Jev Rewards: Reference-Bound Verification for Multi-Subject Image Generation](https://arxiv.org/abs/2610.09328)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.09328v1) | Reference-bound visual decision rewards for multi-subject image generation. | — |
| **[Decision Readouts for Text-Mediated Video Anomaly Detection: An Exploratory Evaluation of Jev and Qwen](https://arxiv.org/abs/2609.34180)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34180v1) | Text-mediated video anomaly judgments with Jev and alternative readouts. | — |
| **[NavJev: Efficient Vision-Language Navigation via Action-Centric Visual Compression and Discriminative Action-Semantic Memory](https://arxiv.org/abs/2609.34969)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34969v1) | Visual compression and action-semantic memory for Jev navigation. | — |
| **[RoboICL: Embodied In-Context Learning with GPT-6 Astra](https://arxiv.org/abs/2609.34261)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34261v1) | Jev-gated action reuse in an embodied in-context learning system. | [GitHub](https://github.com/Mosi-AI/RoboICL) ![Star](https://img.shields.io/github/stars/Mosi-AI/RoboICL.svg?style=social&label=Star) |
| **[JEVQA - Video Quality from Metadata, Bitstream, and Pixel Features with a General-Purpose Decision Model](https://arxiv.org/abs/2609.24395)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24395v1) | Video-quality judgments from metadata, bitstream information, and pixel features. | — |

#### Medical and Clinical Decisions (16)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Radiology Guideline-derived Decision Graph for Efficient Clinical Decision Support](https://arxiv.org/abs/2610.40327)** | arXiv | [2026-10-29](https://arxiv.org/abs/2610.40327v1) | Localized System One judgments with deterministic clinical-guideline traversal. | — |
| **[Decision and System One models in rheumatology: accuracy and calibration on specialty-training examination questions and diagnostic case vignettes](https://arxiv.org/abs/2610.40318)** | arXiv | [2026-10-29](https://arxiv.org/abs/2610.40318v1) | Accuracy and calibration on rheumatology examinations and diagnostic vignettes. | — |
| **[Benchmarking decision models against generative large language models on medical multiple-choice questions](https://arxiv.org/abs/2610.38448)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38448v1) | Comparing decision and generative models on matched MedQA questions. | — |
| **[MedJev: Evaluating Zero-Shot System-One Decision Making in Medicine](https://arxiv.org/abs/2610.36006)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.36006v1) | Evaluates zero-shot System One decision making across medical tasks. | [GitHub](https://github.com/Simonlee711/MedJev) ![Star](https://img.shields.io/github/stars/Simonlee711/MedJev.svg?style=social&label=Star) |
| **[Can JEV Support Clinical Trial Criteria Assessment?](https://arxiv.org/abs/2610.35721)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35721v1) | Native Jev probabilities for clinical-trial eligibility criteria. | — |
| **[The Value of System 1 Models in Medicine](https://arxiv.org/abs/2610.31315)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31315v1) | Medical task and language comparisons separating knowledge, text understanding, clinical judgment, and imaging. | — |
| **[RetiJev: Fast and Source-Grounded Ophthalmic Decision Models](https://arxiv.org/abs/2610.30947)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.30947v1) | Source-grounded, direct candidate scoring for ophthalmic decisions. | [GitHub](https://github.com/Awenbocc/RetiJev) ![Star](https://img.shields.io/github/stars/Awenbocc/RetiJev.svg?style=social&label=Star) |
| **[Decision language models as affordable and rapid alternatives to LLM judges of clinical generative AI](https://arxiv.org/abs/2610.28826)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28826v1) | Clinical-output judging across applications with physician-, jury-, and generator-based reference standards. | — |
| **[A general-purpose System One decision model for clinical records](https://arxiv.org/abs/2610.27099)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.27099v1) | Clinical-record reading and trial screening with patient-held-out and external evaluation. | — |
| **[Native Probability Outputs for Clinical Triage: An Evaluation of Calibration and Decision Accuracy](https://arxiv.org/abs/2610.24692)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24692v1) | Calibration and action accuracy for clinical triage probabilities. | — |
| **[How Reliable Are System-One Decisions in Medicine? A Comparative Study of Jev, Jev-like Models, and LLMs](https://arxiv.org/abs/2610.18529)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18529v1) | Comparative reliability evaluation of JEV, open decision models, and medical LLMs. | — |
| **[Can Multimodal Decision Models Classify Breast Ultrasound Images? Benchmarking CLEF and CLEF-Flash Across Prompts and Datasets](https://arxiv.org/abs/2610.13675)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.13675v1) | CLEF and CLEF-Flash evaluation across breast-ultrasound prompts and datasets. | — |
| **[OmniMed-Jev: Calibrating LVLM Confidence for Trustworthy Medical Multimodal Decisions via System One](https://arxiv.org/abs/2610.00381)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00381v1) | Medical multimodal models with runtime typed candidates and probabilities. | [GitHub](https://github.com/lytang63/OmniMed-Jev) ![Star](https://img.shields.io/github/stars/lytang63/OmniMed-Jev.svg?style=social&label=Star) |
| **[Jev Matches 7B Language Models for Speech-Neuroprosthesis Rescoring](https://arxiv.org/abs/2609.33538)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33538v1) | Jev rescoring of speech-neuroprosthesis candidate transcripts. | [GitHub](https://github.com/gabrycina/how-much-language-model) ![Star](https://img.shields.io/github/stars/gabrycina/how-much-language-model.svg?style=social&label=Star) |
| **[Jev in Medicine: A Benchmark Evaluation](https://arxiv.org/abs/2609.34024)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.34024v1) | An initial benchmark of Jev on medical multiple-choice questions. | — |
| **[Can Jev Judge Radiology Reports? Evaluating a System One Model for Clinical Factuality](https://arxiv.org/abs/2609.27607)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27607v1) | Clinical factuality assessment of radiology reports. | — |

#### Legal and Compliance Decisions (5)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority](https://arxiv.org/abs/2610.29961)** | arXiv | [2026-10-21](https://arxiv.org/abs/2610.29961v1) | Legal decisions and abstention when relevant authority is missing. | — |
| **[DKnown-Jev: Fine-Tuning and Evaluation of a JEV-Style Model for Tasks Involving Normative Knowledge](https://arxiv.org/abs/2610.24358)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24358v1) | Adapting Jev-style models to decisions requiring normative knowledge. | — |
| **[Law as a Verifiable Domain: Using Real-World Judicial Outcomes to Evaluate AI Legal Reasoning](https://www.legalforecastbench.org/paper/)** | Technical Report | [2026-10-13](https://www.legalforecastbench.org/paper/) | Uses judicial outcomes to evaluate legal reasoning, including Jev judgments over document summaries. | [GitHub](https://github.com/johnhughes3/LegalForecastBench) ![Star](https://img.shields.io/github/stars/johnhughes3/LegalForecastBench.svg?style=social&label=Star) |
| **[Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding](https://arxiv.org/abs/2609.27678)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27678v1) | Evaluates legal-document understanding through rubric scores and final decisions. | [GitHub](https://github.com/ZF-Utokyo/Jev-Benchmark) ![Star](https://img.shields.io/github/stars/ZF-Utokyo/Jev-Benchmark.svg?style=social&label=Star) |
| **[Jev versus Generative LLMs for Annotating Judicial Decisions: Quality, Time, and Cost of Structured Outputs for 120 Judgments from the São Paulo Court of Justice](https://raw.githubusercontent.com/lab-dados/jev-anotacao-sentencas/fe10f3347ed7220d11321aab94f9206fdc21eddf/docs/relatorio.pdf)** | Technical Report | [2026-09-16](https://github.com/lab-dados/jev-anotacao-sentencas/commit/fe10f3347ed7220d11321aab94f9206fdc21eddf) | Evaluates typed decision models for structured annotation of Brazilian judicial documents. | [GitHub](https://github.com/lab-dados/jev-anotacao-sentencas) ![Star](https://img.shields.io/github/stars/lab-dados/jev-anotacao-sentencas.svg?style=social&label=Star) |

#### Financial and Economic Decisions (2)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[A Thermometer, Not an Analyst: Lawful Uses of a Text Judge in a Live Trading Lab](https://alexvidovich.com/papers/text-judge)** | Technical Report | [2026-10-09](https://alexvidovich.com/papers/text-judge) | Operational limits and uses of a text judge in a live trading laboratory. | — |
| **[Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge](https://arxiv.org/abs/2610.08675)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08675v1) | Financial evidence judgments tested through same-number citation substitutions. | — |

#### Security Screening and Authorization (24)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[ReDence: A Hybrid Agentic and System One Model Framework for Rapid, Evidence-Grounded Detection of Social Engineering Scams](https://arxiv.org/abs/2610.30963)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.30963v1) | Combines evidence-gathering Agents with decision models for social-engineering scam detection. | — |
| **[From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection](https://arxiv.org/abs/2610.20907)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20907v1) | Prompt-injection detection with calibration and deferral policies. | — |
| **[Diagnose Before You Refine: Multi-Dimensional Judge Feedback for Query-Efficient Jailbreak Attacks](https://arxiv.org/abs/2610.19971)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19971v1) | Probabilistic Jev feedback guides query-budgeted jailbreak refinement. | — |
| **[SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models](https://arxiv.org/abs/2610.17727)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.17727v1) | Screens malicious Agent skills using entailment-based decisions and fixed review thresholds. | — |
| **[Jev-Guard: Fast Routing and Auditing Agent Actions over Editable Policy Trees](https://arxiv.org/abs/2610.18326)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18326v1) | Audits and routes Agent actions over editable policy trees. | — |
| **[Same Attack, Different Judge: A First Controlled Adversarial Comparison of Jev, LLM Judges, and Purpose-Built Safety Classifiers](https://arxiv.org/abs/2610.17820)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.17820v1) | Compares Jev, generative judges, and dedicated safety classifiers under controlled attacks. | — |
| **[Nudge the Judge: Uncovering Program Decision Hijacking in Real-World Jev Applications](https://arxiv.org/abs/2610.18612)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18612v1) | Examines program-decision hijacking attacks in Jev-based applications. | [GitHub](https://github.com/xiaoxiaohg8d/JevProbe-) ![Star](https://img.shields.io/github/stars/xiaoxiaohg8d/JevProbe-.svg?style=social&label=Star) |
| **[Poisoned into Action: Context Attacks on Typed Decision Workflows](https://arxiv.org/abs/2610.15537)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15537v1) | Studies how retrieval contamination affects persistent state and typed decisions in Agents. | [GitHub](https://github.com/WuXixiong/jev-poisoning-bench) ![Star](https://img.shields.io/github/stars/WuXixiong/jev-poisoning-bench.svg?style=social&label=Star) |
| **[One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails](https://arxiv.org/abs/2610.12292)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.12292v1) | Studies attacks on Agent guardrails through the candidate-option channel. | [GitHub](https://github.com/ArminAzizi98/option-channel-attack) ![Star](https://img.shields.io/github/stars/ArminAzizi98/option-channel-attack.svg?style=social&label=Star) |
| **[Probabilistic Sensing, Deterministic Authority: Admitting Model-Produced Observations into Sufficiency-Checked Governance Contracts](https://arxiv.org/abs/2610.10978)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10978v1) | Integrates model-produced probabilistic observations with deterministic authorization contracts. | — |
| **[Benchmarking System One Models in Online Moderation](https://arxiv.org/abs/2610.07953)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07953v1) | Accuracy, latency, and automation tradeoffs in online moderation. | — |
| **[Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use](https://arxiv.org/abs/2610.04985)** | arXiv | [2026-10-04](https://arxiv.org/abs/2610.04985v1) | Application manipulation, training-supply-chain attacks, and leakage through restricted outputs. | [GitHub](https://github.com/shihe98/Security_Privacy_Jev) ![Star](https://img.shields.io/github/stars/shihe98/Security_Privacy_Jev.svg?style=social&label=Star) |
| **[SecJev: Bringing Security Expertise to System One Decision Models](https://arxiv.org/abs/2610.03073)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03073v1) | Specializing System One decision models for cybersecurity judgments. | [GitHub](https://github.com/UESTC1010/SecJev) ![Star](https://img.shields.io/github/stars/UESTC1010/SecJev.svg?style=social&label=Star) |
| **[To Jev or Not? Evaluating the Accuracy and Efficiency of Structured Decision Models for Hate-Speech Moderation](https://arxiv.org/abs/2610.03324)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03324v1) | Comparing structured decision models for hate-speech moderation. | — |
| **[Jev-IDS: System One Models for Network Intrusion Detection](https://arxiv.org/abs/2610.01079)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.01079v1) | Jev-based network intrusion detection under limited labels. | — |
| **[A First Glance at Jev for Network Traffic Classification: Accuracy, Processing Time, and Cost](https://arxiv.org/abs/2610.00376)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00376v1) | Network traffic classification from early-packet features using Jev. | — |
| **[JEV as a Judge for Agent Trace Security: An Empirical Comparison with Generative LLM Judges](https://arxiv.org/abs/2609.34862)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34862v1) | Retrospective security judgments over agent execution traces. | — |
| **[JevVibe: Efficient Classification-Guided Secure Code Generation](https://arxiv.org/abs/2609.34963)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34963v1) | Classification-guided code security with direct Jev vulnerability judgments. | — |
| **[Evaluating System One Models for Agent Security Decisions: Reliability, Calibration, and Selective Automation](https://arxiv.org/abs/2609.33401)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33401v1) | Evaluates security detection, probability calibration, and selective automation in Agent workflows. | — |
| **[JevAdvBench: A Benchmark and Black-Box Attacks for Reinforcement Learning for Calibrated Decisions Models](https://arxiv.org/abs/2609.31142)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.31142v1) | Introduces a decision-model robustness benchmark and black-box attacks that preserve task facts. | — |
| **[Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures](https://arxiv.org/abs/2609.29429)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29429v1) | Uses typed decision outputs for zero-shot detection of AI alignment failures. | [GitHub](https://github.com/sumleo/RLCDAlignBench) ![Star](https://img.shields.io/github/stars/sumleo/RLCDAlignBench.svg?style=social&label=Star) |
| **[Auditing System-1 Models on Biosecurity-Relevant Benchmarks: Calibration, Selective Prediction, and Permutation Instability in a Non-Generative Model](https://arxiv.org/abs/2609.30454)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.30454v1) | Biosecurity-relevant evaluation with selective prediction and option-permutation checks. | — |
| **[Calibrated Decision Models for Autonomous Penetration-Testing Harnesses: JEV and Laya as System One Decision Layers for LLM-Driven Pentest Agents](https://arxiv.org/abs/2609.28940)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.28940v1) | Integrates typed verification, pruning, and severity judgments into autonomous penetration-testing workflows. | — |
| **[Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model](https://arxiv.org/abs/2609.23959)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.23959v1) | One-pass scam-call screening with an open decision model. | — |

#### Communication Control and Edge Services (5)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[SatOps-Decision: Low-Latency Discriminative Decisions for Onboard Satellite Communication Operations](https://arxiv.org/abs/2610.38697)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38697v1) | Discriminative decisions for latency-constrained satellite communication operations. | — |
| **[System One Models for Wireless Decision-Making:Applications and Performance Evaluation](https://arxiv.org/abs/2610.04345)** | arXiv | [2026-10-03](https://arxiv.org/abs/2610.04345v1) | System One decision models for wireless control and resource allocation. | — |
| **[Type-Safe Decision Frameworks for Agentic 5G Control: A Theory-Driven Testbed Characterization of Where They Can Be Applied](https://arxiv.org/abs/2609.33689)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33689v1) | Hosted, open, and retrofitted decision interfaces in an agentic 5G testbed. | — |
| **[Replacing Large Language Models with Jev Decision Models for Low-Latency Edge Service Orchestration](https://arxiv.org/abs/2609.22753)** | arXiv | [2026-09-19](https://arxiv.org/abs/2609.22753v1) | Studies typed intent interpretation for edge-service orchestration under shared scheduling logic. | [GitHub](https://github.com/OniReimu/Edge-Computing-JEV) ![Star](https://img.shields.io/github/stars/OniReimu/Edge-Computing-JEV.svg?style=social&label=Star) |
| **[Intent Interpretation at RIC Timescales: Jev Decision Models versus Large Language Models in 6G Open RAN](https://arxiv.org/abs/2609.23136)** | arXiv | [2026-09-19](https://arxiv.org/abs/2609.23136v1) | Evaluates typed intent interpretation for radio-control decisions at Open RAN timescales. | [GitHub](https://github.com/OniReimu/6G-JEV) ![Star](https://img.shields.io/github/stars/OniReimu/6G-JEV.svg?style=social&label=Star) |

#### Industrial Monitoring and Evidence Acquisition (6)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Lev-3B: A Data Recipe for Compact Probabilistic Log Decision Models](https://arxiv.org/abs/2610.38915)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38915v1) | Data recipes for a compact probabilistic log-decision model. | — |
| **[AgriJev: Efficient Agricultural Candidate Scoring with Multi-Scale Adapted Models](https://arxiv.org/abs/2610.19478)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19478v1) | Adapted candidate scorers for agricultural decision tasks. | — |
| **[Where Can a Decision Model Diagnose HVAC Faults? Reasoning Demand, Physical Representation, and Robustness Under Shift](https://arxiv.org/abs/2610.09937)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.09937v1) | HVAC fault decisions under reasoning, representation, and distribution changes. | — |
| **[JevForest: Path Voting for Budgeted Feature Acquisition](https://arxiv.org/abs/2610.10615)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10615v1) | Tree-path voting chooses which semantic features to acquire from Jev. | [GitHub](https://github.com/qzqdz/jevforest) ![Star](https://img.shields.io/github/stars/qzqdz/jevforest.svg?style=social&label=Star) |
| **[HydroJEV: A one-second, training-free screen for cyber-attack and fault attribution in water distribution networks](https://arxiv.org/abs/2610.02048)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02048v1) | Training-free Jev screening for water-network attacks and faults. | — |
| **[Jev versus Large Language Models for Energy-Audit Recommendations: Accuracy, Calibration, and Cost](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7612779)** | SSRN | — | Jev versus LLMs and building-level baselines for energy-audit recommendations. | — |

#### Social Simulation and Behavioral Measurement (9)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[PsyJev: Psychological Analysis via System-1 Judgment](https://arxiv.org/abs/2610.36689)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36689v1) | Direct answer distributions for psychological analysis. | — |
| **[WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State](https://arxiv.org/abs/2610.28827)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28827v1) | Typed hierarchical planning with persistent state for interactive 3D worlds. | — |
| **[Towards Adaptive and Real-Survey-Aligned Simulated Urban Mobility Behaviour of Generative Agents](https://arxiv.org/abs/2610.22407)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.22407v1) | Comparing Jev and generative agents against real travel-survey behavior. | — |
| **[Jevolution: A Framework for Studying Communication and Collective Dynamics in AI Agents](https://arxiv.org/abs/2610.14449)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14449v1) | Jev-controlled experiments on agent communication and collective dynamics. | [GitHub](https://github.com/utkarshg20-org/jevolution) ![Star](https://img.shields.io/github/stars/utkarshg20-org/jevolution.svg?style=social&label=Star) |
| **[Probable but Not Valid: A Psychometric Audit of Decision Models as Synthetic Survey Respondents](https://arxiv.org/abs/2610.14912)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14912v1) | Psychometric validity of decision models as synthetic survey respondents. | — |
| **[Estimating Uncoded Crash Factors with Tabular Foundation and System One Models: Kumo Tabular and Jev](https://arxiv.org/abs/2610.10321)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10321v1) | Combining tabular models, Jev narrative judgments, and human recalibration. | [GitHub](https://github.com/pozapas/kumo-jev-crash-records) ![Star](https://img.shields.io/github/stars/pozapas/kumo-jev-crash-records.svg?style=social&label=Star) |
| **[KITE: Scaling Jev Population Experiments with Sparse Flagship Calibration](https://arxiv.org/abs/2609.27535)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27535v1) | Cached Jev behavioral kernels for population-scale simulation. | — |
| **[Calibrated Decisions at Scale: Converting Police Crash Narratives into Probabilistic Crash Variables with a System One Model (Jev)](https://arxiv.org/abs/2609.24052)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24052v1) | Converts crash narratives into Boolean, categorical, and ordinal decision questions. | — |
| **[Counting the Uncounted: Population-Level Surveillance of Documented Pregnancy and Fetal Harm in Police Crash Narratives with a System One Model (Jev)](https://arxiv.org/abs/2610.00213)** | arXiv | [2026-09-21](https://arxiv.org/abs/2610.00213v1) | Typed Jev extraction of pregnancy and fetal-harm evidence from crash narratives. | [GitHub](https://github.com/pozapas/pregnancy-crash-narratives) ![Star](https://img.shields.io/github/stars/pozapas/pregnancy-crash-narratives.svg?style=social&label=Star) |

------

### 📖Other Surveys and Awesome Lists

#### Other Surveys (6)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Jev survey: structured decisions, agents, and embodied intelligence](https://github.com/ZJU-OmniAI/Awesome-Jev/blob/main/docs/report.md)** | Technical Report | [2026-10-29](https://github.com/ZJU-OmniAI/Awesome-Jev/commit/4af0af31a9634a66d7ec2e9ff9007e0954038f27) | Focuses on Jev applications in Agents and embodied intelligence. | [GitHub](https://github.com/ZJU-OmniAI/Awesome-Jev) ![Star](https://img.shields.io/github/stars/ZJU-OmniAI/Awesome-Jev.svg?style=social&label=Star) |
| **[System One Decision Models: A Survey of the Typed Decision Contract, Its Ecosystem and Its Evidence](https://pozapas.github.io/system-one-models-survey/)** | Manuscript | [2026-10-29](https://pozapas.github.io/system-one-models-survey/) | Focuses on decision-model interfaces, architectures, probability calibration, and reliability evaluation. | [GitHub](https://github.com/pozapas/system-one-models-survey) ![Star](https://img.shields.io/github/stars/pozapas/system-one-models-survey.svg?style=social&label=Star) |
| **[The Hitchhiker's Guide to System 1 Models: Fast Decision-Making Beyond LLMS](https://arxiv.org/abs/2610.33775)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33775v1) | Focuses on System 1 model families, training methods, and cooperation with reasoning models. | — |
| **[A Survey on Jev: Prior Research, Adaptation Costs, and Evidence of System One Models](https://evan-py-chen.github.io/jev-survey/)** | SIGKDD Explorations | [2026-10-13](https://github.com/evan-py-chen/jev-survey/commit/43ebfa45af2d83218cc8943723cbbf3ce8df0151) | Focuses on decision-model research origins and the costs of adapting to new models, tasks, and deployment requirements. | [GitHub](https://github.com/evan-py-chen/jev-survey) ![Star](https://img.shields.io/github/stars/evan-py-chen/jev-survey.svg?style=social&label=Star) |
| **[Open decision models: survey of 2026-09-27](https://huggingface.co/EryriLabs/Nev-2B-GGUF/blob/main/survey-2026-09-27.md)** | Technical Report | [2026-09-27](https://huggingface.co/EryriLabs/Nev-2B-GGUF/blob/main/survey-2026-09-27.md) | Focuses on training, calibration, and quantized deployment of local decision models. | [Huggingface](https://huggingface.co/EryriLabs/Nev-2B-GGUF) |
| **[Typed Decision Models: An Early Evidence Audit and Evaluation Checklist](https://arxiv.org/abs/2609.32160)** | arXiv | [2026-09-26](https://arxiv.org/abs/2609.32160v1) | Focuses on evaluating Jev's accuracy, latency, cost, and probability calibration. | — |

#### Other Awesome Lists (20)

| Title | Venue | Time | Description | Code |
|:---|:---:|:---:|:---|:---|
| **[Awesome Jev Live](https://github.com/wh000wh000/awesome-jev-live)** | — | [2026-10-10](https://github.com/wh000wh000/awesome-jev-live/commit/963e5d7f293eb16fa289fe225366ef1a8c78e730) | Catalogs Jev applications and tools, marking how each entry has been checked. | [GitHub](https://github.com/wh000wh000/awesome-jev-live) ![Star](https://img.shields.io/github/stars/wh000wh000/awesome-jev-live.svg?style=social&label=Star) |
| **[awesome-jev — Jev Decision Atlas](https://github.com/kydlikebtc/awesome-jev)** | — | [2026-09-22](https://github.com/kydlikebtc/awesome-jev/commit/076bb032ed40465e5b9fb88ab3f07deabd79628a) | Focuses on recurring Jev usage patterns such as routing, filtering, and verification. | [GitHub](https://github.com/kydlikebtc/awesome-jev) ![Star](https://img.shields.io/github/stars/kydlikebtc/awesome-jev.svg?style=social&label=Star) |
| **[Awesome JEV](https://github.com/BeatAPI/awesome-jev)** | — | [2026-09-20](https://github.com/BeatAPI/awesome-jev/commit/27d583cef7393202e31aaf2d14bf86de8f5aa5e1) | Focuses on finding Jev projects for tasks such as search, routing, and context compaction. | [GitHub](https://github.com/BeatAPI/awesome-jev) ![Star](https://img.shields.io/github/stars/BeatAPI/awesome-jev.svg?style=social&label=Star) |
| **[awesome-jev](https://github.com/Promethe-us/awesome-jev)** | — | [2026-09-20](https://github.com/Promethe-us/awesome-jev/commit/8cc490060fd296c8c1304e249befa14a020c7dc9) | Focuses on routing, safety checks, and memory management with Jev in Agents. | [GitHub](https://github.com/Promethe-us/awesome-jev) ![Star](https://img.shields.io/github/stars/Promethe-us/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/heyjunpenn/awesome-jev)** | — | [2026-09-19](https://github.com/heyjunpenn/awesome-jev/commit/ac2165a82e5020923059c36fa26d6ac577c1865b) | Catalogs Jev applications, Agent tools, and related models, explaining Jev's use in each project. | [GitHub](https://github.com/heyjunpenn/awesome-jev) ![Star](https://img.shields.io/github/stars/heyjunpenn/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev use cases: TypeSafe AI Jev demos, repos, limits and examples](https://github.com/walidboulanouar/awesome-jev-use-cases)** | — | [2026-09-19](https://github.com/walidboulanouar/awesome-jev-use-cases/commit/4bd913cecd8b0bce1738e0040cdae68352b1381f) | Focuses on Jev application demos, use cases, and model limitations. | [GitHub](https://github.com/walidboulanouar/awesome-jev-use-cases) ![Star](https://img.shields.io/github/stars/walidboulanouar/awesome-jev-use-cases.svg?style=social&label=Star) |
| **[awesome-jev-tools](https://github.com/v-modal/awesome-jev-tools)** | — | [2026-09-19](https://github.com/v-modal/awesome-jev-tools/commit/824af38cf30ad504f9cdf9fd11d6fedc3465d153) | Focuses on Jev in business workflows, including classification, routing, scoring, and verification. | [GitHub](https://github.com/v-modal/awesome-jev-tools) ![Star](https://img.shields.io/github/stars/v-modal/awesome-jev-tools.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/cobanov/awesome-jev)** | — | [2026-09-18](https://github.com/cobanov/awesome-jev/commit/c8c04572b13c2de76d79802849f8f021be10ef99) | Focuses on Jev framework integrations, context compaction, and safety checks. | [GitHub](https://github.com/cobanov/awesome-jev) ![Star](https://img.shields.io/github/stars/cobanov/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/Amal-David/awesome-jev)** | — | [2026-09-18](https://github.com/Amal-David/awesome-jev/commit/a990d53ee05b8b7f332befdb02057060c1ea223f) | Focuses on Jev application demos, Agent skills, and browser automation. | [GitHub](https://github.com/Amal-David/awesome-jev) ![Star](https://img.shields.io/github/stars/Amal-David/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/AppitStudio/awesome-jev)** | — | [2026-09-18](https://github.com/AppitStudio/awesome-jev/commit/a30e64e72af8b91f608752962705ed5bfbcb42da) | Focuses on using an Agent skill to find Jev applications and starter examples. | [GitHub](https://github.com/AppitStudio/awesome-jev) ![Star](https://img.shields.io/github/stars/AppitStudio/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/fatwang2/awesome-jev)** | — | [2026-09-18](https://github.com/fatwang2/awesome-jev/commit/ffe97c55b3980a6a73f3ead63091a71ab834c63d) | Catalogs Jev applications and uses Jev to review project submissions. | [GitHub](https://github.com/fatwang2/awesome-jev) ![Star](https://img.shields.io/github/stars/fatwang2/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/kraayenjon/awesome-jev)** | — | [2026-09-18](https://github.com/kraayenjon/awesome-jev/commit/885e9ee1635e182623a63a7ded924bdb19c53c89) | Focuses on getting started with Jev, covering its three tasks, API usage, and application examples. | [GitHub](https://github.com/kraayenjon/awesome-jev) ![Star](https://img.shields.io/github/stars/kraayenjon/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/valentynkit/awesome-jev-typesafe)** | — | [2026-09-18](https://github.com/valentynkit/awesome-jev-typesafe/commit/a0ff109b3f0d0f607e923e34469c4cfe80eed2f3) | Focuses on Jev tools and skills for coding Agents. | [GitHub](https://github.com/valentynkit/awesome-jev-typesafe) ![Star](https://img.shields.io/github/stars/valentynkit/awesome-jev-typesafe.svg?style=social&label=Star) |
| **[Awesome Jev ZH](https://github.com/yzfly/awesome-jev-zh)** | — | [2026-09-18](https://github.com/yzfly/awesome-jev-zh/commit/74dffd893972933e8a19269d047892d5a27a4473) | Focuses on suitable Jev use cases, practical guidance, and capability limits. | [GitHub](https://github.com/yzfly/awesome-jev-zh) ![Star](https://img.shields.io/github/stars/yzfly/awesome-jev-zh.svg?style=social&label=Star) |
| **[Awesome Jev — System-1 Agent Architecture Radar](https://github.com/logicrw/awesome-jev-projects)** | — | [2026-09-18](https://github.com/logicrw/awesome-jev-projects/commit/cebeab0e64f5bc68053c602bfef53a3f424ccd18) | Focuses on model routing, tool selection, and context management with Jev in Agents. | [GitHub](https://github.com/logicrw/awesome-jev-projects) ![Star](https://img.shields.io/github/stars/logicrw/awesome-jev-projects.svg?style=social&label=Star) |
| **[Awesome Decision Models](https://github.com/AnotiaWang/awesome-decision-models)** | — | [2026-09-17](https://github.com/AnotiaWang/awesome-decision-models/commit/059b418a0d14f5154708241c3cd47bbbbfadc4e4) | Focuses on decision models, inference tools, and deployment platforms across providers. | [GitHub](https://github.com/AnotiaWang/awesome-decision-models) ![Star](https://img.shields.io/github/stars/AnotiaWang/awesome-decision-models.svg?style=social&label=Star) |
| **[Awesome JEV](https://github.com/OmniJev/awesome-jev-gallery)** | — | [2026-09-17](https://github.com/OmniJev/awesome-jev-gallery/commit/69a32849fc86844e699a5ec7141799fafd836286) | Focuses on System One models, Jev-related papers, and independent evaluations. | [GitHub](https://github.com/OmniJev/awesome-jev-gallery) ![Star](https://img.shields.io/github/stars/OmniJev/awesome-jev-gallery.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/hellogumbo/awesome-jev)** | — | [2026-09-17](https://github.com/hellogumbo/awesome-jev/commit/aa70a57b22b2af2ef33c7e1de2c0c34ecf8d5ab1) | Focuses on Jev SDKs, framework integrations, and Agent tools. | [GitHub](https://github.com/hellogumbo/awesome-jev) ![Star](https://img.shields.io/github/stars/hellogumbo/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev / TypeSafe](https://github.com/AbdelStark/awesome-typesafe-jev)** | — | [2026-09-17](https://github.com/AbdelStark/awesome-typesafe-jev/commit/049eea1349f9d107108a9a43957bafd765e220bb) | Focuses on getting started with Jev, designing questions, and setting decision thresholds. | [GitHub](https://github.com/AbdelStark/awesome-typesafe-jev) ![Star](https://img.shields.io/github/stars/AbdelStark/awesome-typesafe-jev.svg?style=social&label=Star) |
| **[awesome-jev](https://github.com/yibie/awesome-jev)** | — | [2026-09-17](https://github.com/yibie/awesome-jev/commit/e45958a13999c5c53c7a5e1b1e3f400cb060b716) | Focuses on practical Jev applications, grouping projects and use cases by business scenario. | [GitHub](https://github.com/yibie/awesome-jev) ![Star](https://img.shields.io/github/stars/yibie/awesome-jev.svg?style=social&label=Star) |
