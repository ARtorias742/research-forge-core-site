# LoRA: Low-Rank Adaptation of Large Language Models

- Paper: [2106.09685](https://arxiv.org/abs/2106.09685v2)
- Authors: Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen
- Published: 2021-06-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.2583
- Topics: Efficient LLMs, Language Models, Evaluation & Benchmarks, Systems & Efficiency

## Abstract

An important paradigm of natural language processing consists of large-scale pre-training on general domain data and adaptation to particular tasks or domains. As we pre-train larger models, full fine-tuning, which retrains all model parameters, becomes less feasible. Using GPT-3 175B as an example -- deploying independent instances of fine-tuned models, each with 175B parameters, is prohibitively expensive. We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks. Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times. LoRA performs on-par or better than fine-tuning in model quality on RoBERTa, DeBERTa, GPT-2, and GPT-3, despite having fewer trainable parameters, a higher training throughput, and, unlike adapters, no additional inference latency. We also provide an empirical investigation into rank-deficiency in language model adaptation, which sheds light on the efficacy of LoRA. We release a package that facilitates the integration of LoRA with PyTorch models and provide our implementations and model checkpoints for RoBERTa, DeBERTa, and GPT-2 at https://github.com/microsoft/LoRA.

## Summary (pipeline, original wording)

- **Problem:** An important paradigm of natural language processing consists of large-scale pre-training on general domain data and adaptation to particular tasks or domains.
- **Method:** We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks.
- **Key result:** Using GPT-3 175B as an example -- deploying independent instances of fine-tuned models, each with 175B parameters, is prohibitively expensive.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** GLUE
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2106.09685v2
- **Key numbers:**
  - 175 reported value (B) — Using GPT-3 175B as an example -- deploying independent instances of fine-tuned models, each with 175B parameters, is prohibitively expensive. (source: https://arxiv.org/abs/2106.09685v2)
  - 175 reported value (B) — Using GPT-3 175B as an example -- deploying independent instances of fine-tuned models, each with 175B parameters, is prohibitively expensive. (source: https://arxiv.org/abs/2106.09685v2)
  - 175 reported value (B) — Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times. (source: https://arxiv.org/abs/2106.09685v2)
  - 10 reported value — Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times. (source: https://arxiv.org/abs/2106.09685v2)
  - 000 reported value — Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times. (source: https://arxiv.org/abs/2106.09685v2)

## Buildability

- Method family: lora
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: As we pre-train larger models, full fine-tuning, which retrains all model parameters, becomes less feasible.; We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of train; Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times.; We also provide an empirical investigation into rank-deficiency in language model adaptation, which sheds light on the efficacy of LoRA.; We release a package that facilitates the integration of LoRA with PyTorch models and provide our implementations and model checkpoints for RoBERTa, DeBERTa, and GPT-2 at https://github.com/microsoft/LoRA.
- Inputs: paper abstract and metadata; dataset: GLUE
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2106-09685/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2106-09685/index.md#reproduction-report)

```python
"""Generic scaffold for LoRA: Low-Rank Adaptation of Large Language Models.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2106.09685"
PAPER_URL = "https://arxiv.org/abs/2106.09685v2"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
