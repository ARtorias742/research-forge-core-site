# An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale

- Paper: [2010.11929](https://arxiv.org/abs/2010.11929v2)
- Authors: Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg Heigold, Sylvain Gelly, Jakob Uszkoreit, Neil Houlsby
- Published: 2020-10-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.2109
- Topics: Computer Vision, Evaluation & Benchmarks

## Abstract

While the Transformer architecture has become the de-facto standard for natural language processing tasks, its applications to computer vision remain limited. In vision, attention is either applied in conjunction with convolutional networks, or used to replace certain components of convolutional networks while keeping their overall structure in place. We show that this reliance on CNNs is not necessary and a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks. When pre-trained on large amounts of data and transferred to multiple mid-sized or small image recognition benchmarks (ImageNet, CIFAR-100, VTAB, etc.), Vision Transformer (ViT) attains excellent results compared to state-of-the-art convolutional networks while requiring substantially fewer computational resources to train.

## Summary (pipeline, original wording)

- **Problem:** While the Transformer architecture has become the de-facto standard for natural language processing tasks, its applications to computer vision remain limited.
- **Method:** We show that this reliance on CNNs is not necessary and a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks.
- **Key result:** When pre-trained on large amounts of data and transferred to multiple mid-sized or small image recognition benchmarks (ImageNet, CIFAR-100, VTAB, etc.), Vision Transformer (ViT) attains excellent results compared to state-of-the-art convolutional networks while requiring substantially fewer computational resources to train.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** While the Transformer architecture has become the de-facto standard for natural language processing tasks, its applications to computer vision remain limited.
- **Datasets:** CIFAR-10, CIFAR-100, ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2010.11929v2
- **Key numbers:**
  - 100 reported value — When pre-trained on large amounts of data and transferred to multiple mid-sized or small image recognition benchmarks (ImageNet, CIFAR-100, VTAB, etc.), Vision Transformer (ViT) attains excellent resu (source: https://arxiv.org/abs/2010.11929v2)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that this reliance on CNNs is not necessary and a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks.
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: CIFAR-100; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2010-11929/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2010-11929/index.md#reproduction-report)

```python
"""Generic scaffold for An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2010.11929"
PAPER_URL = "https://arxiv.org/abs/2010.11929v2"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
