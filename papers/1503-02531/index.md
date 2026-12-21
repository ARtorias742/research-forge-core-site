# Distilling the Knowledge in a Neural Network

- Paper: [1503.02531](https://arxiv.org/abs/1503.02531v1)
- Authors: Geoffrey Hinton, Oriol Vinyals, Jeff Dean
- Published: 2015-03-09 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.0878
- Topics: Retrieval & RAG, Efficient LLMs

## Abstract

A very simple way to improve the performance of almost any machine learning algorithm is to train many different models on the same data and then to average their predictions. Unfortunately, making predictions using a whole ensemble of models is cumbersome and may be too computationally expensive to allow deployment to a large number of users, especially if the individual models are large neural nets. Caruana and his collaborators have shown that it is possible to compress the knowledge in an ensemble into a single model which is much easier to deploy and we develop this approach further using a different compression technique. We achieve some surprising results on MNIST and we show that we can significantly improve the acoustic model of a heavily used commercial system by distilling the knowledge in an ensemble of models into a single model. We also introduce a new type of ensemble composed of one or more full models and many specialist models which learn to distinguish fine-grained classes that the full models confuse. Unlike a mixture of experts, these specialist models can be trained rapidly and in parallel.

## Summary (pipeline, original wording)

- **Problem:** A very simple way to improve the performance of almost any machine learning algorithm is to train many different models on the same data and then to average their predictions.
- **Method:** Caruana and his collaborators have shown that it is possible to compress the knowledge in an ensemble into a single model which is much easier to deploy and we develop this approach further using a different compression technique.
- **Key result:** A very simple way to improve the performance of almost any machine learning algorithm is to train many different models on the same data and then to average their predictions.
- **Claimed novelty:** We also introduce a new type of ensemble composed of one or more full models and many specialist models which learn to distinguish fine-grained classes that the full models confuse.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1503.02531v1

## Buildability

- Method family: retrieval
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: deploy, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: A very simple way to improve the performance of almost any machine learning algorithm is to train many different models on the same data and then to average their predictions.; Caruana and his collaborators have shown that it is possible to compress the knowledge in an ensemble into a single model which is much easier to deploy and we develop this approach further using a different compression ; We achieve some surprising results on MNIST and we show that we can significantly improve the acoustic model of a heavily used commercial system by distilling the knowledge in an ensemble of models into a single model.; We also introduce a new type of ensemble composed of one or more full models and many specialist models which learn to distinguish fine-grained classes that the full models confuse.
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
