# TECQA: Temporal Evidence Chain for Temporal Knowledge Graph Question Answering

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![ACL 2026](https://img.shields.io/badge/ACL%202026-Main%20Conference-blueviolet)](https://2026.aclweb.org/)

Official implementation of **TECQA**, accepted to **ACL 2026 Main Conference**.

🚧 **This code is currently under organization. Full code and documentation will be released soon.**

---

## 📖 Overview

**Paper**: "Temporal Evidence Chain for Temporal Knowledge Graph Question Answering with Large Language Models"

**Authors**: Shihao Liu, Xiaofei Zhou, Bo Wang, Geyuan Zhang

**Abstract**: Temporal Knowledge Graph Question Answering (TKGQA) aims to answer temporal questions using knowledge from Temporal Knowledge Graphs (TKGs). Existing LLM-based TKGQA methods typically utilize RAG-based or Agent-based paradigms, yet both struggle to construct reliable temporal evidence chains. To address these limitations, we propose TECQA, a framework designed to construct temporal evidence chains for LLM reasoning. Extensive experiments on MultiTQ and CronQuestions demonstrate that TECQA achieves state-of-the-art performance, outperforming strong baselines by 45.3% particularly on complex queries.

## 🏗️ Framework

TECQA operates in three consecutive stages:

1. **Structure-Guided Temporal Subgraph Construction** - Captures structural dependencies and intermediate reasoning paths
2. **Temporal Evidence Chain Construction** - Filters noise via K-NN temporal pruning and serializes by temporal proximity
3. **LLM Reasoning** - Generates answers from the coherent evidence chain

## 📁 Repository Structure (Coming Soon)

```
TECQA/
├── config.py
├── requirements.txt
├── src/
│   ├── main.py
│   ├── stage1_subgraph/
│   ├── stage2_evidence_chain/
│   ├── stage3_reasoning/
│   └── utils/
├── experiments/
└── prompts/
```

## 📝 Citation

```bibtex
@inproceedings{tecqa2026,
  title={Temporal Evidence Chain for Temporal Knowledge Graph Question Answering with Large Language Models},
  author={Liu, Shihao and Zhou, Xiaofei and Wang, Bo and Zhang, Geyuan},
  booktitle={Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics},
  year={2026}
}
```

## 📧 Contact

For questions and feedback, please open an issue on GitHub.
