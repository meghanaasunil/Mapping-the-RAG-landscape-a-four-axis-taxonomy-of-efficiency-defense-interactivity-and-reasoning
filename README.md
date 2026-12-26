# Mapping the RAG landscape: a four-axis taxonomy of efficiency, defense, interactivity, and reasoning

Meghana Sunil\*, V. Shravya\*, Shravan Venkatraman, P. R. Joe Dhanith (\*equal contribution)

*Artificial Intelligence Review*, volume 60, article 18 (2027). Published online 28 September 2026.

[Article](https://doi.org/10.1007/s10462-026-11715-2) | [PDF](paper/s10462-026-11715-2.pdf) | [LaTeX source](paper/)

This survey organizes Retrieval-Augmented Generation (RAG) research along four axes: efficiency, defense, interactivity, and reasoning. This repository contains the article, its LaTeX source, and links to the main papers on each axis.

<p align="center"><img src="paper/figures/RAGs-Classification-Updated.png" width="440" alt="The four axes of the taxonomy: compression and efficiency, defensive RAG, user-centric interaction, and complex reasoning"></p>

## Papers

### Compression and efficiency (RQ1)

- **Utility-cost optimization and query refinement:** [REINA](https://arxiv.org/abs/2203.08773), [RETRO](https://arxiv.org/abs/2112.04426), [Irrelevant context](https://arxiv.org/abs/2302.00093), [Prompt-guided retrieval](https://arxiv.org/abs/2305.17653), [RQ-RAG](https://arxiv.org/abs/2404.00610), [Stochastic RAG](https://arxiv.org/abs/2405.02816)
- **Structural compression and hierarchical retrieval:** [Structured pruning](https://arxiv.org/abs/2302.03773), [SANTA](https://arxiv.org/abs/2305.19912), [RAPTOR](https://arxiv.org/abs/2401.18059), [xRAG](https://arxiv.org/abs/2405.13792), [Superposition prompting](https://arxiv.org/abs/2404.06910), [HippoRAG](https://arxiv.org/abs/2405.14831)
- **Domain-adaptive and low-supervision retrieval:** [Promptagator](https://arxiv.org/abs/2209.11755), [UPRISE](https://arxiv.org/abs/2303.08518), [Generative retrieval](https://arxiv.org/abs/2305.05065), [Financial documents](https://arxiv.org/abs/2404.07221), [LegalBench-RAG](https://arxiv.org/abs/2408.10343), [Arabic semantic search](https://arxiv.org/abs/2403.18350), [ArabLegalEval](https://arxiv.org/abs/2408.07983), [Test generation](https://arxiv.org/abs/2409.12682)
- **Evaluation and toolkits:** [RAGAS](https://arxiv.org/abs/2309.15217), [RAGBench](https://arxiv.org/abs/2407.11005), [FlashRAG](https://arxiv.org/abs/2405.13576), [RAG Foundry](https://arxiv.org/abs/2408.02545), [RAGLAB](https://arxiv.org/abs/2408.11381)

### Defensive RAG (RQ2)

- **Filtering, reranking, and retrieval-aware critique:** [FILCO](https://arxiv.org/abs/2311.08377), [LLM reranking](https://arxiv.org/abs/2303.08559), [SELF-RAG](https://arxiv.org/abs/2310.11511), [RuleRAG](https://arxiv.org/abs/2410.22353)
- **Bias, fairness, and sociocultural safety:** [Medical QA bias](https://arxiv.org/abs/2503.15454), [ValuesRAG](https://arxiv.org/abs/2501.01031), [Trustworthiness survey](https://arxiv.org/abs/2409.10102), [Towards Fair RAG](https://arxiv.org/abs/2409.11598)
- **Privacy, leakage, and adversarial robustness:** [Fine-tuning vs. retrieval](https://arxiv.org/abs/2312.05934), [Privacy-aware RAG](https://arxiv.org/abs/2503.15548), [Privacy issues in RAG](https://arxiv.org/abs/2402.16893), [SAGE (synthetic data)](https://arxiv.org/abs/2406.14773), [RAGent](https://arxiv.org/abs/2409.07489), [BadRAG](https://arxiv.org/abs/2406.00083), [PoisonedRAG](https://arxiv.org/abs/2402.07867), [Opinion manipulation](https://arxiv.org/abs/2407.13757), [Jamming attacks](https://arxiv.org/abs/2406.05870), [RAG noise](https://arxiv.org/abs/2408.13533), [TrustRAG](https://arxiv.org/abs/2501.00879), [SafeRAG](https://arxiv.org/abs/2501.18636)
- **Verification and benchmarking:** [HaluEval](https://arxiv.org/abs/2305.11747), [Chain-of-verification](https://arxiv.org/abs/2410.05801), [Factual boundaries](https://arxiv.org/abs/2307.11019), [IRSC](https://arxiv.org/abs/2409.15763), [UDA](https://arxiv.org/abs/2406.15187), [BERGEN](https://arxiv.org/abs/2407.01102), [Face4RAG](https://arxiv.org/abs/2407.01080)

### Interactive, user-centric RAG (RQ3)

- **Intent clarification and information-seeking:** [Metaprompts](https://arxiv.org/abs/2102.07350), [ISEEQ](https://arxiv.org/abs/2112.07622), [GENREAD](https://arxiv.org/abs/2209.10063)
- **Personalization and dialogue-driven retrieval:** [RAST](https://arxiv.org/abs/2310.14503), [Chat-REC](https://arxiv.org/abs/2303.14524), [PersonaRAG](https://arxiv.org/abs/2407.09394), [Adaptive RAG for conversation](https://arxiv.org/abs/2407.21712), [Adaptive-RAG](https://arxiv.org/abs/2403.14403), [MemoCRS](https://arxiv.org/abs/2407.04960), [RAMO](https://arxiv.org/abs/2407.04925), [Math question answering](https://arxiv.org/abs/2310.03184), [Cross-lingual access](https://arxiv.org/abs/2310.13132)
- **Retriever-LLM alignment and agent architectures:** [Self-Debug](https://arxiv.org/abs/2304.05128), [Active RAG](https://arxiv.org/abs/2305.06983), [LLM-Embedder](https://arxiv.org/abs/2310.07554), [TableGPT](https://arxiv.org/abs/2307.08674), [MiniGPT-4](https://arxiv.org/abs/2304.10592), [mPLUG-Owl](https://arxiv.org/abs/2304.14178), [Preference gap](https://arxiv.org/abs/2401.06954), [RA-DIT](https://arxiv.org/abs/2310.01352), [RADA](https://arxiv.org/abs/2402.13482), [ERAGent](https://arxiv.org/abs/2405.06683), [IM-RAG](https://arxiv.org/abs/2405.13021), [Video libraries](https://arxiv.org/abs/2406.14938), [PromptBench](https://arxiv.org/abs/2312.07910)

### Complex reasoning (RQ4)

- **Structured and symbolic reasoning:** [Code summarization with GNNs](https://arxiv.org/abs/2006.05405), [REDCODER](https://arxiv.org/abs/2108.11601), [T-RAG](https://arxiv.org/abs/2203.16714), [Knowledge-graph dialogue](https://arxiv.org/abs/2305.18846), [G-Retriever](https://arxiv.org/abs/2402.07630), [GRAG](https://arxiv.org/abs/2405.16506)
- **Interleaved and iterative retrieval:** [IRCoT](https://arxiv.org/abs/2212.10509), [Tree of Clarifications](https://arxiv.org/abs/2310.14696), [GAR-meets-RAG](https://arxiv.org/abs/2310.20158), [Entailment-aware retrieval](https://arxiv.org/abs/2311.02616), [LLM+P](https://arxiv.org/abs/2304.11477), [Analogical reasoning](https://arxiv.org/abs/2212.09196), [Long-context retrieval](https://arxiv.org/abs/2310.03025), [PlanRAG](https://arxiv.org/abs/2406.12430), [InstructRetro](https://arxiv.org/abs/2310.07713), [GenGround](https://arxiv.org/abs/2406.14891), [Self-critique for multi-hop QA](https://arxiv.org/abs/2505.19112), [Multi-view retrieval](https://arxiv.org/abs/2404.12879), [Missing-information guidance](https://arxiv.org/abs/2404.14043), [DR-RAG](https://arxiv.org/abs/2406.07348), [RichRAG](https://arxiv.org/abs/2406.12566)
- **Domain-specific complex reasoning:** [Domain adaptation of RAG](https://arxiv.org/abs/2210.02627), [Reading-comprehension training](https://arxiv.org/abs/2309.09530), [MathPrompter](https://arxiv.org/abs/2303.05398), [Almanac](https://arxiv.org/abs/2303.01229), [Expert-level medical QA](https://arxiv.org/abs/2305.09617), [Preoperative instructions](https://arxiv.org/abs/2402.01733), [i-MedRAG](https://arxiv.org/abs/2408.00727), [CBR-RAG](https://arxiv.org/abs/2404.04302), [PaperQA](https://arxiv.org/abs/2312.07559), [FRAMES](https://arxiv.org/abs/2409.12941), [DomainRAG](https://arxiv.org/abs/2406.05654), [RAG for medicine benchmark](https://arxiv.org/abs/2402.13178), [Exam generation](https://arxiv.org/abs/2405.13622)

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

[CC BY-NC-ND 4.0](LICENSE). `paper/IEEEtran.cls` keeps its own license.
