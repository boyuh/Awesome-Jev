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
> 🔥**我们的综述论文已发布，欢迎阅读。**

------

### ✨总览

[Jev](https://docs.typesafe.ai/introduction) 是 TypeSafe AI 推出的决策模型。用户提供待分析的内容、问题和判断标准，模型返回选择结果、评分或概率，可用于分类、筛选、排序和流程控制。

Awesome Jev 收录 Jev 及相关决策模型的论文、模型资源和 API。研究条目按以下四个方向整理。

- **[模型与架构](#模型与架构)** 按决策分数的计算方式划分模型，涵盖语言概率读出、候选评分和原生决策建模三类方法。
- **[训练与推理](#️训练与推理)** 整理模型训练与适配、自适应推理和计算复用研究，包括知识蒸馏、循环推理和模型级联。
- **[评测与可靠性](#评测与可靠性)** 汇总通用评测基准，以及检验决策一致性、概率校准和不确定性的研究。
- **[应用领域](#应用领域)** 涵盖通用决策模型和 11 个应用领域，包括检索、智能体工具选择、多模态感知与临床决策。

文末另列[其他综述与 Awesome 列表](#其他综述与-awesome-列表)，供延伸阅读和资源查找。

> [!IMPORTANT]
> **欢迎作者提供官方简介**
>
> - **简介要求**：用 **1–2 句话**概括论文或项目的主要贡献。
> - **联系方式**：邮箱 `hanboyu23z@ict.ac.cn`、**Issues** 或 **Pull requests**。
> - **条目更新**：我们会据此更新简介，并添加 ![Author Verified](assets/awesome-jev/author-verified.svg) 标记。
>
> 让您的工作得到准确介绍，也帮助更多读者发现值得关注的研究与项目。

------

### ✒️ 引用

如果你的研究参考了本文的分类框架或文献梳理，请使用下面的 BibTeX 条目引用本文。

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

### 📚目录

- [✨总览](#总览)
- [✒️ 引用](#️-引用)
- [🔧闭源API](#闭源api)
- [⭐模型与架构](#模型与架构)
  - [语言概率读出](#语言概率读出-13)
  - [候选评分](#候选评分-14)
  - [原生决策建模](#原生决策建模-7)
- [🖥️训练与推理](#️训练与推理)
  - [训练](#训练-15)
  - [推理](#推理-7)
- [📏评测与可靠性](#评测与可靠性)
  - [基准与通用能力](#基准与通用能力-7)
  - [决策一致性](#决策一致性-2)
  - [校准与概率可靠性](#校准与概率可靠性-3)
- [🌐应用领域](#应用领域)
  - [通用决策模型](#通用决策模型-13)
  - [检索与数据服务](#检索与数据服务-26)
  - [推荐与个性化](#推荐与个性化-5)
  - [Agent 与工具决策](#agent-与工具决策-25)
  - [多模态感知与具身决策](#多模态感知与具身决策-17)
  - [医学与临床决策](#医学与临床决策-16)
  - [法律与合规决策](#法律与合规决策-5)
  - [金融与经济决策](#金融与经济决策-2)
  - [安全筛查与授权](#安全筛查与授权-24)
  - [通信控制与边缘服务](#通信控制与边缘服务-5)
  - [工业监测与证据获取](#工业监测与证据获取-6)
  - [社会模拟与行为测量](#社会模拟与行为测量-9)
- [📖其他综述与 Awesome 列表](#其他综述与-awesome-列表)
  - [其他综述](#其他综述-6)
  - [其他 Awesome 列表](#其他-awesome-列表-20)

------

### 🔧闭源API

| 公司 | API | 能力 |
|:---|:---|:---|
| TypeSafe AI | **[Jev](https://docs.typesafe.ai/introduction)** | 可从给定选项中选择答案（Choice）、按指定量表评分（Score），或判断陈述是否成立（Noul），并返回相应概率。 |
| OpenAI | **[Responses API](https://developers.openai.com/api/docs/guides/structured-outputs)** | Structured Outputs 通过 JSON Schema 约束生成的决策字段，支持枚举、数值和布尔值。 |
| Anthropic | **[Claude API](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)** | 通过 JSON Schema 输出结构化分类结果，并通过 strict tool use 约束工具参数。 |
| Google | **[Gemini API](https://ai.google.dev/gemini-api/docs/structured-output)** | 通过结构化输出完成枚举类别分类，并为 Agent 工作流生成结构化输入。 |

------

### ⭐模型与架构

#### 语言概率读出 (13)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](https://arxiv.org/abs/2610.22131)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22131v1) | 并行读取合法标签词元，再确定性构造多模态结构化输出。 | [GitHub](https://github.com/InternLM/Intern-Decision) ![Star](https://img.shields.io/github/stars/InternLM/Intern-Decision.svg?style=social&label=Star) |
| **[Prism-1: Position- and Rival-Independent Scoring for System One Models](https://arxiv.org/abs/2610.22066)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22066v1) | 从语言模型输出层读取 Yes/No 概率，对相互隔离的候选块进行评分。 | — |
| **[StartLux-Decision: AutoThink Decision Models with Reinforcement Learning for Calibrated Deliberative Decisions](https://arxiv.org/abs/2610.17309)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17309v1) | 结合即时概率读出与按需显式推理。 | [GitHub](https://github.com/StartLuxLabs/StartLux-Decision) ![Star](https://img.shields.io/github/stars/StartLuxLabs/StartLux-Decision.svg?style=social&label=Star) |
| **[LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02076v1) | 用可变长度数字标识符的后缀似然计算候选概率。 | [GitHub](https://github.com/Athe-kunal/llm-as-jev) ![Star](https://img.shields.io/github/stars/Athe-kunal/llm-as-jev.svg?style=social&label=Star) |
| **[Mammoth-1 and Elephant-1: frontier decision models](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models)** | Technical Report | [2026-10](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models) | 通过调整 Qwen3.5 的注意力掩码，从语言模型输出头读取分数，在一次前向计算中完成决策。 | [Huggingface](https://huggingface.co/baselabs) |
| **[AnyJev Technical Report](https://arxiv.org/abs/2610.00831)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00831v1) | 结合标签先验修正与循环排列聚合的冻结模型读出。 | [GitHub](https://github.com/nokia-applied-research/AnyJev) ![Star](https://img.shields.io/github/stars/nokia-applied-research/AnyJev.svg?style=social&label=Star) |
| **[From Text Decisions to Pixels: An Study of Jev-Style Visual Choice Model](https://arxiv.org/abs/2609.29283)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29283v1) | 研究 Jev 风格视觉候选模型的适配与概率读出。 | — |
| **[OmniJev Technical Report](https://github.com/shapsider/OmniJev/blob/main/docs/TECHNICAL_REPORT.md)** | Technical Report | [2026-09-24](https://github.com/shapsider/OmniJev/commit/6cf572a2f440fe14bd43a29a7046eabfff36820e) | 结合字母概率读出、残差修正、LoRA 与 Brier 训练。 | [GitHub](https://github.com/shapsider/OmniJev) ![Star](https://img.shields.io/github/stars/shapsider/OmniJev.svg?style=social&label=Star) |
| **[Visual Jev: Accurate and Efficient Decisions from Shared Visual Context](https://arxiv.org/abs/2609.25845)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.25845v1) | 共享视觉上下文，并从语言输出层直接读取候选概率。 | [GitHub](https://github.com/guanxuyu-sv/Visual-Jev) ![Star](https://img.shields.io/github/stars/guanxuyu-sv/Visual-Jev.svg?style=social&label=Star) |
| **[this-that-model-1.0: A typed decision model that decides in 30 ms, for a millionth of a cent](https://arxiv.org/abs/2609.23886)** | arXiv | [2026-09-20](https://arxiv.org/abs/2609.23886v1) | 共享状态与答案槽，通过单词元概率完成多问题决策。 | [GitHub](https://github.com/FLock-io/this-that-model) ![Star](https://img.shields.io/github/stars/FLock-io/this-that-model.svg?style=social&label=Star) |
| **[Bespoke Nimble](https://github.com/bespokelabsai/nimble/blob/main/README.md)** | — | [2026-09-18](https://github.com/bespokelabsai/nimble/commit/95aa24c35865dfd91e9dbd31a3595afe6fa4fe19) | 通过 LoRA 与决策任务监督适配语言模型的答案词元读出。 | [GitHub](https://github.com/bespokelabsai/nimble) ![Star](https://img.shields.io/github/stars/bespokelabsai/nimble.svg?style=social&label=Star) |
| **[decider: one-pass typed decisions with calibrated probabilities](https://github.com/Mapika/decider/blob/main/README.md)** | — | [2026-09-16](https://github.com/Mapika/decider/commit/325155771c77562ed362a2ca6bcae1f0499dd9c5) | 统一训练后检查点与冻结指令模型的类型化决策读出。 | [GitHub](https://github.com/Mapika/decider) ![Star](https://img.shields.io/github/stars/Mapika/decider.svg?style=social&label=Star) |
| **[SemIf (formerly OpenJev)](https://github.com/TheoLeeCJ/SemIf-OpenJev/blob/master/README.md)** | — | [2026-09-16](https://github.com/TheoLeeCJ/SemIf-OpenJev/commit/5508e7b0227bb4505e2a1d6ac88846760199f0e9) | 从冻结语言模型的选项概率构造类型化决策接口。 | [GitHub](https://github.com/TheoLeeCJ/SemIf-OpenJev) ![Star](https://img.shields.io/github/stars/TheoLeeCJ/SemIf-OpenJev.svg?style=social&label=Star) |

#### 候选评分 (14)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation](https://arxiv.org/abs/2610.35654)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35654v1) | 利用跨度读出与选择性适配进行蕴含重排。 | [GitHub](https://github.com/Mei-TN/Jev-reranking) ![Star](https://img.shields.io/github/stars/Mei-TN/Jev-reranking.svg?style=social&label=Star) |
| **[RubriX: A Fast, Fine-Tunable Non-Autoregressive Rubric Judge](https://arxiv.org/abs/2610.34875)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34875v1) | 复用量表等级嵌入的非自回归评分模型。 | — |
| **[Decision-Native Recommendation with Large Language Models](https://arxiv.org/abs/2610.34124)** | arXiv | [2026-10-25](https://arxiv.org/abs/2610.34124v1) | 用共享评分头独立评估历史与候选表示。 | — |
| **[MJev-Spatial: System One Spatial Intelligence via Native Attention Matching](https://arxiv.org/abs/2610.22276)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22276v1) | 复用预训练模型的查询与键投影，对层次化空间候选进行匹配。 | [GitHub](https://github.com/Fr0zenCrane/MJev-Spatial) ![Star](https://img.shields.io/github/stars/Fr0zenCrane/MJev-Spatial.svg?style=social&label=Star) |
| **[Jeva: System One Models from First Principles](https://arxiv.org/abs/2610.18773)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18773v1) | 在类型化决策架构中分离语义编码、决策模块与候选覆盖检测。 | [GitHub](https://github.com/LiQiiiii/Jeva) ![Star](https://img.shields.io/github/stars/LiQiiiii/Jeva.svg?style=social&label=Star) |
| **[FunDM: Cheap & Label-Free Decision Models from Frozen Language Models](https://arxiv.org/abs/2610.17175)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17175v1) | 从冻结语言模型的中间层蒸馏轻量候选评分投影。 | [GitHub](https://github.com/Ujjawal-K-Panchal/FunDM) ![Star](https://img.shields.io/github/stars/Ujjawal-K-Panchal/FunDM.svg?style=social&label=Star) |
| **[MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface](https://arxiv.org/abs/2610.11316)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11316v1) | 利用多模态双编码器的状态与候选相似度进行候选评分。 | [GitHub](https://github.com/meta/meta-encoder-eval) ![Star](https://img.shields.io/github/stars/meta/meta-encoder-eval.svg?style=social&label=Star) |
| **[ufakzeka-karar: An Open Turkish Typed-Decision Model with Order-Invariant Option Scoring](https://arxiv.org/abs/2610.06744)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.06744v1) | 用隔离候选块与共享评分器进行土耳其语决策。 | [GitHub](https://github.com/ufakai/ufakzeka-karar) ![Star](https://img.shields.io/github/stars/ufakai/ufakzeka-karar.svg?style=social&label=Star) |
| **[Bongard: Training Machine Intuition](https://arxiv.org/abs/2609.39111)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.39111v1) | 结合共享证据编码与候选交互进行问题条件化决策。 | [GitHub](https://github.com/AgentBull/bongard) ![Star](https://img.shields.io/github/stars/AgentBull/bongard.svg?style=social&label=Star) |
| **[JevAny: Toward General Decision Intelligence](https://raw.githubusercontent.com/SimpleJev/JevAny/7832fd7ba3b0ba4205bf9f6d3457a7256e11e24e/reports/JevAny_Tech_Report.pdf)** | Technical Report | [2026-09-30](https://github.com/SimpleJev/JevAny/commit/b6a3780b6513e58bced10e95aae80272d77c5ba0) | 统一残差指针头与词元概率读出的模型接口。 | [GitHub](https://github.com/SimpleJev/JevAny) ![Star](https://img.shields.io/github/stars/SimpleJev/JevAny.svg?style=social&label=Star) |
| **[Can a Cacheable Decision Model Follow Rules?](https://arxiv.org/abs/2609.37832)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.37832v1) | 研究可缓存决策模型的规则敏感性与反事实训练。 | — |
| **[Dyad: Extending Large Language Models with Native Typed Decision-Making](https://arxiv.org/abs/2609.36116)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36116v1) | 在预训练语言策略上加入候选动作匹配分支，对当前可用动作进行选择。 | — |
| **[MoJev: Schema-Conditioned Causal Decision Learning with Large Language Models](https://raw.githubusercontent.com/molemo-lab/mojev/a74d58cd19ec573e83e8e27f9fecd837b8d830fb/paper/mojev-preprint.pdf)** | Technical Report | [2026-09-23](https://github.com/MoLeMo-Lab/mojev/commit/a74d58cd19ec573e83e8e27f9fecd837b8d830fb) | 结合分支注意力、类型化决策头与偏好监督。 | [GitHub](https://github.com/MoLeMo-Lab/mojev) ![Star](https://img.shields.io/github/stars/MoLeMo-Lab/mojev.svg?style=social&label=Star) |
| **[Kev](https://github.com/jaredpalmer/kev/blob/main/README.md)** | — | [2026-09-17](https://github.com/jaredpalmer/kev/commit/a0cc50e8526e72fce6333f8b99182192403791f0) | 利用可训练的指针读出在动态指定的候选中进行选择。 | [GitHub](https://github.com/jaredpalmer/kev) ![Star](https://img.shields.io/github/stars/jaredpalmer/kev.svg?style=social&label=Star) |

#### 原生决策建模 (7)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[From Laya to Vega: Open Non-Autoregressive Decision Models with Calibrated Probabilities](https://www.preprints.org/manuscript/202611.0781)** | Preprints.org | [2026-11-09](https://www.preprints.org/manuscript/202611.0781) | 介绍采用编码器与专用决策头的 Laya，以及基于冻结语言模型表征进行评分的 Vega。 | [GitHub](https://github.com/NandhaKishorM/laya) ![Star](https://img.shields.io/github/stars/NandhaKishorM/laya.svg?style=social&label=Star) |
| **[Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions](https://arxiv.org/abs/2610.25553)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.25553v1) | 组合集合条件评分与独立候选适用性判断。 | — |
| **[Verdict: Encode Once, Decide Many](https://arxiv.org/abs/2610.20778)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20778v1) | 结合共享状态编码、结构化注意力与专用评分头进行候选判断。 | — |
| **[Chinese-Jev: Bringing System One Model to Chinese-Language Tasks](https://arxiv.org/abs/2609.36965)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.36965v1) | 面向中文任务的类型化决策、领域模型与候选标记头。 | [GitHub](https://github.com/gulucaptain/Chinese-Jev) ![Star](https://img.shields.io/github/stars/gulucaptain/Chinese-Jev.svg?style=social&label=Star) |
| **[Decima: A Small, Calibrated, Permutation-Invariant Decision Model via Late-Interaction Distillation](https://github.com/amyrmahdy/decima/blob/main/docs/TECHNICAL-REPORT.md)** | Technical Report | [2026-09-27](https://github.com/amyrmahdy/decima/commit/4b0bea4ff327c0c81453102e50baf2ad343c9b75) | 通过后交互与蒸馏训练编码器式决策模型，并保持候选排列等变性。 | [GitHub](https://github.com/amyrmahdy/decima) ![Star](https://img.shields.io/github/stars/amyrmahdy/decima.svg?style=social&label=Star) |
| **[LAVOIR: Teaching a Single-Pass Decision Encoder When and What to Ask with Amortized Value of Information](https://arxiv.org/abs/2609.30706)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.30706v1) | 学习决策编码器何时以及应当追问哪些缺失信息。 | — |
| **[WaterSheep 0.1.0: Typed Decisions with Calibrated Probabilities from a Single Encoder Pass](https://doi.org/10.13140/rg.2.2.28606.45122)** | ResearchGate | — | 为 ModernBERT 配置专用决策头以进行类型化概率预测。 | [GitHub](https://github.com/SamratDuttaOfficial/WaterSheep) ![Star](https://img.shields.io/github/stars/SamratDuttaOfficial/WaterSheep.svg?style=social&label=Star) |

------

### 🖥️训练与推理

#### 训练 (15)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](https://arxiv.org/abs/2611.15592)** | arXiv | [2026-11-11](https://arxiv.org/abs/2611.15592v1) | 在相同骨干模型和训练方案下比较结构化决策的评分头。 | — |
| **[Predict the Reward, Not the World: World Reward Models for ML Agents](https://arxiv.org/abs/2610.38439)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38439v1) | 依据已执行程序对训练类型化奖励选择器。 | — |
| **[Decision Model Factory: Building Specialized Sovereign Decision Models](https://arxiv.org/abs/2610.34956)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34956v1) | 从明确任务需求构建专用、可自主部署的决策模型。 | — |
| **[Jev-DLC: Decision-Level Continual Learning from Typed Feedback](https://arxiv.org/abs/2610.31521)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31521v1) | 在冻结评分器之上用类型化纠正更新有界偏好状态。 | — |
| **[Our Own Jev: Typed Decisions in One Forward Pass, from an In-House Judge to Open LoRA Models](https://arxiv.org/abs/2610.29052)** | arXiv | [2026-10-21](https://arxiv.org/abs/2610.29052v1) | 通过 LoRA 适配评审模型以进行单次前向类型化预测。 | — |
| **[Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17205v1) | 比较决策读出适配与骨干参数适配。 | [GitHub](https://github.com/j-geuter/Jeff) ![Star](https://img.shields.io/github/stars/j-geuter/Jeff.svg?style=social&label=Star) |
| **[Large Decision Models: Repurposing Large Language Models as Single-Pass Decision Makers](https://arxiv.org/abs/2610.15501)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15501v1) | 从推理模型的答案分布训练单次前向决策模型。 | [GitHub](https://github.com/JianhuiWei7/LDM) ![Star](https://img.shields.io/github/stars/JianhuiWei7/LDM.svg?style=social&label=Star) |
| **[SanSi: A Looped Typed Decision Model for System 1.5 Thinking](https://arxiv.org/abs/2610.07730)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07730v1) | 结合循环决策计算、选项词元读出与逐轮概率修正。 | — |
| **[From Probabilities to Decisions: Search and Multi-Teacher Distillation with Jev](https://arxiv.org/abs/2610.09188)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.09188v1) | 通过搜索与多教师蒸馏将 Jev 判断移出在线循环。 | — |
| **[From Retrieval to Typed Decisions: Calibrated System One Models from Biomedical Sentence Encoders](https://arxiv.org/abs/2610.02486)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02486v1) | 将生物医学句向量模型适配为类型化概率决策模型。 | [GitHub](https://github.com/pritamdeka/sbert2s1) ![Star](https://img.shields.io/github/stars/pritamdeka/sbert2s1.svg?style=social&label=Star) |
| **[Beyond Outcome Rewards: Post-Rationale Distribution Optimization for Selective Prediction in Reasoning Models](https://arxiv.org/abs/2609.38850)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.38850v1) | 用适当评分规则优化采样推理过程之后的答案分布。 | [GitHub](https://github.com/ZimmyGao/openjev-rlcd) ![Star](https://img.shields.io/github/stars/ZimmyGao/openjev-rlcd.svg?style=social&label=Star) |
| **[Koa-decision: Fast and Consistent Structured Decision Making with Generative LLMs](https://arxiv.org/abs/2609.36115)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36115v1) | 在匹配任务上比较生成式骨干的结构化决策与 Jev。 | — |
| **[PACT: Pairwise-Anchored Calibrated Tuning for Single-Token Typed Decisions](https://arxiv.org/abs/2609.35865)** | arXiv | [2026-09-26](https://arxiv.org/abs/2609.35865v1) | 以配对关系、有序约束与扰动监督校准单词元决策。 | [GitHub](https://github.com/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions) ![Star](https://img.shields.io/github/stars/BennyLinntu/PACT-Pairwise-Anchored-Calibrated-Tuning-for-Single-Token-Typed-Decisions.svg?style=social&label=Star) |
| **[JevSoup: System-One Routing for Training-Free LoRA Composition](https://arxiv.org/abs/2609.30922)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.30922v1) | 在免训练 LoRA 组合前由 Jev 选择描述对应的专家。 | [GitHub](https://github.com/Leowang980/JevSoup) ![Star](https://img.shields.io/github/stars/Leowang980/JevSoup.svg?style=social&label=Star) |
| **[NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness](https://arxiv.org/abs/2609.08183)** | arXiv | [2026-09-08](https://arxiv.org/abs/2609.08183v1) | 分阶段 Agent 后训练，并增加只做预填充的决策分支。 | [GitHub](https://github.com/TokenRhythm/NeoHorse) ![Star](https://img.shields.io/github/stars/TokenRhythm/NeoHorse.svg?style=social&label=Star) |

#### 推理 (7)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[ThinkJev: One Thought, Every Budget for Calibrated Typed Decisions](https://arxiv.org/abs/2610.37732)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.37732v1) | 复用同一推理轨迹以适配不同类型化决策预算。 | — |
| **[Truncated Reasoning Under a Budget: Evaluating System-1 Models as Decision-Makers](https://arxiv.org/abs/2610.25768)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25768v1) | 通过离线回放评测决策模型对截断推理轨迹的利用。 | — |
| **[LEV: Thinking Fast and Deep with Looped Decision Models](https://arxiv.org/abs/2610.20951)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20951v1) | 带共享指针读出与自适应退出的循环决策模型。 | [GitHub](https://github.com/OpenLAIR/lev) ![Star](https://img.shields.io/github/stars/OpenLAIR/lev.svg?style=social&label=Star) |
| **[Selective Reasoning for Typed Decision Models: When to Start, Read, and Stop](https://arxiv.org/abs/2610.19644)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19644v1) | 分别决定何时开始推理、读取概率以及停止。 | — |
| **[JevCascade: Readout Stability and Inference-Time Compute Allocation for Prefill-Only Decision Models](https://arxiv.org/abs/2610.07716)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07716v1) | 研究候选菜单变化下的读出稳定性与推理预算分配。 | [GitHub](https://github.com/rlisml/jev-cascade) ![Star](https://img.shields.io/github/stars/rlisml/jev-cascade.svg?style=social&label=Star) |
| **[JET: Justification Evaluation in Transformer](https://arxiv.org/abs/2609.33874)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33874v1) | 通过共享前缀与候选似然实现本地决策推理。 | — |
| **[REFLEX with Jev for Efficient Selective Control in LLM Agents](https://arxiv.org/abs/2609.26532)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.26532v1) | 结合有界动作选择与生成模型回退进行选择性 Agent 控制。 | — |

------

### 📏评测与可靠性

#### 基准与通用能力 (7)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[System1-Arena: Which Decisions Can Be Left to System 1?](https://arxiv.org/abs/2610.21244)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21244v1) | 提出覆盖静态、闭环与实时决策任务的评测基准。 | [GitHub](https://github.com/TianyuCodings/S1-Arena) ![Star](https://img.shields.io/github/stars/TianyuCodings/S1-Arena.svg?style=social&label=Star) |
| **[Typed Decision Models on Tabular Data](https://arxiv.org/abs/2610.19536)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19536v1) | 比较表格布局与问题改写对类型化决策的影响。 | — |
| **[Jev-ToM: Evaluating Theory of Mind in Typed Decision Models](https://arxiv.org/abs/2610.18610)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18610v1) | 将信念、意图与情绪理解表述为有限候选决策。 | [GitHub](https://github.com/HKUST-KnowComp/Jev-ToM) ![Star](https://img.shields.io/github/stars/HKUST-KnowComp/Jev-ToM.svg?style=social&label=Star) |
| **[Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks](https://arxiv.org/abs/2610.11978)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11978v1) | 在知识、推理和多语言任务中比较 Jev 与通用 LLM。 | — |
| **[General Decision Models: Benchmarking and Insights Beyond Jev](https://arxiv.org/abs/2610.03935)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03935v1) | JEVal 跨领域基准、系统测试与推理到读出的自蒸馏。 | [GitHub](https://github.com/amazingljy1206/SII-Decision) ![Star](https://img.shields.io/github/stars/amazingljy1206/SII-Decision.svg?style=social&label=Star) |
| **[Benchmarking System One decision models against trained classifiers and language models for automated decision gates](https://arxiv.org/abs/2610.00346)** | arXiv | [2026-09-29](https://arxiv.org/abs/2610.00346v1) | 在相同决策门任务中比较训练分类器、Jev 与 LLM。 | — |
| **[Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647)** | arXiv | [2026-09-29](https://arxiv.org/abs/2609.37647v1) | 系统评测 Jev 的任务准确率、概率表现与推理效率。 | [GitHub](https://github.com/AppliedMachineLearning-Lab/jev-benchmarking) ![Star](https://img.shields.io/github/stars/AppliedMachineLearning-Lab/jev-benchmarking.svg?style=social&label=Star) |

#### 决策一致性 (2)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Correct Choices, Failed Sequences: Choice2Seq Benchmarks Correctness Retention Across Output Interfaces](https://arxiv.org/abs/2610.16191)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16191v1) | 比较完整答案选择与逐步构造的正确性保留。 | — |
| **[The Company a Question Keeps: Auditing Open Jev-Style Models for Retrieval](https://arxiv.org/abs/2610.14631)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14631v1) | 审计邻近问题对检索判断独立性的影响。 | — |

#### 校准与概率可靠性 (3)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models](https://arxiv.org/abs/2611.12521)** | arXiv | [2026-11-09](https://arxiv.org/abs/2611.12521v1) | 评估输入扰动下的概率校准、问题之间的干扰与归因解释的可信度。 | [GitHub](https://github.com/j2launay/jev-decision-models-xai) ![Star](https://img.shields.io/github/stars/j2launay/jev-decision-models-xai.svg?style=social&label=Star) |
| **[Typed Decision Models under Prevalence Shift and Label Budgets: Decision Training, Calibration, and Implicit Priors](https://arxiv.org/abs/2610.26325)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26325v1) | 分析类别比例和标注预算变化时的概率校准、隐含先验与决策训练。 | [GitHub](https://github.com/AbdulRahmanIqbal/tdm-prevalence-shift) ![Star](https://img.shields.io/github/stars/AbdulRahmanIqbal/tdm-prevalence-shift.svg?style=social&label=Star) |
| **[ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty](https://arxiv.org/abs/2610.17016)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.17016v1) | 提供精确真实概率的合成决策与校准基准。 | [GitHub](https://github.com/ishida-lab/ProbabilityBench) ![Star](https://img.shields.io/github/stars/ishida-lab/ProbabilityBench.svg?style=social&label=Star) |

------

### 🌐应用领域

#### 通用决策模型 (13)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32955v1) | 在多语言邮箱中比较决策模型、传统分类器与生成模型。 | — |
| **[How Well Do Decision Models Transfer to Vietnamese? An Empirical Study of Text Classification](https://arxiv.org/abs/2610.31422)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31422v1) | 评测决策模型向越南语分类任务的迁移。 | — |
| **[Does System One Transfer? Calibrated Typed-Decision Models, Label Budgets, and Translation for Indonesian Regional Languages](https://arxiv.org/abs/2610.14112)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.14112v1) | 比较印尼地区语言任务中的翻译、标注预算与迁移。 | — |
| **[Can Decision Models Understand Stance? Evaluating Jev Against General-Purpose LLMs](https://arxiv.org/abs/2610.11901)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11901v1) | 检验 Jev 在分类中对立场与主题线索的依赖。 | — |
| **[Can a System-One LLM Perform Knowledge Tracing When Few or No Learners Are Logged?](https://arxiv.org/abs/2610.11135)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.11135v1) | 研究少量或无学习者记录时的决策模型知识追踪。 | — |
| **[JEV versus LLMs: Accuracy, Cost and Calibration on Seven Political Science Replications](https://arxiv.org/abs/2610.06625)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.06625v1) | 在七项政治学复现研究中比较准确率、校准和成本。 | — |
| **[HakemBench: A Turkish Benchmark of Typed Decisions](https://arxiv.org/abs/2610.02293)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02293v1) | 提出覆盖候选选择、序数评分与布尔判断的土耳其语基准。 | [GitHub](https://github.com/ufakai/hakembench) ![Star](https://img.shields.io/github/stars/ufakai/hakembench.svg?style=social&label=Star) |
| **[Decide, Don't Generate: Competitive Dimensional ABSA with Jev's Typed Decisions](https://arxiv.org/abs/2609.35293)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.35293v1) | 用 Jev 类型化判断与监督校准完成多维情感分析。 | [GitHub](https://github.com/ZhangYiqun018/jev-dimabsa) ![Star](https://img.shields.io/github/stars/ZhangYiqun018/jev-dimabsa.svg?style=social&label=Star) |
| **[Emo-Jev: Probabilistic Reasoning for Emotion Classification with Jev](https://arxiv.org/abs/2610.08829)** | arXiv | [2026-09-27](https://arxiv.org/abs/2610.08829v1) | 通过原子判断与多路径决策进行情绪分类。 | — |
| **[NumericJev: Jev-like LLM Numerical Decoding with Multiway Decision Trees](https://arxiv.org/abs/2609.28587)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.28587v1) | 通过多路候选树逐步细化数值答案。 | [GitHub](https://github.com/Bring-AI/JevNext) ![Star](https://img.shields.io/github/stars/Bring-AI/JevNext.svg?style=social&label=Star) |
| **[Universal Fractal Natural Language Decision Map: Real-Time Edge Triage Across Heterogeneous Domains](https://arxiv.org/abs/2609.25498)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.25498v1) | 提出面向异构领域的非神经语义决策引擎与类型化接口。 | [GitHub](https://github.com/pCwOrM/werr) ![Star](https://img.shields.io/github/stars/pCwOrM/werr.svg?style=social&label=Star) |
| **[Evaluating Decision Models for Text Annotation in Computational Social Science](https://arxiv.org/abs/2609.24574)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24574v1) | 计算社会科学文本标注任务中的决策模型比较。 | — |
| **[Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences](https://arxiv.org/abs/2609.24965)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24965v1) | 检验科学语义选择及其对后续结论的影响。 | [GitHub](https://github.com/bydeng01/scientific-decision-eval) ![Star](https://img.shields.io/github/stars/bydeng01/scientific-decision-eval.svg?style=social&label=Star) |

#### 检索与数据服务 (26)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Predicting What Answer Engines Cite: Open Decision Models, Rerankers and a Distilled 4B Student on Ten Engines under Controlled Retrieval](https://arxiv.org/abs/2610.38090)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38090v1) | 控制检索候选后，用决策模型与重排器预测答案引擎引用。 | — |
| **[Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG](https://arxiv.org/abs/2610.36915)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36915v1) | 利用决策模型区分检索知识来源发生冲突的原因。 | [GitHub](https://github.com/Parv17k/decision-models-conflict-typing) ![Star](https://img.shields.io/github/stars/Parv17k/decision-models-conflict-typing.svg?style=social&label=Star) |
| **[Decision Models as Judges for Hallucination Detection](https://arxiv.org/abs/2610.37229)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.37229v1) | 评测决策模型在幻觉判断、置信估计与模型级联中的作用。 | — |
| **[Retriever-Free Retrieval: Navigating Documents with Decision Models](https://arxiv.org/abs/2610.35868)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35868v1) | 利用决策模型判断在检索过程中遍历文档分支。 | — |
| **[Can System-1-Style Decision Models Replace Dedicated Rerankers in RAG? A Systems Evaluation](https://arxiv.org/abs/2610.34816)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.34816v1) | 从系统层面比较 System One 模型与专用 RAG 重排器。 | — |
| **[Entity Matching using Decision Models](https://arxiv.org/abs/2610.34626)** | arXiv | [2026-10-25](https://arxiv.org/abs/2610.34626v1) | 利用直接概率决策进行实体匹配。 | [GitHub](https://github.com/wbsg-uni-mannheim/decision-models-4-entity-matching) ![Star](https://img.shields.io/github/stars/wbsg-uni-mannheim/decision-models-4-entity-matching.svg?style=social&label=Star) |
| **[System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32318v1) | 比较决策模型与专用重排器的任务质量和成本。 | [GitHub](https://github.com/KanishkaGD/decision-rerank) ![Star](https://img.shields.io/github/stars/KanishkaGD/decision-rerank.svg?style=social&label=Star) |
| **[Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG](https://arxiv.org/abs/2610.28957)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28957v1) | 比较长文档检索中的证据保留、答案质量与复用成本。 | — |
| **[Multimodal Reranking Is a System One Decision](https://arxiv.org/abs/2610.28435)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28435v1) | 将多模态重排表述为 System One 候选决策。 | [GitHub](https://github.com/Ryenhails/rerank-as-decision) ![Star](https://img.shields.io/github/stars/Ryenhails/rerank-as-decision.svg?style=social&label=Star) |
| **[Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking](https://arxiv.org/abs/2610.23346)** | arXiv | [2026-10-16](https://arxiv.org/abs/2610.23346v1) | 面向巴西葡萄牙语检索的相关性判断与重排。 | — |
| **[SAG2: Embedding-Free Multi-Hop Retrieval with BM25 and Decision Models](https://arxiv.org/abs/2610.22588)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.22588v1) | 结合 BM25 与 Jev 证据判断进行无嵌入多跳检索。 | [GitHub](https://github.com/Zleap-AI/SAG-Benchmark) ![Star](https://img.shields.io/github/stars/Zleap-AI/SAG-Benchmark.svg?style=social&label=Star) |
| **[Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents](https://arxiv.org/abs/2610.20927)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20927v1) | 用 Jev 清理 Agent 上下文压缩摘要中缺乏来源的条目。 | [GitHub](https://github.com/GuanghuiMin/sjc) ![Star](https://img.shields.io/github/stars/GuanghuiMin/sjc.svg?style=social&label=Star) |
| **[JevGPT: Thinking Fast and Slow in Autonomous Research](https://arxiv.org/abs/2610.18272)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18272v1) | 在自主研究工作流中结合决策模型判断与审慎推理。 | — |
| **[Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments](https://arxiv.org/abs/2610.18497)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18497v1) | 研究参考信息与推导要求对工具参数核验的影响。 | [GitHub](https://github.com/SarielMa/DeRef_release) ![Star](https://img.shields.io/github/stars/SarielMa/DeRef_release.svg?style=social&label=Star) |
| **[Cheap, Consistent, Calibrated, but Biased? Typed Decision Models as Judges](https://arxiv.org/abs/2610.18122)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18122v1) | 比较类型化评审的偏差、一致性、校准和成本。 | [GitHub](https://github.com/fabian-lu/TDM_as_a_Judge) ![Star](https://img.shields.io/github/stars/fabian-lu/TDM_as_a_Judge.svg?style=social&label=Star) |
| **[Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate](https://arxiv.org/abs/2610.15710)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15710v1) | 通过预注册实验评测 Jev 对记忆更新与失效条件的判断。 | — |
| **[When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries](https://arxiv.org/abs/2610.08089)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08089v1) | 形式化基于决策模型概率的语义查询成本质量优化。 | — |
| **[CLM-as-a-Judge: Evaluating an Open Contrastive Decision Model on Public Judge Benchmarks](https://arxiv.org/abs/2610.07177)** | arXiv | [2026-10-05](https://arxiv.org/abs/2610.07177v1) | 在带参考标签的评审任务上评测对比式决策模型。 | — |
| **[SearchJev: A Calibrated System-1 Model for Search Agents](https://arxiv.org/abs/2610.05107)** | arXiv | [2026-10-04](https://arxiv.org/abs/2610.05107v1) | 为研究 Agent 提供校准的相关性与搜索动作判断。 | [GitHub](https://github.com/EvoScientist/SearchJev) ![Star](https://img.shields.io/github/stars/EvoScientist/SearchJev.svg?style=social&label=Star) |
| **[Prune First, Decide Fast: Scalable Semantic Query Processing with JEVDB](https://arxiv.org/abs/2610.02046)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02046v1) | 通过语义判断前的候选剪枝组织 SQL 查询处理。 | — |
| **[Jev-as-a-Judge for RAG Claim Verification: Confidence-Gated Cascading Between a Non-Generative Verifier and a Frontier LLM](https://arxiv.org/abs/2610.20634)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.20634v1) | 通过基于置信度的升级策略组合 Jev 与语言模型核验器。 | — |
| **[When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34227v1) | 预注册比较原始轮次选择与抽取式 Agent 记忆。 | — |
| **[Mnemon: Raw Records, Fast Judgments, Slow Thoughts](https://arxiv.org/abs/2609.36059)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.36059v1) | 结合原始记录记忆、Jev 判断与语言模型检索规划。 | — |
| **[Decide, Don’t Generate: Grounded Information Extraction with Typed Decisions, and What It Costs in Quality](https://raw.githubusercontent.com/gabazureus/jevextract/b13a30a4741e75b7c24e65bc8f6b81afee2d2314/paper/main.pdf)** | Technical Report | [2026-09-25](https://github.com/gabazureus/jevextract/commit/7d3b4b50014c188c1e8d322302fccbf77aea84ec) | 将有来源依据的信息抽取表述为候选选择。 | [GitHub](https://github.com/gabazureus/jevextract) ![Star](https://img.shields.io/github/stars/gabazureus/jevextract.svg?style=social&label=Star) |
| **[Decision Models vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places](https://arxiv.org/abs/2609.29769)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29769v1) | 比较决策模型与生成式语言模型的序数量表评审。 | — |
| **[JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550)** | arXiv | [2026-09-22](https://arxiv.org/abs/2609.26550v1) | 利用置信阈值在 Jev 与回退评审器之间分配判断任务。 | — |

#### 推荐与个性化 (5)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[JevRec: Linguistic Encoding with Jev-like Decision Modeling for LLM-based Generative Recommendation](https://arxiv.org/abs/2610.36937)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36937v1) | 在生成式推荐中用 Jev 启发的独立决策头预测标识符长度。 | — |
| **[Decision4Rec: A Jev-Inspired Framework of Decision Models on Knowledge and Active Graphs for Multi-Agent Recommender Systems](https://arxiv.org/abs/2610.26035)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26035v1) | 将图推荐、残差排序与类型化语义选择结合。 | [GitHub](https://github.com/marcopoli/decision4rec) ![Star](https://img.shields.io/github/stars/marcopoli/decision4rec.svg?style=social&label=Star) |
| **[A Cue's Hidden Price: Auditing Seller Influence on AI Shoppers](https://arxiv.org/abs/2610.25843)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25843v1) | 分析商家提供的线索对 AI 购物决策的影响。 | [GitHub](https://github.com/Flexxbo/price-equivalent-auditing) ![Star](https://img.shields.io/github/stars/Flexxbo/price-equivalent-auditing.svg?style=social&label=Star) |
| **[Decision-Oriented Recommendation Reranking: An Empirical Study of Its Promise and Limitations](https://arxiv.org/abs/2609.40241)** | arXiv | [2026-09-30](https://arxiv.org/abs/2609.40241v1) | 在控制候选构造与读出方式的条件下研究推荐重排。 | — |
| **[Whom Do AI Agents Serve? Role-Induced Sponsorship Bias in Decision Models and Generative LLMs](https://arxiv.org/abs/2609.17989)** | arXiv | [2026-09-16](https://arxiv.org/abs/2609.17989v1) | 研究购物决策中的赞助偏差与委托方角色效应。 | — |

#### Agent 与工具决策 (25)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[OneCodeReviewBench: Typed Decisions for Code Review and Search](https://arxiv.org/abs/2610.33389)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33389v1) | 面向多编程语言代码审查和搜索的类型化决策基准。 | — |
| **[SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models](https://arxiv.org/abs/2610.26793)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.26793v1) | 在慢速模型推理过程中持续监测并按规则接管。 | — |
| **[Claim Laundering: When Agent Decision Models Trust Records Over Reality](https://arxiv.org/abs/2610.25947)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25947v1) | 研究以误导性执行记录为通道的 Agent 决策攻击。 | — |
| **[NIOCIS: Typed-Decision Next-Hop Routing with Node-Conditioned Option Spaces for Tool-Use Agents](https://arxiv.org/abs/2610.25985)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25985v1) | 在节点条件化动作图上进行下一步工具路由。 | [GitHub](https://github.com/geilihan/niocis) ![Star](https://img.shields.io/github/stars/geilihan/niocis.svg?style=social&label=Star) |
| **[What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](https://arxiv.org/abs/2610.24929)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.24929v1) | 通过状态更新和干扰控制分析单次前向决策的局限。 | — |
| **[P(Yes): 15× Improvements via Test-Time Scaling of Decision Models](https://arxiv.org/abs/2610.25474)** | arXiv | [2026-10-18](https://arxiv.org/abs/2610.25474v1) | 将决策概率用于候选评分与测试时搜索。 | [GitHub](https://github.com/tear-labs/pyes-search) ![Star](https://img.shields.io/github/stars/tear-labs/pyes-search.svg?style=social&label=Star) |
| **[Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success](https://arxiv.org/abs/2610.24649)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24649v1) | 研究决策控制器对 Agent 成功率和总成本的影响。 | [GitHub](https://github.com/namanvats/decision-model-controllers) ![Star](https://img.shields.io/github/stars/namanvats/decision-model-controllers.svg?style=social&label=Star) |
| **[Jarvis: Coordination Deserves a Brain of Its Own in Agentic Interactive Models](https://arxiv.org/abs/2610.23804)** | arXiv | [2026-10-16](https://arxiv.org/abs/2610.23804v1) | 在交互音频与视觉系统中对运行中的任务进行类型化协调。 | [GitHub](https://github.com/JensenYX/Jarvis) ![Star](https://img.shields.io/github/stars/JensenYX/Jarvis.svg?style=social&label=Star) |
| **[Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21411v1) | 在多 Agent 工作流中分离有限协调决策与语言生成。 | — |
| **[JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21412v1) | 比较决策模型在 Agent 替换、辅助、守卫和级联中的作用。 | [GitHub](https://github.com/JevAgentHarness/JevAgentHarness) ![Star](https://img.shields.io/github/stars/JevAgentHarness/JevAgentHarness.svg?style=social&label=Star) |
| **[The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock](https://arxiv.org/abs/2610.20665)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20665v1) | 在持续运行环境的时限约束下评测和训练 Agent。 | — |
| **[JevCoder: When Does Decision Delegation Pay Off in Code Repair?](https://arxiv.org/abs/2610.19596)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19596v1) | 研究代码修复工作流中的 Jev 决策委托机制。 | — |
| **[Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops](https://arxiv.org/abs/2610.18579)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18579v1) | 配对事实识别与行动选择问题，定位 Agent 决策错误。 | — |
| **[BLADE: Auditing Information Use for Failure Attribution in LLM Multi-Agent Systems](https://arxiv.org/abs/2610.18780)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18780v1) | 利用 Jev 审计信息使用并定位多 Agent 轨迹中的错误。 | [GitHub](https://github.com/GXG-CS/BLADE) ![Star](https://img.shields.io/github/stars/GXG-CS/BLADE.svg?style=social&label=Star) |
| **[When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows](https://arxiv.org/abs/2610.13092)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.13092v1) | 研究局部决策时延与 Agent 端到端任务表现之间的关系。 | — |
| **[Token-Efficient Multi-Agent Collaboration via System One-Guided Computational Division of Labor](https://arxiv.org/abs/2610.08155)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08155v1) | 在多 Agent 协作中由 System One 负责协调与证据读取。 | — |
| **[Fast Models, Slow Evidence: A Paired and Self-Audited Evaluation of System-1 Decision Models for LLM Agent Harnesses](https://arxiv.org/abs/2610.02267)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02267v1) | 通过配对比较与自审计评测 Agent 框架中的决策模型。 | [GitHub](https://github.com/David-DL-Space/sys1-eval) ![Star](https://img.shields.io/github/stars/David-DL-Space/sys1-eval.svg?style=social&label=Star) |
| **[JevSpawn: Adaptive Agentic Inference through Compositional Action Spaces](https://arxiv.org/abs/2610.00437)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00437v1) | 组合有限动作字段以支持自适应 Agent 推理。 | [GitHub](https://github.com/Hoyant-Su/JevSpawn) ![Star](https://img.shields.io/github/stars/Hoyant-Su/JevSpawn.svg?style=social&label=Star) |
| **[SeLMRoute: Probabilistic Semantic Evidence for Large Language Model Routing](https://arxiv.org/abs/2609.34736)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34736v1) | 利用语义概率特征与候选性能估计实现质量成本路由。 | [GitHub](https://github.com/Indigma-Innovations/SeLMRoute) ![Star](https://img.shields.io/github/stars/Indigma-Innovations/SeLMRoute.svg?style=social&label=Star) |
| **[You Only Edit Once: Incentivizing In-Context Capability of LLMs via Local Demonstration Refinement](https://arxiv.org/abs/2609.33609)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33609v1) | 依据下游任务反馈学习局部示例保留、删除与替换。 | — |
| **[ScopeAct: Scoping Decision Models for Reliable Multi-Step Execution in Mobile GUI Agents](https://arxiv.org/abs/2609.30186)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.30186v1) | 研究移动界面的多步操作中适合由决策模型处理的任务范围。 | — |
| **[Harness Tokenomics: A Router for the Enterprise Agentic Control Plane](https://arxiv.org/abs/2609.28919)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.28919v1) | 在考虑缓存的企业编码工作流边界进行 Jev 路由。 | — |
| **[JEV-Star: Fast, Low-Cost StarCraft II Control with Language-Model Planning](https://arxiv.org/abs/2609.27331)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27331v1) | 结合 Jev 动作选择与语言模型规划进行星际争霸控制。 | [GitHub](https://github.com/sc2musa/Jev_Star) ![Star](https://img.shields.io/github/stars/sc2musa/Jev_Star.svg?style=social&label=Star) |
| **[Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents](https://arxiv.org/abs/2609.23986)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.23986v1) | 利用 System One 决策控制 Agent 工作流中的记忆操作。 | [GitHub](https://github.com/libingzheren/Jev-Mem) ![Star](https://img.shields.io/github/stars/libingzheren/Jev-Mem.svg?style=social&label=Star) |
| **[Redundant or Necessary? A Benchmark for Detecting Redundant Steps in Agent Trajectories](https://arxiv.org/abs/2605.29893)** | arXiv | [2026-05-28](https://arxiv.org/abs/2605.29893v1) | 比较 Jev 与 LLM 检测 Agent 轨迹中的冗余步骤。 | — |

#### 多模态感知与具身决策 (17)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Learning to Formalize: Bridging Open-Ended Workloads and Fast Decision Models](https://arxiv.org/abs/2610.36595)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36595v1) | 学习将开放任务转换为类型化决策模型可执行的形式。 | — |
| **[JevVLA: Jev-Inspired Energy-Based Adaptation for Vision-Language-Action Policies](https://arxiv.org/abs/2610.35010)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35010v1) | 通过条件能量评分适配离散与连续 VLA 动作。 | [GitHub](https://github.com/ZJU4EmbodiedAI/JevVLA) ![Star](https://img.shields.io/github/stars/ZJU4EmbodiedAI/JevVLA.svg?style=social&label=Star) |
| **[Seeing the Options: What Should a Visual Candidate See?](https://arxiv.org/abs/2610.33702)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33702v1) | 研究候选项在计算决策分数时应关注哪些视觉信息。 | — |
| **[RoboJev: An Open Vision-Language Judge for Robot Success Detection](https://arxiv.org/abs/2610.33718)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33718v1) | 利用视觉语言判断检测机器人任务完成情况。 | [GitHub](https://github.com/josefchen/robojev) ![Star](https://img.shields.io/github/stars/josefchen/robojev.svg?style=social&label=Star) |
| **[EditJev: System One Routing for Image Editing Models](https://arxiv.org/abs/2610.32635)** | arXiv | [2026-10-23](https://arxiv.org/abs/2610.32635v1) | 利用 System One 决策在图像编辑模型之间路由。 | — |
| **[CovNav: Conformal Prediction-Guided Adaptive Inference for Object Goal Navigation](https://arxiv.org/abs/2610.27677)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.27677v1) | 利用保形不确定性在导航任务的空间模型与推理模型之间分配判断。 | — |
| **[UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models](https://arxiv.org/abs/2610.25784)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.25784v1) | 研究三模态决策模型中的准确率监督与概率校准。 | [GitHub](https://github.com/wjnwjnwj/UniJev) ![Star](https://img.shields.io/github/stars/wjnwjnwj/UniJev.svg?style=social&label=Star) |
| **[Qwen-Audio-Jev: A Unified Interface for Audio Decisions](https://arxiv.org/abs/2610.21614)** | arXiv | [2026-10-15](https://arxiv.org/abs/2610.21614v1) | 统一音频条件下的类型化概率决策接口。 | — |
| **[Audio System One Model: Typed Probabilistic Perception of Emotion in Speech](https://arxiv.org/abs/2610.22401)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.22401v1) | 对语音情绪执行运行时选择、评分与布尔概率判断。 | — |
| **[VideoJev: System One Model for Video Understanding and Interaction](https://arxiv.org/abs/2610.18615)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18615v1) | 通过候选投影与任务对应的事件归一化进行视频决策。 | [GitHub](https://github.com/MCG-NJU/VideoJev) ![Star](https://img.shields.io/github/stars/MCG-NJU/VideoJev.svg?style=social&label=Star) |
| **[Proactive Physical AI through Continuous Observation and Timely Intervention](https://arxiv.org/abs/2610.16967)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16967v1) | 由 StreamingJev 判断物理 Agent 是否需要及时干预。 | — |
| **[Embodied Skill Bench: Benchmarking How Well Agents with Embodied Skills Perform on Physical Tasks](https://arxiv.org/abs/2610.16238)** | arXiv | [2026-10-12](https://arxiv.org/abs/2610.16238v1) | 将 Jev 运动方向与夹爪决策作为具身技能进行评测。 | [GitHub](https://github.com/HanZhi306/EmbodiedSkill-Bench) ![Star](https://img.shields.io/github/stars/HanZhi306/EmbodiedSkill-Bench.svg?style=social&label=Star) |
| **[Visual Jev Rewards: Reference-Bound Verification for Multi-Subject Image Generation](https://arxiv.org/abs/2610.09328)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.09328v1) | 将有参考图约束的视觉判断转化为多主体图像生成奖励。 | — |
| **[Decision Readouts for Text-Mediated Video Anomaly Detection: An Exploratory Evaluation of Jev and Qwen](https://arxiv.org/abs/2609.34180)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34180v1) | 基于视频摘要和字幕比较 Jev 与其他异常判断读出。 | — |
| **[NavJev: Efficient Vision-Language Navigation via Action-Centric Visual Compression and Discriminative Action-Semantic Memory](https://arxiv.org/abs/2609.34969)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34969v1) | 结合视觉压缩和动作语义记忆支持 Jev 导航。 | — |
| **[RoboICL: Embodied In-Context Learning with GPT-6 Astra](https://arxiv.org/abs/2609.34261)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34261v1) | 在具身上下文学习系统中用 Jev 门控动作复用。 | [GitHub](https://github.com/Mosi-AI/RoboICL) ![Star](https://img.shields.io/github/stars/Mosi-AI/RoboICL.svg?style=social&label=Star) |
| **[JEVQA - Video Quality from Metadata, Bitstream, and Pixel Features with a General-Purpose Decision Model](https://arxiv.org/abs/2609.24395)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24395v1) | 从元数据、码流和像素特征判断视频质量。 | — |

#### 医学与临床决策 (16)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Radiology Guideline-derived Decision Graph for Efficient Clinical Decision Support](https://arxiv.org/abs/2610.40327)** | arXiv | [2026-10-29](https://arxiv.org/abs/2610.40327v1) | 结合局部 System One 判断与确定性临床指南图遍历。 | — |
| **[Decision and System One models in rheumatology: accuracy and calibration on specialty-training examination questions and diagnostic case vignettes](https://arxiv.org/abs/2610.40318)** | arXiv | [2026-10-29](https://arxiv.org/abs/2610.40318v1) | 在风湿病专科试题与诊断病例中比较准确率和校准。 | — |
| **[Benchmarking decision models against generative large language models on medical multiple-choice questions](https://arxiv.org/abs/2610.38448)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38448v1) | 在相同 MedQA 题目上比较决策模型与生成式模型。 | — |
| **[MedJev: Evaluating Zero-Shot System-One Decision Making in Medicine](https://arxiv.org/abs/2610.36006)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.36006v1) | 评测 System One 模型在医疗任务中的零样本决策能力。 | [GitHub](https://github.com/Simonlee711/MedJev) ![Star](https://img.shields.io/github/stars/Simonlee711/MedJev.svg?style=social&label=Star) |
| **[Can JEV Support Clinical Trial Criteria Assessment?](https://arxiv.org/abs/2610.35721)** | arXiv | [2026-10-26](https://arxiv.org/abs/2610.35721v1) | 利用 Jev 原生概率评估临床试验纳入标准。 | — |
| **[The Value of System 1 Models in Medicine](https://arxiv.org/abs/2610.31315)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.31315v1) | 分离医疗知识、文本理解、临床判断与成像任务。 | — |
| **[RetiJev: Fast and Source-Grounded Ophthalmic Decision Models](https://arxiv.org/abs/2610.30947)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.30947v1) | 面向眼科任务的有来源依据的直接候选评分。 | [GitHub](https://github.com/Awenbocc/RetiJev) ![Star](https://img.shields.io/github/stars/Awenbocc/RetiJev.svg?style=social&label=Star) |
| **[Decision language models as affordable and rapid alternatives to LLM judges of clinical generative AI](https://arxiv.org/abs/2610.28826)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28826v1) | 比较不同临床生成任务及参考标准下的评审模型。 | — |
| **[A general-purpose System One decision model for clinical records](https://arxiv.org/abs/2610.27099)** | arXiv | [2026-10-19](https://arxiv.org/abs/2610.27099v1) | 利用临床记录阅读和外部评测检验试验筛查决策。 | — |
| **[Native Probability Outputs for Clinical Triage: An Evaluation of Calibration and Decision Accuracy](https://arxiv.org/abs/2610.24692)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24692v1) | 比较临床分诊原生概率的校准与动作准确率。 | — |
| **[How Reliable Are System-One Decisions in Medicine? A Comparative Study of Jev, Jev-like Models, and LLMs](https://arxiv.org/abs/2610.18529)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18529v1) | 比较 Jev、开放决策模型及医疗语言模型的可靠性。 | — |
| **[Can Multimodal Decision Models Classify Breast Ultrasound Images? Benchmarking CLEF and CLEF-Flash Across Prompts and Datasets](https://arxiv.org/abs/2610.13675)** | arXiv | [2026-10-09](https://arxiv.org/abs/2610.13675v1) | 在不同提示与数据集上评测乳腺超声 CLEF 决策。 | — |
| **[OmniMed-Jev: Calibrating LVLM Confidence for Trustworthy Medical Multimodal Decisions via System One](https://arxiv.org/abs/2610.00381)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00381v1) | 面向医学多模态任务的运行时类型化候选与概率输出。 | [GitHub](https://github.com/lytang63/OmniMed-Jev) ![Star](https://img.shields.io/github/stars/lytang63/OmniMed-Jev.svg?style=social&label=Star) |
| **[Jev Matches 7B Language Models for Speech-Neuroprosthesis Rescoring](https://arxiv.org/abs/2609.33538)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33538v1) | 利用 Jev 对语音神经假体的候选转录进行重评分。 | [GitHub](https://github.com/gabrycina/how-much-language-model) ![Star](https://img.shields.io/github/stars/gabrycina/how-much-language-model.svg?style=social&label=Star) |
| **[Jev in Medicine: A Benchmark Evaluation](https://arxiv.org/abs/2609.34024)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.34024v1) | 在医学选择题上对 Jev 进行基准评测。 | — |
| **[Can Jev Judge Radiology Reports? Evaluating a System One Model for Clinical Factuality](https://arxiv.org/abs/2609.27607)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27607v1) | 利用参考报告评估放射学描述的临床事实一致性。 | — |

#### 法律与合规决策 (5)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority](https://arxiv.org/abs/2610.29961)** | arXiv | [2026-10-21](https://arxiv.org/abs/2610.29961v1) | 在相关法律依据保留或缺失时比较承诺与拒答。 | — |
| **[DKnown-Jev: Fine-Tuning and Evaluation of a JEV-Style Model for Tasks Involving Normative Knowledge](https://arxiv.org/abs/2610.24358)** | arXiv | [2026-10-17](https://arxiv.org/abs/2610.24358v1) | 将 Jev 风格模型适配到需要规范性知识的判断任务。 | — |
| **[Law as a Verifiable Domain: Using Real-World Judicial Outcomes to Evaluate AI Legal Reasoning](https://www.legalforecastbench.org/paper/)** | Technical Report | [2026-10-13](https://www.legalforecastbench.org/paper/) | 以司法裁判作为参照评估法律推理，并考察 Jev 对文档摘要的判断。 | [GitHub](https://github.com/johnhughes3/LegalForecastBench) ![Star](https://img.shields.io/github/stars/johnhughes3/LegalForecastBench.svg?style=social&label=Star) |
| **[Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding](https://arxiv.org/abs/2609.27678)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27678v1) | 通过量表评分与最终决策评测法律文档理解。 | [GitHub](https://github.com/ZF-Utokyo/Jev-Benchmark) ![Star](https://img.shields.io/github/stars/ZF-Utokyo/Jev-Benchmark.svg?style=social&label=Star) |
| **[Jev versus Generative LLMs for Annotating Judicial Decisions: Quality, Time, and Cost of Structured Outputs for 120 Judgments from the São Paulo Court of Justice](https://raw.githubusercontent.com/lab-dados/jev-anotacao-sentencas/fe10f3347ed7220d11321aab94f9206fdc21eddf/docs/relatorio.pdf)** | Technical Report | [2026-09-16](https://github.com/lab-dados/jev-anotacao-sentencas/commit/fe10f3347ed7220d11321aab94f9206fdc21eddf) | 评测类型化决策模型对巴西裁判文书的结构化标注。 | [GitHub](https://github.com/lab-dados/jev-anotacao-sentencas) ![Star](https://img.shields.io/github/stars/lab-dados/jev-anotacao-sentencas.svg?style=social&label=Star) |

#### 金融与经济决策 (2)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[A Thermometer, Not an Analyst: Lawful Uses of a Text Judge in a Live Trading Lab](https://alexvidovich.com/papers/text-judge)** | Technical Report | [2026-10-09](https://alexvidovich.com/papers/text-judge) | 讨论文本评审在实时交易实验中的用途与操作边界。 | — |
| **[Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge](https://arxiv.org/abs/2610.08675)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.08675v1) | 通过数值相同但来源错配的引用检验金融证据判断。 | — |

#### 安全筛查与授权 (24)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[ReDence: A Hybrid Agentic and System One Model Framework for Rapid, Evidence-Grounded Detection of Social Engineering Scams](https://arxiv.org/abs/2610.30963)** | arXiv | [2026-10-22](https://arxiv.org/abs/2610.30963v1) | 结合 Agent 取证与决策模型检测社会工程骗局。 | — |
| **[From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection](https://arxiv.org/abs/2610.20907)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.20907v1) | 结合校准和升级策略评测提示注入检测。 | — |
| **[Diagnose Before You Refine: Multi-Dimensional Judge Feedback for Query-Efficient Jailbreak Attacks](https://arxiv.org/abs/2610.19971)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19971v1) | 用 Jev 概率反馈指导有限查询预算下的越狱优化。 | — |
| **[SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models](https://arxiv.org/abs/2610.17727)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.17727v1) | 利用蕴含判断与固定复核阈值筛查恶意 Agent 技能。 | — |
| **[Jev-Guard: Fast Routing and Auditing Agent Actions over Editable Policy Trees](https://arxiv.org/abs/2610.18326)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18326v1) | 在可编辑策略树上进行 Agent 动作审计与路由。 | — |
| **[Same Attack, Different Judge: A First Controlled Adversarial Comparison of Jev, LLM Judges, and Purpose-Built Safety Classifiers](https://arxiv.org/abs/2610.17820)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.17820v1) | 控制攻击条件，比较 Jev、生成式评审和安全分类器。 | — |
| **[Nudge the Judge: Uncovering Program Decision Hijacking in Real-World Jev Applications](https://arxiv.org/abs/2610.18612)** | arXiv | [2026-10-13](https://arxiv.org/abs/2610.18612v1) | 研究 Jev 应用中的程序决策劫持攻击。 | [GitHub](https://github.com/xiaoxiaohg8d/JevProbe-) ![Star](https://img.shields.io/github/stars/xiaoxiaohg8d/JevProbe-.svg?style=social&label=Star) |
| **[Poisoned into Action: Context Attacks on Typed Decision Workflows](https://arxiv.org/abs/2610.15537)** | arXiv | [2026-10-11](https://arxiv.org/abs/2610.15537v1) | 研究检索证据污染对 Agent 持久状态与类型化决策的影响。 | [GitHub](https://github.com/WuXixiong/jev-poisoning-bench) ![Star](https://img.shields.io/github/stars/WuXixiong/jev-poisoning-bench.svg?style=social&label=Star) |
| **[One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails](https://arxiv.org/abs/2610.12292)** | arXiv | [2026-10-08](https://arxiv.org/abs/2610.12292v1) | 通过候选名称通道攻击决策模型安全守卫。 | [GitHub](https://github.com/ArminAzizi98/option-channel-attack) ![Star](https://img.shields.io/github/stars/ArminAzizi98/option-channel-attack.svg?style=social&label=Star) |
| **[Probabilistic Sensing, Deterministic Authority: Admitting Model-Produced Observations into Sufficiency-Checked Governance Contracts](https://arxiv.org/abs/2610.10978)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10978v1) | 将 Jev 概率观察接入确定性授权与充分性检查。 | — |
| **[Benchmarking System One Models in Online Moderation](https://arxiv.org/abs/2610.07953)** | arXiv | [2026-10-06](https://arxiv.org/abs/2610.07953v1) | 比较在线内容审核中的准确率、时延与自动化比例。 | — |
| **[Hidden Risks of Jev: An Empirical Study of Security, Privacy, and Dual Use](https://arxiv.org/abs/2610.04985)** | arXiv | [2026-10-04](https://arxiv.org/abs/2610.04985v1) | 研究应用操纵、训练供应链攻击与受限输出泄露。 | [GitHub](https://github.com/shihe98/Security_Privacy_Jev) ![Star](https://img.shields.io/github/stars/shihe98/Security_Privacy_Jev.svg?style=social&label=Star) |
| **[SecJev: Bringing Security Expertise to System One Decision Models](https://arxiv.org/abs/2610.03073)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03073v1) | 为 System One 决策模型注入网络安全领域能力。 | [GitHub](https://github.com/UESTC1010/SecJev) ![Star](https://img.shields.io/github/stars/UESTC1010/SecJev.svg?style=social&label=Star) |
| **[To Jev or Not? Evaluating the Accuracy and Efficiency of Structured Decision Models for Hate-Speech Moderation](https://arxiv.org/abs/2610.03324)** | arXiv | [2026-10-02](https://arxiv.org/abs/2610.03324v1) | 比较结构化决策模型在仇恨言论审核中的质量与效率。 | — |
| **[Jev-IDS: System One Models for Network Intrusion Detection](https://arxiv.org/abs/2610.01079)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.01079v1) | 在标签不足条件下评测 Jev 网络入侵检测。 | — |
| **[A First Glance at Jev for Network Traffic Classification: Accuracy, Processing Time, and Cost](https://arxiv.org/abs/2610.00376)** | arXiv | [2026-09-30](https://arxiv.org/abs/2610.00376v1) | 利用前若干数据包特征进行 Jev 网络流量分类。 | — |
| **[JEV as a Judge for Agent Trace Security: An Empirical Comparison with Generative LLM Judges](https://arxiv.org/abs/2609.34862)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34862v1) | 对 Agent 执行轨迹进行回顾性安全判断。 | — |
| **[JevVibe: Efficient Classification-Guided Secure Code Generation](https://arxiv.org/abs/2609.34963)** | arXiv | [2026-09-28](https://arxiv.org/abs/2609.34963v1) | 用 Jev 漏洞分类判断指导安全代码生成。 | — |
| **[Evaluating System One Models for Agent Security Decisions: Reliability, Calibration, and Selective Automation](https://arxiv.org/abs/2609.33401)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33401v1) | 分别评测安全检测、概率校准和选择性自动化。 | — |
| **[JevAdvBench: A Benchmark and Black-Box Attacks for Reinforcement Learning for Calibrated Decisions Models](https://arxiv.org/abs/2609.31142)** | arXiv | [2026-09-25](https://arxiv.org/abs/2609.31142v1) | 面向决策模型的基准与保持事实不变的黑盒攻击。 | — |
| **[Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures](https://arxiv.org/abs/2609.29429)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.29429v1) | 利用类型化决策零样本检测多种对齐失败。 | [GitHub](https://github.com/sumleo/RLCDAlignBench) ![Star](https://img.shields.io/github/stars/sumleo/RLCDAlignBench.svg?style=social&label=Star) |
| **[Auditing System-1 Models on Biosecurity-Relevant Benchmarks: Calibration, Selective Prediction, and Permutation Instability in a Non-Generative Model](https://arxiv.org/abs/2609.30454)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.30454v1) | 在生物安全相关任务中检验选择性预测与选项排列。 | — |
| **[Calibrated Decision Models for Autonomous Penetration-Testing Harnesses: JEV and Laya as System One Decision Layers for LLM-Driven Pentest Agents](https://arxiv.org/abs/2609.28940)** | arXiv | [2026-09-24](https://arxiv.org/abs/2609.28940v1) | 将类型化核验、剪枝与严重性判断接入自主渗透测试流程。 | — |
| **[Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model](https://arxiv.org/abs/2609.23959)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.23959v1) | 在诈骗电话筛查中评测单次前向的开放决策模型。 | — |

#### 通信控制与边缘服务 (5)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[SatOps-Decision: Low-Latency Discriminative Decisions for Onboard Satellite Communication Operations](https://arxiv.org/abs/2610.38697)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38697v1) | 在卫星通信操作中评测低时延判别式决策。 | — |
| **[System One Models for Wireless Decision-Making:Applications and Performance Evaluation](https://arxiv.org/abs/2610.04345)** | arXiv | [2026-10-03](https://arxiv.org/abs/2610.04345v1) | 在无线控制与资源分配中评测 System One 决策模型。 | — |
| **[Type-Safe Decision Frameworks for Agentic 5G Control: A Theory-Driven Testbed Characterization of Where They Can Be Applied](https://arxiv.org/abs/2609.33689)** | arXiv | [2026-09-27](https://arxiv.org/abs/2609.33689v1) | 在 5G 测试床中比较托管、开放与改造式决策接口。 | — |
| **[Replacing Large Language Models with Jev Decision Models for Low-Latency Edge Service Orchestration](https://arxiv.org/abs/2609.22753)** | arXiv | [2026-09-19](https://arxiv.org/abs/2609.22753v1) | 在统一调度逻辑下研究边缘服务编排中的类型化意图解释。 | [GitHub](https://github.com/OniReimu/Edge-Computing-JEV) ![Star](https://img.shields.io/github/stars/OniReimu/Edge-Computing-JEV.svg?style=social&label=Star) |
| **[Intent Interpretation at RIC Timescales: Jev Decision Models versus Large Language Models in 6G Open RAN](https://arxiv.org/abs/2609.23136)** | arXiv | [2026-09-19](https://arxiv.org/abs/2609.23136v1) | 面向 Open RAN 控制时限的意图解释与策略字段决策。 | [GitHub](https://github.com/OniReimu/6G-JEV) ![Star](https://img.shields.io/github/stars/OniReimu/6G-JEV.svg?style=social&label=Star) |

#### 工业监测与证据获取 (6)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Lev-3B: A Data Recipe for Compact Probabilistic Log Decision Models](https://arxiv.org/abs/2610.38915)** | arXiv | [2026-10-28](https://arxiv.org/abs/2610.38915v1) | 研究紧凑型日志概率决策模型的数据配方。 | — |
| **[AgriJev: Efficient Agricultural Candidate Scoring with Multi-Scale Adapted Models](https://arxiv.org/abs/2610.19478)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.19478v1) | 面向农业任务适配多尺度候选评分模型。 | — |
| **[Where Can a Decision Model Diagnose HVAC Faults? Reasoning Demand, Physical Representation, and Robustness Under Shift](https://arxiv.org/abs/2610.09937)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.09937v1) | 在推理需求、物理表示和分布变化下评测空调故障诊断。 | — |
| **[JevForest: Path Voting for Budgeted Feature Acquisition](https://arxiv.org/abs/2610.10615)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10615v1) | 通过树路径投票选择向 Jev 查询哪些语义特征。 | [GitHub](https://github.com/qzqdz/jevforest) ![Star](https://img.shields.io/github/stars/qzqdz/jevforest.svg?style=social&label=Star) |
| **[HydroJEV: A one-second, training-free screen for cyber-attack and fault attribution in water distribution networks](https://arxiv.org/abs/2610.02048)** | arXiv | [2026-10-01](https://arxiv.org/abs/2610.02048v1) | 利用 Jev 零样本筛查供水网络攻击与故障。 | — |
| **[Jev versus Large Language Models for Energy-Audit Recommendations: Accuracy, Calibration, and Cost](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7612779)** | SSRN | — | 在能效审计建议中比较 Jev、LLM 与楼宇级训练基线。 | — |

#### 社会模拟与行为测量 (9)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[PsyJev: Psychological Analysis via System-1 Judgment](https://arxiv.org/abs/2610.36689)** | arXiv | [2026-10-27](https://arxiv.org/abs/2610.36689v1) | 为心理分析任务直接预测答案分布。 | — |
| **[WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State](https://arxiv.org/abs/2610.28827)** | arXiv | [2026-10-20](https://arxiv.org/abs/2610.28827v1) | 用类型化层次规划与持久状态构建交互式三维世界。 | — |
| **[Towards Adaptive and Real-Survey-Aligned Simulated Urban Mobility Behaviour of Generative Agents](https://arxiv.org/abs/2610.22407)** | arXiv | [2026-10-14](https://arxiv.org/abs/2610.22407v1) | 根据真实出行调查比较 Jev 与生成式 Agent 的行为。 | — |
| **[Jevolution: A Framework for Studying Communication and Collective Dynamics in AI Agents](https://arxiv.org/abs/2610.14449)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14449v1) | 利用 Jev 控制 Agent 通信与集体动力学实验。 | [GitHub](https://github.com/utkarshg20-org/jevolution) ![Star](https://img.shields.io/github/stars/utkarshg20-org/jevolution.svg?style=social&label=Star) |
| **[Probable but Not Valid: A Psychometric Audit of Decision Models as Synthetic Survey Respondents](https://arxiv.org/abs/2610.14912)** | arXiv | [2026-10-10](https://arxiv.org/abs/2610.14912v1) | 审计决策模型作为合成调查受访者的心理测量有效性。 | — |
| **[Estimating Uncoded Crash Factors with Tabular Foundation and System One Models: Kumo Tabular and Jev](https://arxiv.org/abs/2610.10321)** | arXiv | [2026-10-07](https://arxiv.org/abs/2610.10321v1) | 结合表格模型、Jev 叙述判断与人工再校准估计事故因素。 | [GitHub](https://github.com/pozapas/kumo-jev-crash-records) ![Star](https://img.shields.io/github/stars/pozapas/kumo-jev-crash-records.svg?style=social&label=Star) |
| **[KITE: Scaling Jev Population Experiments with Sparse Flagship Calibration](https://arxiv.org/abs/2609.27535)** | arXiv | [2026-09-23](https://arxiv.org/abs/2609.27535v1) | 缓存 Jev 行为决策以扩展群体模拟。 | — |
| **[Calibrated Decisions at Scale: Converting Police Crash Narratives into Probabilistic Crash Variables with a System One Model (Jev)](https://arxiv.org/abs/2609.24052)** | arXiv | [2026-09-21](https://arxiv.org/abs/2609.24052v1) | 将事故叙述转换为布尔、类别与序数三类决策问题。 | — |
| **[Counting the Uncounted: Population-Level Surveillance of Documented Pregnancy and Fetal Harm in Police Crash Narratives with a System One Model (Jev)](https://arxiv.org/abs/2610.00213)** | arXiv | [2026-09-21](https://arxiv.org/abs/2610.00213v1) | 用类型化 Jev 问题抽取事故叙述中的妊娠与胎儿伤害证据。 | [GitHub](https://github.com/pozapas/pregnancy-crash-narratives) ![Star](https://img.shields.io/github/stars/pozapas/pregnancy-crash-narratives.svg?style=social&label=Star) |

------

### 📖其他综述与 Awesome 列表

#### 其他综述 (6)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Jev survey: structured decisions, agents, and embodied intelligence](https://github.com/ZJU-OmniAI/Awesome-Jev/blob/main/docs/report.md)** | Technical Report | [2026-10-29](https://github.com/ZJU-OmniAI/Awesome-Jev/commit/4af0af31a9634a66d7ec2e9ff9007e0954038f27) | 关注 Jev 在 Agent 和具身智能中的应用。 | [GitHub](https://github.com/ZJU-OmniAI/Awesome-Jev) ![Star](https://img.shields.io/github/stars/ZJU-OmniAI/Awesome-Jev.svg?style=social&label=Star) |
| **[System One Decision Models: A Survey of the Typed Decision Contract, Its Ecosystem and Its Evidence](https://pozapas.github.io/system-one-models-survey/)** | Manuscript | [2026-10-29](https://pozapas.github.io/system-one-models-survey/) | 关注决策模型的接口、模型结构、概率校准和可靠性评测。 | [GitHub](https://github.com/pozapas/system-one-models-survey) ![Star](https://img.shields.io/github/stars/pozapas/system-one-models-survey.svg?style=social&label=Star) |
| **[The Hitchhiker's Guide to System 1 Models: Fast Decision-Making Beyond LLMS](https://arxiv.org/abs/2610.33775)** | arXiv | [2026-10-24](https://arxiv.org/abs/2610.33775v1) | 关注 System 1 模型分类、训练方法及其与推理模型的配合。 | — |
| **[A Survey on Jev: Prior Research, Adaptation Costs, and Evidence of System One Models](https://evan-py-chen.github.io/jev-survey/)** | SIGKDD Explorations | [2026-10-13](https://github.com/evan-py-chen/jev-survey/commit/43ebfa45af2d83218cc8943723cbbf3ce8df0151) | 关注决策模型的技术来源，以及新模型、新任务和部署要求带来的适配成本。 | [GitHub](https://github.com/evan-py-chen/jev-survey) ![Star](https://img.shields.io/github/stars/evan-py-chen/jev-survey.svg?style=social&label=Star) |
| **[Open decision models: survey of 2026-09-27](https://huggingface.co/EryriLabs/Nev-2B-GGUF/blob/main/survey-2026-09-27.md)** | Technical Report | [2026-09-27](https://huggingface.co/EryriLabs/Nev-2B-GGUF/blob/main/survey-2026-09-27.md) | 关注本地决策模型的训练、校准和量化部署。 | [Huggingface](https://huggingface.co/EryriLabs/Nev-2B-GGUF) |
| **[Typed Decision Models: An Early Evidence Audit and Evaluation Checklist](https://arxiv.org/abs/2609.32160)** | arXiv | [2026-09-26](https://arxiv.org/abs/2609.32160v1) | 关注 Jev 的准确率、延迟、成本和概率校准评测。 | — |

#### 其他 Awesome 列表 (20)

| 标题 | 来源 | 时间 | 简介 | 代码 |
|:---|:---:|:---:|:---|:---|
| **[Awesome Jev Live](https://github.com/wh000wh000/awesome-jev-live)** | — | [2026-10-10](https://github.com/wh000wh000/awesome-jev-live/commit/963e5d7f293eb16fa289fe225366ef1a8c78e730) | 汇总 Jev 应用与工具，并标注各条目的核实情况。 | [GitHub](https://github.com/wh000wh000/awesome-jev-live) ![Star](https://img.shields.io/github/stars/wh000wh000/awesome-jev-live.svg?style=social&label=Star) |
| **[awesome-jev — Jev Decision Atlas](https://github.com/kydlikebtc/awesome-jev)** | — | [2026-09-22](https://github.com/kydlikebtc/awesome-jev/commit/076bb032ed40465e5b9fb88ab3f07deabd79628a) | 关注 Jev 的路由、筛选和核验等常见用法。 | [GitHub](https://github.com/kydlikebtc/awesome-jev) ![Star](https://img.shields.io/github/stars/kydlikebtc/awesome-jev.svg?style=social&label=Star) |
| **[Awesome JEV](https://github.com/BeatAPI/awesome-jev)** | — | [2026-09-20](https://github.com/BeatAPI/awesome-jev/commit/27d583cef7393202e31aaf2d14bf86de8f5aa5e1) | 关注按使用场景查找 Jev 项目，包括搜索、路由和上下文压缩。 | [GitHub](https://github.com/BeatAPI/awesome-jev) ![Star](https://img.shields.io/github/stars/BeatAPI/awesome-jev.svg?style=social&label=Star) |
| **[awesome-jev](https://github.com/Promethe-us/awesome-jev)** | — | [2026-09-20](https://github.com/Promethe-us/awesome-jev/commit/8cc490060fd296c8c1304e249befa14a020c7dc9) | 关注 Jev 在 Agent 中的路由、安全检查和记忆管理。 | [GitHub](https://github.com/Promethe-us/awesome-jev) ![Star](https://img.shields.io/github/stars/Promethe-us/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/heyjunpenn/awesome-jev)** | — | [2026-09-19](https://github.com/heyjunpenn/awesome-jev/commit/ac2165a82e5020923059c36fa26d6ac577c1865b) | 汇总 Jev 应用、Agent 工具和相关模型，逐项说明 Jev 的用途。 | [GitHub](https://github.com/heyjunpenn/awesome-jev) ![Star](https://img.shields.io/github/stars/heyjunpenn/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev use cases: TypeSafe AI Jev demos, repos, limits and examples](https://github.com/walidboulanouar/awesome-jev-use-cases)** | — | [2026-09-19](https://github.com/walidboulanouar/awesome-jev-use-cases/commit/4bd913cecd8b0bce1738e0040cdae68352b1381f) | 关注 Jev 应用演示、使用案例和模型限制。 | [GitHub](https://github.com/walidboulanouar/awesome-jev-use-cases) ![Star](https://img.shields.io/github/stars/walidboulanouar/awesome-jev-use-cases.svg?style=social&label=Star) |
| **[awesome-jev-tools](https://github.com/v-modal/awesome-jev-tools)** | — | [2026-09-19](https://github.com/v-modal/awesome-jev-tools/commit/824af38cf30ad504f9cdf9fd11d6fedc3465d153) | 关注 Jev 在实际业务中的分类、路由、评分和核验应用。 | [GitHub](https://github.com/v-modal/awesome-jev-tools) ![Star](https://img.shields.io/github/stars/v-modal/awesome-jev-tools.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/cobanov/awesome-jev)** | — | [2026-09-18](https://github.com/cobanov/awesome-jev/commit/c8c04572b13c2de76d79802849f8f021be10ef99) | 关注 Jev 的框架集成、上下文压缩和安全检查。 | [GitHub](https://github.com/cobanov/awesome-jev) ![Star](https://img.shields.io/github/stars/cobanov/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/Amal-David/awesome-jev)** | — | [2026-09-18](https://github.com/Amal-David/awesome-jev/commit/a990d53ee05b8b7f332befdb02057060c1ea223f) | 关注 Jev 应用演示、Agent skill 和浏览器自动化。 | [GitHub](https://github.com/Amal-David/awesome-jev) ![Star](https://img.shields.io/github/stars/Amal-David/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/AppitStudio/awesome-jev)** | — | [2026-09-18](https://github.com/AppitStudio/awesome-jev/commit/a30e64e72af8b91f608752962705ed5bfbcb42da) | 关注通过 Agent skill 查找 Jev 应用和上手示例。 | [GitHub](https://github.com/AppitStudio/awesome-jev) ![Star](https://img.shields.io/github/stars/AppitStudio/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/fatwang2/awesome-jev)** | — | [2026-09-18](https://github.com/fatwang2/awesome-jev/commit/ffe97c55b3980a6a73f3ead63091a71ab834c63d) | 汇总 Jev 应用，并使用 Jev 自动审核项目投稿。 | [GitHub](https://github.com/fatwang2/awesome-jev) ![Star](https://img.shields.io/github/stars/fatwang2/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/kraayenjon/awesome-jev)** | — | [2026-09-18](https://github.com/kraayenjon/awesome-jev/commit/885e9ee1635e182623a63a7ded924bdb19c53c89) | 关注 Jev 入门，介绍三类任务、API 用法和应用示例。 | [GitHub](https://github.com/kraayenjon/awesome-jev) ![Star](https://img.shields.io/github/stars/kraayenjon/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/valentynkit/awesome-jev-typesafe)** | — | [2026-09-18](https://github.com/valentynkit/awesome-jev-typesafe/commit/a0ff109b3f0d0f607e923e34469c4cfe80eed2f3) | 关注编程 Agent 的 Jev skill 和配套工具。 | [GitHub](https://github.com/valentynkit/awesome-jev-typesafe) ![Star](https://img.shields.io/github/stars/valentynkit/awesome-jev-typesafe.svg?style=social&label=Star) |
| **[Awesome Jev ZH](https://github.com/yzfly/awesome-jev-zh)** | — | [2026-09-18](https://github.com/yzfly/awesome-jev-zh/commit/74dffd893972933e8a19269d047892d5a27a4473) | 关注 Jev 的适用场景、使用方法和能力限制。 | [GitHub](https://github.com/yzfly/awesome-jev-zh) ![Star](https://img.shields.io/github/stars/yzfly/awesome-jev-zh.svg?style=social&label=Star) |
| **[Awesome Jev — System-1 Agent Architecture Radar](https://github.com/logicrw/awesome-jev-projects)** | — | [2026-09-18](https://github.com/logicrw/awesome-jev-projects/commit/cebeab0e64f5bc68053c602bfef53a3f424ccd18) | 关注 Jev 在 Agent 中的模型路由、工具选择和上下文管理。 | [GitHub](https://github.com/logicrw/awesome-jev-projects) ![Star](https://img.shields.io/github/stars/logicrw/awesome-jev-projects.svg?style=social&label=Star) |
| **[Awesome Decision Models](https://github.com/AnotiaWang/awesome-decision-models)** | — | [2026-09-17](https://github.com/AnotiaWang/awesome-decision-models/commit/059b418a0d14f5154708241c3cd47bbbbfadc4e4) | 关注不同厂商和社区的决策模型、推理工具与部署平台。 | [GitHub](https://github.com/AnotiaWang/awesome-decision-models) ![Star](https://img.shields.io/github/stars/AnotiaWang/awesome-decision-models.svg?style=social&label=Star) |
| **[Awesome JEV](https://github.com/OmniJev/awesome-jev-gallery)** | — | [2026-09-17](https://github.com/OmniJev/awesome-jev-gallery/commit/69a32849fc86844e699a5ec7141799fafd836286) | 关注 System One 模型、Jev 相关论文和独立评测。 | [GitHub](https://github.com/OmniJev/awesome-jev-gallery) ![Star](https://img.shields.io/github/stars/OmniJev/awesome-jev-gallery.svg?style=social&label=Star) |
| **[Awesome Jev](https://github.com/hellogumbo/awesome-jev)** | — | [2026-09-17](https://github.com/hellogumbo/awesome-jev/commit/aa70a57b22b2af2ef33c7e1de2c0c34ecf8d5ab1) | 关注 Jev 的 SDK、框架集成和 Agent 工具。 | [GitHub](https://github.com/hellogumbo/awesome-jev) ![Star](https://img.shields.io/github/stars/hellogumbo/awesome-jev.svg?style=social&label=Star) |
| **[Awesome Jev / TypeSafe](https://github.com/AbdelStark/awesome-typesafe-jev)** | — | [2026-09-17](https://github.com/AbdelStark/awesome-typesafe-jev/commit/049eea1349f9d107108a9a43957bafd765e220bb) | 关注 Jev 开发入门、问题设计和决策阈值设置。 | [GitHub](https://github.com/AbdelStark/awesome-typesafe-jev) ![Star](https://img.shields.io/github/stars/AbdelStark/awesome-typesafe-jev.svg?style=social&label=Star) |
| **[awesome-jev](https://github.com/yibie/awesome-jev)** | — | [2026-09-17](https://github.com/yibie/awesome-jev/commit/e45958a13999c5c53c7a5e1b1e3f400cb060b716) | 关注 Jev 的实际应用，按业务场景整理项目和使用案例。 | [GitHub](https://github.com/yibie/awesome-jev) ![Star](https://img.shields.io/github/stars/yibie/awesome-jev.svg?style=social&label=Star) |
