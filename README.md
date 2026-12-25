# Mapping the RAG landscape: a four-axis taxonomy of efficiency, defense, interactivity, and reasoning

Meghana Sunil\*, V. Shravya\*, Shravan Venkatraman, P. R. Joe Dhanith (\*equal contribution)

*Artificial Intelligence Review*, volume 60, article 18 (2027). Published online 28 September 2026.

[Article](https://doi.org/10.1007/s10462-026-11715-2) | [PDF](paper/s10462-026-11715-2.pdf) | [LaTeX source](paper/) | [Paper list](#paper-list) | [Citation](#citation)

This repository accompanies our survey of Retrieval-Augmented Generation (RAG). Prior surveys divide the field by a single concern or by pipeline stage. We organize it by the design tension that a system is built to optimize, which gives four axes. The repository contains the article, its LaTeX source, and a linked list of 111 papers arranged by the taxonomy.

## Taxonomy

<p align="center"><img src="paper/figures/RAGs-Classification-Updated.png" width="440" alt="The four axes of the taxonomy: compression and efficiency, defensive RAG, user-centric interaction, and complex reasoning"></p>

Each axis corresponds to one research question. Within an axis, methods are grouped by the sub-problem they solve.

| Axis | Research question | Design tension | Section |
|---|---|---|---|
| [Compression and efficiency](#compression-and-efficiency-rq1) | RQ1 | Accuracy under cost | 3.6 |
| [Defensive RAG](#defensive-rag-rq2) | RQ2 | Robustness under adversarial or biased evidence | 3.7 |
| [Interactive, user-centric RAG](#interactive-user-centric-rag-rq3) | RQ3 | Alignment with evolving user state | 3.8 |
| [Complex reasoning](#complex-reasoning-rq4) | RQ4 | Fidelity across multi-step reasoning | 3.9 |

The article pairs each axis with a formal objective and a reference algorithm. It also covers applications (Section 4), open challenges (Section 5), future directions (Section 6), and guidance for practitioners (Section 7).

## Comparison of representative methods

This is Table 2 of the article. A check mark means that the method exhibits the design feature.

| Method | Primary RQ | Retrieval | Comp./cost | Multi-step | Safety | Personal. | Structured | Verify |
|---|---|---|:-:|:-:|:-:|:-:|:-:|:-:|
| [RAPTOR](https://arxiv.org/abs/2401.18059) | RQ1 | Dense | ✓ |  |  |  | ✓ |  |
| [xRAG](https://arxiv.org/abs/2405.13792) | RQ1 | Dense | ✓ |  |  |  |  |  |
| [RQ-RAG](https://arxiv.org/abs/2404.00610) | RQ1 | Dense | ✓ | ✓ |  |  |  |  |
| [Stochastic RAG](https://arxiv.org/abs/2405.02816) | RQ1 | Dense | ✓ |  |  |  |  |  |
| [FILCO](https://arxiv.org/abs/2311.08377) | RQ2 | Dense |  |  | ✓ |  |  | ✓ |
| [SELF-RAG](https://arxiv.org/abs/2310.11511) | RQ2, RQ4 | Dense |  | ✓ | ✓ |  |  | ✓ |
| [PoisonedRAG](https://arxiv.org/abs/2402.07867) | RQ2 | Dense |  |  | ✓ |  |  |  |
| [FairRAG](https://arxiv.org/abs/2409.11598) | RQ2 | Dense |  |  | ✓ |  |  |  |
| [Chat-REC](https://arxiv.org/abs/2303.14524) | RQ3 | Dense |  |  |  | ✓ |  |  |
| [PersonaRAG](https://arxiv.org/abs/2407.09394) | RQ3 | Dense |  |  |  | ✓ |  |  |
| [ERAGent](https://arxiv.org/abs/2405.06683) | RQ3 | Dense | ✓ | ✓ |  | ✓ |  | ✓ |
| [ISEEQ](https://arxiv.org/abs/2112.07622) | RQ3 | Hybrid |  | ✓ |  |  | ✓ |  |
| [IRCoT](https://arxiv.org/abs/2212.10509) | RQ4 | Dense |  | ✓ |  |  |  |  |
| [GenGround](https://arxiv.org/abs/2406.14891) | RQ4 | Dense |  | ✓ |  |  |  | ✓ |
| [PlanRAG](https://arxiv.org/abs/2406.12430) | RQ4 | Dense |  | ✓ |  |  | ✓ |  |
| [G-Retriever](https://arxiv.org/abs/2402.07630) | RQ4 | Graph |  |  |  |  | ✓ |  |

*Comp./cost*: compression- or cost-aware context selection. *Multi-step*: retrieval interleaved across reasoning or refinement steps. *Safety*: toxicity, bias, or privacy filtering. *Personal.*: user- or history-conditioned retrieval. *Structured*: retrieval over graphs, tables, or other structure. *Verify*: critique or verification of retrieved evidence.

## Paper list

The list follows the axes and method families of Section 3 and is not the full bibliography. Links point to arXiv, and years are those of the first arXiv version, so they can differ from the publication years in the article.

### Compression and efficiency (RQ1)

These methods balance the utility of retrieved evidence against its context cost. They refine queries, compress evidence, and adapt retrieval to domains with little labeled data.

<p align="center"><img src="assets/compression-rag.png" width="560" alt="Normal RAG compared with compression and efficiency-driven RAG"></p>

#### Utility-cost optimization and query refinement

| Method or topic | Paper | Year |
|---|---|---|
| REINA | [Training Data is More Valuable than You Think: A Simple and Effective Method by Retrieving from Training Data](https://arxiv.org/abs/2203.08773) | 2022 |
| RETRO | [Improving language models by retrieving from trillions of tokens](https://arxiv.org/abs/2112.04426) | 2021 |
| Irrelevant context | [Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093) | 2023 |
| Prompt-guided retrieval | [Prompt-Guided Retrieval Augmentation for Non-Knowledge-Intensive Tasks](https://arxiv.org/abs/2305.17653) | 2023 |
| RQ-RAG | [RQ-RAG: Learning to Refine Queries for Retrieval Augmented Generation](https://arxiv.org/abs/2404.00610) | 2024 |
| Stochastic RAG | [Stochastic RAG: End-to-End Retrieval-Augmented Generation through Expected Utility Maximization](https://arxiv.org/abs/2405.02816) | 2024 |

#### Structural compression and hierarchical retrieval

| Method or topic | Paper | Year |
|---|---|---|
| Structured pruning | [What Matters In The Structured Pruning of Generative Language Models?](https://arxiv.org/abs/2302.03773) | 2023 |
| SANTA | [Structure-Aware Language Model Pretraining Improves Dense Retrieval on Structured Data](https://arxiv.org/abs/2305.19912) | 2023 |
| RAPTOR | [RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval](https://arxiv.org/abs/2401.18059) | 2024 |
| xRAG | [xRAG: Extreme Context Compression for Retrieval-augmented Generation with One Token](https://arxiv.org/abs/2405.13792) | 2024 |
| Superposition prompting | [Superposition Prompting: Improving and Accelerating Retrieval-Augmented Generation](https://arxiv.org/abs/2404.06910) | 2024 |
| HippoRAG | [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) | 2024 |

#### Domain-adaptive and low-supervision retrieval

| Method or topic | Paper | Year |
|---|---|---|
| Promptagator | [Promptagator: Few-shot Dense Retrieval From 8 Examples](https://arxiv.org/abs/2209.11755) | 2022 |
| UPRISE | [UPRISE: Universal Prompt Retrieval for Improving Zero-Shot Evaluation](https://arxiv.org/abs/2303.08518) | 2023 |
| Generative retrieval | [Recommender Systems with Generative Retrieval](https://arxiv.org/abs/2305.05065) | 2023 |
| Financial documents | [Improving Retrieval for RAG based Question Answering Models on Financial Documents](https://arxiv.org/abs/2404.07221) | 2024 |
| LegalBench-RAG | [LegalBench-RAG: A Benchmark for Retrieval-Augmented Generation in the Legal Domain](https://arxiv.org/abs/2408.10343) | 2024 |
| Arabic semantic search | [Evaluation of Semantic Search and its Role in Retrieved-Augmented-Generation (RAG) for Arabic Language](https://arxiv.org/abs/2403.18350) | 2024 |
| ArabLegalEval | [ArabLegalEval: A Multitask Benchmark for Assessing Arabic Legal Knowledge in Large Language Models](https://arxiv.org/abs/2408.07983) | 2024 |
| Test generation | [Retrieval-Augmented Test Generation: How Far Are We?](https://arxiv.org/abs/2409.12682) | 2024 |

#### Evaluation and toolkits

| Method or topic | Paper | Year |
|---|---|---|
| RAGAS | [Ragas: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217) | 2023 |
| RAGBench | [RAGBench: Explainable Benchmark for Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2407.11005) | 2024 |
| FlashRAG | [FlashRAG: A Modular Toolkit for Efficient Retrieval-Augmented Generation Research](https://arxiv.org/abs/2405.13576) | 2024 |
| RAG Foundry | [RAG Foundry: A Framework for Enhancing LLMs for Retrieval Augmented Generation](https://arxiv.org/abs/2408.02545) | 2024 |
| RAGLAB | [RAGLAB: A Modular and Research-Oriented Unified Framework for Retrieval-Augmented Generation](https://arxiv.org/abs/2408.11381) | 2024 |

### Defensive RAG (RQ2)

Defensive RAG treats retrieval as a safety-critical stage. Papers in this axis study or mitigate hallucination, bias, privacy leakage, and corpus poisoning.

<p align="center"><img src="assets/defensive-rag.png" width="640" alt="Normal RAG pipeline compared with a defensive RAG pipeline"></p>

#### Filtering, reranking, and retrieval-aware critique

| Method or topic | Paper | Year |
|---|---|---|
| FILCO | [Learning to Filter Context for Retrieval-Augmented Generation](https://arxiv.org/abs/2311.08377) | 2023 |
| LLM reranking | [Large Language Model Is Not a Good Few-shot Information Extractor, but a Good Reranker for Hard Samples!](https://arxiv.org/abs/2303.08559) | 2023 |
| SELF-RAG | [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511) | 2023 |
| RuleRAG | [RuleRAG: Rule-Guided Retrieval-Augmented Generation with Language Models for Question Answering](https://arxiv.org/abs/2410.22353) | 2024 |

#### Bias, fairness, and sociocultural safety

| Method or topic | Paper | Year |
|---|---|---|
| Medical QA bias | [Bias Evaluation and Mitigation in Retrieval-Augmented Medical Question-Answering Systems](https://arxiv.org/abs/2503.15454) | 2025 |
| ValuesRAG | [ValuesRAG: Enhancing Cultural Alignment Through Retrieval-Augmented Contextual Learning](https://arxiv.org/abs/2501.01031) | 2025 |
| Trustworthiness survey | [Trustworthiness in Retrieval-Augmented Generation Systems: A Survey](https://arxiv.org/abs/2409.10102) | 2024 |
| Towards Fair RAG | [Towards Fair RAG: On the Impact of Fair Ranking in Retrieval-Augmented Generation](https://arxiv.org/abs/2409.11598) | 2024 |

#### Privacy, leakage, and adversarial robustness

| Method or topic | Paper | Year |
|---|---|---|
| Fine-tuning vs. retrieval | [Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs](https://arxiv.org/abs/2312.05934) | 2023 |
| Privacy-aware RAG | [Privacy-Aware RAG: Secure and Isolated Knowledge Retrieval](https://arxiv.org/abs/2503.15548) | 2025 |
| Privacy issues in RAG | [The Good and The Bad: Exploring Privacy Issues in Retrieval-Augmented Generation (RAG)](https://arxiv.org/abs/2402.16893) | 2024 |
| SAGE (synthetic data) | [Mitigating the Privacy Issues in Retrieval-Augmented Generation (RAG) via Pure Synthetic Data](https://arxiv.org/abs/2406.14773) | 2024 |
| RAGent | [RAGent: Retrieval-based Access Control Policy Generation](https://arxiv.org/abs/2409.07489) | 2024 |
| BadRAG | [BadRAG: Identifying Vulnerabilities in Retrieval Augmented Generation of Large Language Models](https://arxiv.org/abs/2406.00083) | 2024 |
| PoisonedRAG | [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2402.07867) | 2024 |
| Opinion manipulation | [Black-Box Opinion Manipulation Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2407.13757) | 2024 |
| Jamming attacks | [Machine Against the RAG: Jamming Retrieval-Augmented Generation with Blocker Documents](https://arxiv.org/abs/2406.05870) | 2024 |
| RAG noise | [Pandora's Box or Aladdin's Lamp: A Comprehensive Analysis Revealing the Role of RAG Noise in Large Language Models](https://arxiv.org/abs/2408.13533) | 2024 |
| TrustRAG | [TrustRAG: Enhancing Robustness and Trustworthiness in Retrieval-Augmented Generation](https://arxiv.org/abs/2501.00879) | 2025 |
| SafeRAG | [SafeRAG: Benchmarking Security in Retrieval-Augmented Generation of Large Language Model](https://arxiv.org/abs/2501.18636) | 2025 |

#### Verification and benchmarking

| Method or topic | Paper | Year |
|---|---|---|
| HaluEval | [HaluEval: A Large-Scale Hallucination Evaluation Benchmark for Large Language Models](https://arxiv.org/abs/2305.11747) | 2023 |
| Chain-of-verification | [Retrieving, Rethinking and Revising: The Chain-of-Verification Can Improve Retrieval Augmented Generation](https://arxiv.org/abs/2410.05801) | 2024 |
| Factual boundaries | [Investigating the Factual Knowledge Boundary of Large Language Models with Retrieval Augmentation](https://arxiv.org/abs/2307.11019) | 2023 |
| IRSC | [IRSC: A Zero-shot Evaluation Benchmark for Information Retrieval through Semantic Comprehension in Retrieval-Augmented Generation Scenarios](https://arxiv.org/abs/2409.15763) | 2024 |
| UDA | [UDA: A Benchmark Suite for Retrieval Augmented Generation in Real-world Document Analysis](https://arxiv.org/abs/2406.15187) | 2024 |
| BERGEN | [BERGEN: A Benchmarking Library for Retrieval-Augmented Generation](https://arxiv.org/abs/2407.01102) | 2024 |
| Face4RAG | [Face4RAG: Factual Consistency Evaluation for Retrieval Augmented Generation in Chinese](https://arxiv.org/abs/2407.01080) | 2024 |

### Interactive, user-centric RAG (RQ3)

These systems condition retrieval on user intent, interaction history, and feedback in addition to the query.

<p align="center"><img src="assets/interactive-rag.png" width="680" alt="Normal RAG compared with interactive, user-centric RAG"></p>

#### Intent clarification and information-seeking

| Method or topic | Paper | Year |
|---|---|---|
| Metaprompts | [Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm](https://arxiv.org/abs/2102.07350) | 2021 |
| ISEEQ | [ISEEQ: Information Seeking Question Generation using Dynamic Meta-Information Retrieval and Knowledge Graphs](https://arxiv.org/abs/2112.07622) | 2021 |
| GENREAD | [Generate rather than Retrieve: Large Language Models are Strong Context Generators](https://arxiv.org/abs/2209.10063) | 2022 |

#### Personalization and dialogue-driven retrieval

| Method or topic | Paper | Year |
|---|---|---|
| RAST | [Diversify Question Generation with Retrieval-Augmented Style Transfer](https://arxiv.org/abs/2310.14503) | 2023 |
| Chat-REC | [Chat-REC: Towards Interactive and Explainable LLMs-Augmented Recommender System](https://arxiv.org/abs/2303.14524) | 2023 |
| PersonaRAG | [PersonaRAG: Enhancing Retrieval-Augmented Generation Systems with User-Centric Agents](https://arxiv.org/abs/2407.09394) | 2024 |
| Adaptive RAG for conversation | [Adaptive Retrieval-Augmented Generation for Conversational Systems](https://arxiv.org/abs/2407.21712) | 2024 |
| Adaptive-RAG | [Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity](https://arxiv.org/abs/2403.14403) | 2024 |
| MemoCRS | [MemoCRS: Memory-enhanced Sequential Conversational Recommender Systems with Large Language Models](https://arxiv.org/abs/2407.04960) | 2024 |
| RAMO | [RAMO: Retrieval-Augmented Generation for Enhancing MOOCs Recommendations](https://arxiv.org/abs/2407.04925) | 2024 |
| Math question answering | [Retrieval-augmented Generation to Improve Math Question-Answering: Trade-offs Between Groundedness and Human Preference](https://arxiv.org/abs/2310.03184) | 2023 |
| Cross-lingual access | [Better to Ask in English: Cross-Lingual Evaluation of Large Language Models for Healthcare Queries](https://arxiv.org/abs/2310.13132) | 2023 |

#### Retriever-LLM alignment and agent architectures

| Method or topic | Paper | Year |
|---|---|---|
| Self-Debug | [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) | 2023 |
| Active RAG | [Active Retrieval Augmented Generation](https://arxiv.org/abs/2305.06983) | 2023 |
| LLM-Embedder | [A Multi-Task Embedder For Retrieval Augmented LLMs](https://arxiv.org/abs/2310.07554) | 2023 |
| TableGPT | [TableGPT: Towards Unifying Tables, Nature Language and Commands into One GPT](https://arxiv.org/abs/2307.08674) | 2023 |
| MiniGPT-4 | [MiniGPT-4: Enhancing Vision-Language Understanding with Advanced Large Language Models](https://arxiv.org/abs/2304.10592) | 2023 |
| mPLUG-Owl | [mPLUG-Owl: Modularization Empowers Large Language Models with Multimodality](https://arxiv.org/abs/2304.14178) | 2023 |
| Preference gap | [Bridging the Preference Gap between Retrievers and LLMs](https://arxiv.org/abs/2401.06954) | 2024 |
| RA-DIT | [RA-DIT: Retrieval-Augmented Dual Instruction Tuning](https://arxiv.org/abs/2310.01352) | 2023 |
| RADA | [Retrieval-Augmented Data Augmentation for Low-Resource Domain Tasks](https://arxiv.org/abs/2402.13482) | 2024 |
| ERAGent | [ERAGent: Enhancing Retrieval-Augmented Language Models with Improved Accuracy, Efficiency, and Personalization](https://arxiv.org/abs/2405.06683) | 2024 |
| IM-RAG | [IM-RAG: Multi-Round Retrieval-Augmented Generation Through Learning Inner Monologues](https://arxiv.org/abs/2405.13021) | 2024 |
| Video libraries | [Towards Retrieval Augmented Generation over Large Video Libraries](https://arxiv.org/abs/2406.14938) | 2024 |
| PromptBench | [PromptBench: A Unified Library for Evaluation of Large Language Models](https://arxiv.org/abs/2312.07910) | 2023 |

### Complex reasoning (RQ4)

In this axis, retrieval becomes part of the reasoning process. Systems retrieve over structured data or fetch new evidence as intermediate conclusions evolve.

<p align="center"><img src="assets/complex-reasoning-rag.png" width="560" alt="Naive RAG compared with RAG for complex reasoning"></p>

#### Structured and symbolic reasoning

| Method or topic | Paper | Year |
|---|---|---|
| Code summarization with GNNs | [Retrieval-Augmented Generation for Code Summarization via Hybrid GNN](https://arxiv.org/abs/2006.05405) | 2020 |
| REDCODER | [Retrieval Augmented Code Generation and Summarization](https://arxiv.org/abs/2108.11601) | 2021 |
| T-RAG | [End-to-End Table Question Answering via Retrieval-Augmented Generation](https://arxiv.org/abs/2203.16714) | 2022 |
| Knowledge-graph dialogue | [Knowledge Graph-Augmented Language Models for Knowledge-Grounded Dialogue Generation](https://arxiv.org/abs/2305.18846) | 2023 |
| G-Retriever | [G-Retriever: Retrieval-Augmented Generation for Textual Graph Understanding and Question Answering](https://arxiv.org/abs/2402.07630) | 2024 |
| GRAG | [GRAG: Graph Retrieval-Augmented Generation](https://arxiv.org/abs/2405.16506) | 2024 |

#### Interleaved and iterative retrieval

| Method or topic | Paper | Year |
|---|---|---|
| IRCoT | [Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions](https://arxiv.org/abs/2212.10509) | 2022 |
| Tree of Clarifications | [Tree of Clarifications: Answering Ambiguous Questions with Retrieval-Augmented Large Language Models](https://arxiv.org/abs/2310.14696) | 2023 |
| GAR-meets-RAG | [GAR-meets-RAG Paradigm for Zero-Shot Information Retrieval](https://arxiv.org/abs/2310.20158) | 2023 |
| Entailment-aware retrieval | [Divide & Conquer for Entailment-aware Multi-hop Evidence Retrieval](https://arxiv.org/abs/2311.02616) | 2023 |
| LLM+P | [LLM+P: Empowering Large Language Models with Optimal Planning Proficiency](https://arxiv.org/abs/2304.11477) | 2023 |
| Analogical reasoning | [Emergent Analogical Reasoning in Large Language Models](https://arxiv.org/abs/2212.09196) | 2022 |
| Long-context retrieval | [Retrieval meets Long Context Large Language Models](https://arxiv.org/abs/2310.03025) | 2023 |
| PlanRAG | [PlanRAG: A Plan-then-Retrieval Augmented Generation for Generative Large Language Models as Decision Makers](https://arxiv.org/abs/2406.12430) | 2024 |
| InstructRetro | [InstructRetro: Instruction Tuning post Retrieval-Augmented Pretraining](https://arxiv.org/abs/2310.07713) | 2023 |
| GenGround | [Generate-then-Ground in Retrieval-Augmented Generation for Multi-hop Question Answering](https://arxiv.org/abs/2406.14891) | 2024 |
| Self-critique for multi-hop QA | [Self-Critique Guided Iterative Reasoning for Multi-hop Question Answering](https://arxiv.org/abs/2505.19112) | 2025 |
| Multi-view retrieval | [Unlocking Multi-View Insights in Knowledge-Dense Retrieval-Augmented Generation](https://arxiv.org/abs/2404.12879) | 2024 |
| Missing-information guidance | [LLMs Know What They Need: Leveraging a Missing Information Guided Framework to Empower Retrieval-Augmented Generation](https://arxiv.org/abs/2404.14043) | 2024 |
| DR-RAG | [DR-RAG: Applying Dynamic Document Relevance to Retrieval-Augmented Generation for Question-Answering](https://arxiv.org/abs/2406.07348) | 2024 |
| RichRAG | [RichRAG: Crafting Rich Responses for Multi-faceted Queries in Retrieval-Augmented Generation](https://arxiv.org/abs/2406.12566) | 2024 |

#### Domain-specific complex reasoning

| Method or topic | Paper | Year |
|---|---|---|
| Domain adaptation of RAG | [Improving the Domain Adaptation of Retrieval Augmented Generation (RAG) Models for Open Domain Question Answering](https://arxiv.org/abs/2210.02627) | 2022 |
| Reading-comprehension training | [Adapting Large Language Models to Domains via Reading Comprehension](https://arxiv.org/abs/2309.09530) | 2023 |
| MathPrompter | [MathPrompter: Mathematical Reasoning using Large Language Models](https://arxiv.org/abs/2303.05398) | 2023 |
| Almanac | [Almanac: Retrieval-Augmented Language Models for Clinical Medicine](https://arxiv.org/abs/2303.01229) | 2023 |
| Expert-level medical QA | [Towards Expert-Level Medical Question Answering with Large Language Models](https://arxiv.org/abs/2305.09617) | 2023 |
| Preoperative instructions | [Development and Testing of Retrieval Augmented Generation in Large Language Models -- A Case Study Report](https://arxiv.org/abs/2402.01733) | 2024 |
| i-MedRAG | [Improving Retrieval-Augmented Generation in Medicine with Iterative Follow-up Questions](https://arxiv.org/abs/2408.00727) | 2024 |
| CBR-RAG | [CBR-RAG: Case-Based Reasoning for Retrieval Augmented Generation in LLMs for Legal Question Answering](https://arxiv.org/abs/2404.04302) | 2024 |
| PaperQA | [PaperQA: Retrieval-Augmented Generative Agent for Scientific Research](https://arxiv.org/abs/2312.07559) | 2023 |
| FRAMES | [Fact, Fetch, and Reason: A Unified Evaluation of Retrieval-Augmented Generation](https://arxiv.org/abs/2409.12941) | 2024 |
| DomainRAG | [DomainRAG: A Chinese Benchmark for Evaluating Domain-specific Retrieval-Augmented Generation](https://arxiv.org/abs/2406.05654) | 2024 |
| RAG for medicine benchmark | [Benchmarking Retrieval-Augmented Generation for Medicine](https://arxiv.org/abs/2402.13178) | 2024 |
| Exam generation | [Automated Evaluation of Retrieval-Augmented Language Models with Task-Specific Exam Generation](https://arxiv.org/abs/2405.13622) | 2024 |

## Repository structure

```text
.
├── README.md
├── CITATION.cff
├── LICENSE
├── assets/                     Figures shown in this README
└── paper/
    ├── s10462-026-11715-2.pdf  Published article
    ├── main.tex                Entry point of the LaTeX source
    ├── preamble.tex            Macros
    ├── main.bib                Bibliography
    ├── IEEEtran.cls            Document class
    ├── content/                One file per section
    ├── figures/                Figures used by the source
    └── tables/                 One file per table
```

## Building the paper

The source uses the IEEEtran class, so its layout and numbering differ from the published article, which is the version of record. Building it requires a TeX distribution with `latexmk`:

```bash
cd paper
latexmk -pdf main.tex
```

The output is `paper/main.pdf`.

## Citation

```bibtex
@article{sunil2027mapping,
  title   = {Mapping the {RAG} landscape: a four-axis taxonomy of efficiency, defense, interactivity, and reasoning},
  author  = {Sunil, Meghana and Shravya, V. and Venkatraman, Shravan and Dhanith, P. R. Joe},
  journal = {Artificial Intelligence Review},
  volume  = {60},
  number  = {1},
  pages   = {18},
  year    = {2027},
  doi     = {10.1007/s10462-026-11715-2}
}
```

## License

The article is distributed under [CC BY-NC-ND 4.0](LICENSE). `paper/IEEEtran.cls` is a third-party file and keeps the license stated in its header.

## Contact

Questions about the article can be sent to the corresponding author, P. R. Joe Dhanith (joedhanith.pr@vit.ac.in).
