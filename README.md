# Awesome Long-Form Factuality: A Curated List of Papers and Resources on Enhancing Factuality in Long-Form LLM Generations
<!--
> 🌟🌟🌟 **Our recent work** [[arXiv](https://www.arxiv.org/abs/2509.23765)] | [[💻 Code](https://github.com/ki-ljl/KLCF)] | [[🤗 Models](https://huggingface.co/JunliangLi/models)]: Introducing ${\color{#FF0000}\text{Knowledge-Level Consistency Reinforcement Learning (KLCF)}}$, a groundbreaking framework that aligns the model's expressed knowledge with its parametric knowledge through **Dual-Fact Alignment**. This innovative approach leverages scalable online RL without external retrieval, achieving an exceptional **recall-precision balance** in long-form factuality.
> 🌟🌟🌟 **我们最近的工作**[[arXiv](https://www.arxiv.org/abs/2509.23765)] | [[💻 代码](https://github.com/ki-ljl/KLCF)] | [[🤗 型号](https://huggingface.co/JunliangLi/models)]：介绍${\color{#FF0000}\text{Knowledge Level Consistency Reinforcement Learning（KLCF）}}$，这是一个突破性的框架，通过**双事实对齐**将模型的表达知识与其参数知识对齐。这种创新方法利用了可扩展的在线RL，无需外部检索，在长篇事实性方面实现了卓越的**召回精度平衡**。
FEVER: a large-scale dataset for Fact Extraction and VERification (NAACL 2018). [[🧾 Paper](https://arxiv.org/abs/1803.05355)] | [[💻 Code](https://github.com/awslabs/fever)]
FEVER：用于事实提取和验证的大规模数据集（NAACL 2018）。 [[🧾 纸张](https://arxiv.org/abs/1803.05355)] | [[💻 代码](https://github.com/awslabs/fever)]
-->

> 🧠 **Our Recent Work:**  
> **[Knowledge-Level Consistency Reinforcement Learning: Dual-Fact Alignment for Long-Form Factuality](https://www.arxiv.org/abs/2509.23765)**  
> [[🧾 Paper](https://www.arxiv.org/abs/2509.23765)] ｜ [[💻 Code](https://github.com/ki-ljl/KLCF)] ｜ [[🤗 Models](https://huggingface.co/JunliangLi/models)]
>
> This paper proposes KLCF, a novel RL framework that mitigates hallucinations by explicitly aligning a **policy model's expressed knowledge** with its **pretrained parametric knowledge** to achieve knowledge-level consistency. Through its Dual-Fact Alignment mechanism, KLCF jointly optimizes factual recall and precision to balance comprehensiveness with truthfulness. Extensive experiments show it significantly outperforms existing baselines. Moreover, the efficient reward design enables scalable online RL training without costly external knowledge retrieval.


## Overview
Hallucinations in large language models (LLMs) refer to the generation of fluent yet factually incorrect or unverifiable content, which fundamentally limits the trustworthiness of their outputs. This challenge is especially severe in **long-form generation**—such as essays, reports, and detailed reasoning—where small factual errors can accumulate through a *snowball effect*, resulting in cascading inaccuracies.
In contrast, **factuality** measures how faithfully the generated text aligns with verifiable truth, emphasizing both **precision** (avoiding false statements) and **recall** (capturing relevant factual details comprehensively).

This repository provides a **curated roadmap** of research on enhancing long-form factuality in LLMs. It traces the field’s development across several key dimensions:

* **Some Insights** — Foundational observations and reflections that contextualize the factuality problem.
* **Evaluation Methods for Factuality** — Early efforts to decompose, verify, and quantify factual correctness.
* **Prompt-Based Methods** — Prompt engineering strategies that steer models toward more truthful generations.
* **SFT and DPO Methods** — Supervised and preference-based fine-tuning techniques for factual alignment.
* **RL Methods** — Reinforcement learning frameworks, including RLHF variants, that dynamically optimize factuality.
* **Other Methods** — Complementary and emerging strategies beyond the above paradigms.
* **Benchmarks** — Datasets and evaluation frameworks that define and measure factual progress.
* **Surveys** — Integrative overviews summarizing advances, limitations, and open questions.

Together, these sections aim to offer a **comprehensive and evolving perspective** on how the community is addressing hallucinations and advancing factual alignment in long-form generation.
We warmly welcome contributions—feel free to open a PR to suggest new papers or resources!

## Table of Contents
- [Overview](#overview)
- [Some Insights](#some-insights)
- [Evaluation Methods for Factuality](#evaluation-methods-for-factuality)
- [Prompt-Based Methods](#prompt-based-methods)
- [SFT and DPO Methods](#sft-and-dpo-methods)
- [RL Methods](#rl-methods)
- [Other Methods](#other-methods)
- [Benchmarks](#benchmarks)
- [Surveys](#surveys)



## Some Insights
- Language Models (Mostly) Know What They Know (arXiv 2022-07-11). [[🧾 Paper](https://arxiv.org/abs/2207.05221)]
- A Long Way to Go: Investigating Length Correlations in RLHF (COLM 2024). [[🧾 Paper](https://arxiv.org/abs/2310.03716)]
- How Does Response Length Affect Long-Form Factuality (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2505.23295)] | [[💻 Code](https://github.com/XuZhao0/length-bias-factuality)]
- Understanding the Effects of RLHF on the Quality and Detectability of LLM-Generated Texts (arXiv 2025-05-23). [[🧾 Paper](https://arxiv.org/abs/2503.17965)]
- Why Language Models Hallucinate (arXiv 2025-09-04). [[🧾 Paper](https://arxiv.org/abs/2509.04664)]


## Evaluation Methods for Factuality
- Beyond Factuality: A Comprehensive Evaluation of Large Language Models as Knowledge Generators (EMNLP 2023). [[🧾 Paper](https://arxiv.org/abs/2310.07289)] | [[💻 Code](https://github.com/ChanLiang/CONNER)]
- WiCE: Real-World Entailment for Claims in Wikipedia (EMNLP 2023). [[🧾 Paper](https://arxiv.org/abs/2303.01432)] | [[💻 Code](https://github.com/ryokamoi/wice)]
- FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation (EMNLP 2023). [[🧾 Paper](https://arxiv.org/abs/2305.14251)] | [[💻 Code](https://github.com/shmsw25/FActScore)]
- Merging Facts, Crafting Fallacies: Evaluating the Contradictory Nature of Aggregated Factual Claims in Long-Form Generations (ACL 2024). [[🧾 Paper](https://arxiv.org/abs/2402.05629)] | [[💻 Code](https://github.com/d223302/Merging-Facts-Crafting-Fallacies)]
- Complex Claim Verification with Evidence Retrieved in the Wild (NAACL 2024). [[🧾 Paper](https://arxiv.org/abs/2305.11859)] | [[💻 Code](https://github.com/jifan-chen/Fact-checking-via-Raw-Evidence)]
- Long-form factuality in large language models (NeurIPS 2024). [[🧾 Paper](https://arxiv.org/abs/2403.18802)] | [[💻 Code](https://github.com/google-deepmind/long-form-factuality)]
- AFaCTA: Assisting the Annotation of Factual Claim Detection with Reliable LLM Annotators (ACL 2024). [[🧾 Paper](https://arxiv.org/abs/2402.11073)] | [[💻 Code](https://github.com/EdisonNi-hku/AFaCTA)] | [[🤗 Models](https://huggingface.co/JingweiNi/roberta-base-afacta)]
- A Closer Look at Claim Decomposition (*SEM 2024). [[🧾 Paper](https://arxiv.org/abs/2403.11903)]
- Factcheck-Bench: Fine-Grained Evaluation Benchmark for Automatic Fact-checkers (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2311.09000)] | [[💻 Code](https://github.com/yuxiaw/Factcheck-GPT)]
- VERISCORE: Evaluating the factuality of verifiable claims in long-form text generation (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2406.19276)] | [[💻 Code](https://github.com/Yixiao-Song/VeriScore)]
- OpenFactCheck: A Unified Framework for Factuality Evaluation of LLMs (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2408.11832)] | [[💻 Code](https://github.com/mbzuai-nlp/openfactcheck)]
- LongDocFACTScore: Evaluating the factuality of long document abstractive summarisation (LREC-COLING 2024). [[🧾 Paper](https://arxiv.org/abs/2309.12455)] | [[💻 Code](https://github.com/jbshp/LongDocFACTScore)]
- Dndscore: Decontextualization and decomposition for factuality verification in long-form text generation (arXiv 2024-12-17). [[🧾 Paper](https://arxiv.org/abs/2412.13175)]
- Beyond Factual Accuracy: Evaluating Coverage of Diverse Factual Information in Long-form Text Generation (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2501.03545)] | [[💻 Code](https://github.com/algoprog/ICAT)]
- FacTool: Factuality Detection in Generative AI -- A Tool Augmented Framework for Multi-Task and Multi-Domain Scenarios (COLM 2025). [[🧾 Paper](https://arxiv.org/abs/2307.13528)] | [[💻 Code](https://github.com/GAIR-NLP/factool)]
- Towards Effective Extraction and Evaluation of Factual Claims (arXiv 2025-02-15). [[🧾 Paper](https://arxiv.org/abs/2502.10855)]
- VeriFact: Enhancing Long-Form Factuality Evaluation with Refined Fact Extraction and Reference Facts (arXiv 2025-05-14). [[🧾 Paper](https://arxiv.org/abs/2505.09701)]
- Long-Form Information Alignment Evaluation Beyond Atomic Facts (arXiv 2025-05-21). [[🧾 Paper](https://arxiv.org/abs/2505.15792)] [[💻 Code](https://github.com/dannalily/DoveScore)]
- VeriFastScore: Speeding up long-form factuality evaluation (arXiv 2025-05-22). [[🧾 Paper](https://arxiv.org/abs/2505.16973)] | [[💻 Code](https://github.com/RishanthRajendhran/VeriFastScore)]
- Beyond Pointwise Scores: Decomposed Criteria-Based Evaluation of LLM Responses (arXiv 2025-09-19). [[🧾 Paper](https://www.arxiv.org/abs/2509.16093)]



## Prompt-Based Methods
- Self-Refine: Iterative Refinement with Self-Feedback (NeurIPS 2023). [[🧾 Paper](https://arxiv.org/abs/2303.17651)] | [[💻 Code](https://github.com/madaan/self-refine)]
- Chain-of-Verification Reduces Hallucination in Large Language Models (ACL 2024). [[🧾 Paper](https://arxiv.org/abs/2309.11495)] | [[💻 Code](https://github.com/thuanystuart/DD3412-chain-of-verification-reproduction)]


## SFT and DPO Methods
- FLAME: Factuality-Aware Alignment for Large Language Models (NeurIPS 2024). [[🧾 Paper](https://arxiv.org/abs/2405.01525)]
- FactAlign: Long-form Factuality Alignment of Large Language Models (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2410.01691)] | [[💻 Code](https://github.com/MiuLab/FactAlign)] |[[🤗 Models](https://huggingface.co/collections/chaoweihuang/factalign-66fe175ff44983580bff96e0)]
- Self-Alignment for Factuality: Mitigating Hallucinations in LLMs via Self-Evaluation (ACL 2024). [[🧾 Paper](https://arxiv.org/abs/2402.09267)] | [[💻 Code](https://github.com/zhangxy-2019/Self-Alignment-for-Factuality)]
- Fine-Tuning Language Models for Factuality (ICLR 2024). [[🧾 Paper](https://arxiv.org/abs/2311.08401)] | [[💻 Code](https://github.com/kttian/llm_factuality_tuning)]
- Mask-DPO: Generalizable Fine-grained Factuality Alignment of LLMs (ICLR 2025). [[🧾 Paper](https://arxiv.org/abs/2503.02846)] | [[💻 Code](https://github.com/open-compass/ANAH)]
- Improving Model Factuality with Fine-grained Critique-based Evaluator (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2410.18359)]
- Fine-tuning Large Language Models for Improving Factuality in Legal Question Answering (COLING 2025). [[🧾 Paper](https://arxiv.org/abs/2501.06521)] | [[💻 Code](https://github.com/YinghaoHu/LegalHalBench)]
- LongReward: Improving Long-context Large Language Models with AI Feedback (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2410.21252)] | [[💻 Code](https://github.com/THUDM/LongReward)]
- RACE-Align: Retrieval-Augmented and Chain-of-Thought Enhanced Preference Alignment for Large Language Models (arXiv 2025-06-03). [[🧾 Paper](https://arxiv.org/abs/2506.02726)]
- Rethinking the Evaluation of Alignment Methods: Insights into Diversity, Generalisation, and Safety (arXiv 2025-09-16). [[🧾 Paper](https://arxiv.org/abs/2509.12936)]
- LongMab-PO: Chunks as Arms: Multi-Armed Bandit-Guided Sampling for Long-Context LLM Preference Optimization (ACL 2026 Oral). [[🧾 Paper](https://aclanthology.org/2026.acl-long.161/)] | [[💻 Code](https://github.com/NEUIR/LongMab-PO)] | [[🌐 Project](https://passionate11.github.io/LongMab-PO-project-page/)] | [[🤗 Models](https://huggingface.co/collections/rocketduan/longmab-po-68a7241776ad26006038efa3)]


## RL Methods
- FoRAG: Factuality-optimized Retrieval Augmented Generation for Web-enhanced Long-form Question Answering (KDD 2024). [[🧾 Paper](https://arxiv.org/abs/2406.13779)]
- Unfamiliar Finetuning Examples Control How Language Models Hallucinate (NAACL 2025). [[🧾 Paper](https://arxiv.org/abs/2403.05612)] | [[💻 Code](https://github.com/katiekang1998/llm_hallucinations)]
- KnowRL: Exploring Knowledgeable Reinforcement Learning for Factuality (arXiv 2025-06-24). [[🧾 Paper](https://arxiv.org/abs/2506.19807)] | [[💻 Code](https://github.com/zjunlp/KnowRL)]
- Learning to Reason for Factuality (arXiv 2025-08-07). [[🧾 Paper](https://arxiv.org/abs/2508.05618)]
- BLEUBERI: BLEU is a surprisingly effective reward for instruction following (arXiv 2025-05-16). [[🧾 Paper](https://arxiv.org/abs/2505.11080)] | [[💻 Code](https://github.com/lilakk/BLEUBERI)]
- Reinforced Informativeness Optimization for Long-Form Retrieval-Augmented Generation (arXiv 2025-05-27). [[🧾 Paper](https://arxiv.org/abs/2505.20825)] | [[💻 Code](https://github.com/RUCAIBox/RioRAG)]
- Reinforcement Learning for Better Verbalized Confidence in Long-Form Generation (arXiv 2025-05-29). [[🧾 Paper](https://arxiv.org/abs/2505.23912)]
- The Hallucination Dilemma: Factuality-Aware Reinforcement Learning for Large Reasoning Models (arXiv 2025-05-30). [[🧾 Paper](https://arxiv.org/abs/2505.24630)] | [[💻 Code](https://github.com/nusnlp/FSPO)]
- Knowledge-Level Consistency Reinforcement Learning: Dual-Fact Alignment for Long-Form Factuality (arXiv 2025-09-28). [[🧾 Paper](https://www.arxiv.org/abs/2509.23765)] | [[💻 Code](https://github.com/ki-ljl/KLCF)] | [[🤗 Models](https://huggingface.co/JunliangLi/models)]
- TruthRL: Incentivizing Truthful LLMs via Reinforcement Learning (arXiv 2025-09-30). [[🧾 Paper](https://www.arxiv.org/abs/2509.25760)]
- ReSeek: A Self-Correcting Framework for Search Agents with Instructive Rewards (arXiv 2025-10-01). [[🧾 Paper](https://arxiv.org/abs/2510.00568)] | [[💻 Code](https://github.com/TencentBAC/ReSeek)] | [[🤗 Models](https://huggingface.co/TencentBAC/ReSeek-qwen2.5-3b-em-grpo)]


## Other Methods
- Fact-Level Confidence Calibration and Self-Correction (arXiv 2024-11-20). [[🧾 Paper](https://arxiv.org/abs/2411.13343)] | [[💻 Code](https://github.com/yuanyige/fact-calibration)]
- FactReasoner: A Probabilistic Approach to Long-Form Factuality Assessment for Large Language Models (arXiv 2025-02-25). [[🧾 Paper](https://arxiv.org/abs/2502.18573)] | [[💻 Code](https://github.com/IBM/FactReasoner)]


## Benchmarks
- FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation (EMNLP 2023). [[🧾 Paper](https://arxiv.org/abs/2305.14251)] | [[💻 Code](https://github.com/shmsw25/FActScore)]
- ANAH: Analytical Annotation of Hallucinations in Large Language Models (ACL 2024). [[🧾 Paper](https://arxiv.org/abs/2405.20315)] | [[💻 Code](https://github.com/open-compass/ANAH)]
- Long-form factuality in large language models (NeurIPS 2024). [[🧾 Paper](https://arxiv.org/abs/2403.18802)] | [[💻 Code](https://github.com/google-deepmind/long-form-factuality)]
- WildHallucinations: Evaluating Long-form Factuality in LLMs with Real-World Entity Queries (arXiv 2024-06-24). [[🧾 Paper](https://arxiv.org/abs/2407.17468)]
- Truth or Mirage? Towards End-to-End Factuality Evaluation with LLM-Oasis (arXiv 2024-11-29). [[🧾 Paper](https://arxiv.org/abs/2411.19655)] | [[💻 Code](https://github.com/Babelscape/LLM-Oasis)]
- FactBench: A Dynamic Benchmark for In-the-Wild Language Model Factuality Evaluation (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2410.22257)] | [[💻 Code](https://github.com/launchnlp/FactBench)]
- HalluLens: LLM Hallucination Benchmark (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2504.17550)] | [[💻 Code](https://github.com/facebookresearch/HalluLens)]
- FinLFQA: Evaluating Attributed Text Generation of LLMs in Financial Long-Form Question Answering (EMNLP 2025). [[🧾 Paper](https://arxiv.org/abs/2510.06426)] | [[💻 Code](https://github.com/yitaoLong/FinLFQA)]
- HALoGEN: Fantastic LLM Hallucinations and Where to Find Them (ACL 2025). [[🧾 Paper](https://arxiv.org/abs/2501.08292)] | [[💻 Code](https://github.com/AbhilashaRavichander/HALoGEN)]
- Precise Information Control in Long-Form Text Generation (NeurIPS 2025). [[🧾 Paper](https://arxiv.org/abs/2506.06589)] | [[💻 Code](https://github.com/jacqueline-he/precise-information-control)]
- FACTORY: A Challenging Human-Verified Prompt Set for Long-Form Factuality (arXiv 2025-07-31). [[🧾 Paper](https://arxiv.org/abs/2508.00109)]
- KnowMT-Bench: Benchmarking Knowledge-Intensive Long-Form Question Answering in Multi-Turn Dialogues (arXiv 2025-09-26). [[🧾 Paper](https://www.arxiv.org/abs/2509.21856)] | [[💻 Code](https://github.com/hardenyu21/KnowMT-Bench)]


## Surveys
- A Survey of Hallucination in Large Foundation Models (arXiv 2023-09-12). [[🧾 Paper](https://arxiv.org/abs/2309.05922)] | [[💻 Code](https://github.com/vr25/hallucination-foundation-model-survey)]
- Factuality of Large Language Models: A Survey (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2402.02420)]
- A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models (EMNLP 2024). [[🧾 Paper](https://arxiv.org/abs/2401.01313)]
- Groundedness in Retrieval-augmented Long-form Generation: An Empirical Study (NAACL 2024). [[🧾 Paper](https://arxiv.org/abs/2404.07060)]
- Survey on Factuality in Large Language Models: Knowledge, Retrieval and Domain-Specificity (ACM Computing Surveys 2025). [[🧾 Paper](https://arxiv.org/abs/2310.07521)] | [[💻 Code](https://github.com/wangcunxiang/LLM-Factuality-Survey)]
- A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions (TOIS 2025). [[🧾 Paper](https://arxiv.org/abs/2311.05232)]


## Star History
[![Star History Chart](https://api.star-history.com/svg?repos=ki-ljl/Awesome-Long-Form-Factuality&type=Date)](https://www.star-history.com/#ki-ljl/Awesome-Long-Form-Factuality&Date)
