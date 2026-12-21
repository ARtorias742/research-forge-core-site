# BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding

- Paper: [1810.04805](https://arxiv.org/abs/1810.04805v2)
- Authors: Jacob Devlin, Ming-Wei Chang, Kenton Lee, Kristina Toutanova
- Published: 2018-10-11 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.0878
- Topics: Efficient LLMs, Evaluation & Benchmarks

## Abstract

We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers. Unlike recent language representation models, BERT is designed to pre-train deep bidirectional representations from unlabeled text by jointly conditioning on both left and right context in all layers. As a result, the pre-trained BERT model can be fine-tuned with just one additional output layer to create state-of-the-art models for a wide range of tasks, such as question answering and language inference, without substantial task-specific architecture modifications. BERT is conceptually simple and empirically powerful. It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absolute improvement), SQuAD v1.1 question answering Test F1 to 93.2 (1.5 point absolute improvement) and SQuAD v2.0 Test F1 to 83.1 (5.1 point absolute improvement).

## Summary (pipeline, original wording)

- **Problem:** We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers.
- **Method:** We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers.
- **Key result:** It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absolute improvement), SQuAD v1.1 question answering Test F1 to 93.2 (1.5 point absolute improvement) and SQuAD v2.0 Test F1 to 83.1 (5.1 point absolute improvement).
- **Claimed novelty:** We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** GLUE, SQuAD
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1810.04805v2
- **Key numbers:**
  - 80.5 reported value (%) — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)
  - 7.7 reported value (%) — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)
  - 86.7 reported value (%) — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)
  - 4.6 reported value (%) — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)
  - 93.2 reported value — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)
  - 1.5 reported value — It obtains new state-of-the-art results on eleven natural language processing tasks, including pushing the GLUE score to 80.5% (7.7% point absolute improvement), MultiNLI accuracy to 86.7% (4.6% absol (source: https://arxiv.org/abs/1810.04805v2)

## Buildability

- Method family: attention
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers.; Unlike recent language representation models, BERT is designed to pre-train deep bidirectional representations from unlabeled text by jointly conditioning on both left and right context in all layers.
- Inputs: paper abstract and metadata; dataset: GLUE; dataset: SQuAD
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
