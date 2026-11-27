# Jianmin Yang

First-year M.S. student in Computer Science at the **University of Science and Technology of China (USTC)**.  
My research focuses on **LLM Agent Memory** — building long-term, evidence-grounded hierarchical memory systems for autonomous agents.

[![Homepage](https://img.shields.io/badge/Homepage-jianminya.github.io-1f2937?style=flat-square)](https://jianminya.github.io/)
[![Email](https://img.shields.io/badge/Email-yjm220323%40mail.ustc.edu.cn-0f766e?style=flat-square)](mailto:yjm220323@mail.ustc.edu.cn)

---

## Research Interests

- **Long-Term Agent Memory**: Episodic-event hierarchical representation, temporal consistency, and memory consolidation for multi-session LLM agents.
- **Evidence-Grounded Retrieval**: Hybrid lexical–semantic retrieval, reranking, and provenance-preserving context assembly.
- **Agent Evaluation & Benchmarks**: Reproducible benchmarking and leaderboard-scale memory services.

---

## Selected Publication

### E²-Mem: An Episodic-Event Hierarchical Memory Framework for Long-Term Web-Based LLM Agents
*Accepted at **WISE 2026*** · [Code](https://github.com/jianminYa/e2mem) · [Interactive Demo](https://jianminya.github.io/e2mem/)

- Organizes long-horizon conversations into an **episode–event hierarchy**, preserving local conversational context while retaining fine-grained, answer-supporting evidence.
- Combines hybrid lexical–semantic episode recall with child-event expansion and reranking, achieving **0.7409 LLM Judge** and **0.8987 Hit@k** on LoCoMo (Categories 1–4).

---

## Featured Project

### [E²-Mem Evidence Anchor (v2.6.3)](https://github.com/jianminYa/e2mem-aml-public)
*Evaluated on the [Agent Memory Leaderboard (AML 2026)](https://agentmemoryleaderboard.ai/)*

- Open-source memory service featuring a **tri-tier representation** (atomic events, thematic episodes, verbatim raw turns) and **Evidence Anchor Retrieval** (dense + BM25 + RRF).
- Incorporates **Atomic PairGuard** for multi-session temporal consistency, modality-aware token budgeting, and privacy redaction for production deployment.

---

## Contact

- **Email**: [yjm220323@mail.ustc.edu.cn](mailto:yjm220323@mail.ustc.edu.cn)
- **Website**: [https://jianminya.github.io](https://jianminya.github.io/)
