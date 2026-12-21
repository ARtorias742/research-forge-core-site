# Denoising Diffusion Probabilistic Models

- Paper: [2006.11239](https://arxiv.org/abs/2006.11239v2)
- Authors: Jonathan Ho, Ajay Jain, Pieter Abbeel
- Published: 2020-06-19 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #4 · Score: 0.2069
- Topics: Generative Models, Theory, Efficient LLMs, Evaluation & Benchmarks

## Abstract

We present high quality image synthesis results using diffusion probabilistic models, a class of latent variable models inspired by considerations from nonequilibrium thermodynamics. Our best results are obtained by training on a weighted variational bound designed according to a novel connection between diffusion probabilistic models and denoising score matching with Langevin dynamics, and our models naturally admit a progressive lossy decompression scheme that can be interpreted as a generalization of autoregressive decoding. On the unconditional CIFAR10 dataset, we obtain an Inception score of 9.46 and a state-of-the-art FID score of 3.17. On 256x256 LSUN, we obtain sample quality similar to ProgressiveGAN. Our implementation is available at https://github.com/hojonathanho/diffusion

## Summary (pipeline, original wording)

- **Problem:** We present high quality image synthesis results using diffusion probabilistic models, a class of latent variable models inspired by considerations from nonequilibrium thermodynamics.
- **Method:** We present high quality image synthesis results using diffusion probabilistic models, a class of latent variable models inspired by considerations from nonequilibrium thermodynamics.
- **Key result:** On the unconditional CIFAR10 dataset, we obtain an Inception score of 9.46 and a state-of-the-art FID score of 3.17.
- **Claimed novelty:** Our best results are obtained by training on a weighted variational bound designed according to a novel connection between diffusion probabilistic models and denoising score matching with Langevin dynamics, and our models naturally admit a progressive lossy decompression scheme that can be interpreted as a generalization of autoregressive decoding.
- **Confidence:** 0.949
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CIFAR10
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2006.11239v2
- **Key numbers:**
  - 9.46 reported value — On the unconditional CIFAR10 dataset, we obtain an Inception score of 9.46 and a state-of-the-art FID score of 3.17. (source: https://arxiv.org/abs/2006.11239v2)
  - 3.17 reported value — On the unconditional CIFAR10 dataset, we obtain an Inception score of 9.46 and a state-of-the-art FID score of 3.17. (source: https://arxiv.org/abs/2006.11239v2)
  - 256 reported value — On 256x256 LSUN, we obtain sample quality similar to ProgressiveGAN. (source: https://arxiv.org/abs/2006.11239v2)

## Buildability

- Method family: diffusion_sampler
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present high quality image synthesis results using diffusion probabilistic models, a class of latent variable models inspired by considerations from nonequilibrium thermodynamics.; Our best results are obtained by training on a weighted variational bound designed according to a novel connection between diffusion probabilistic models and denoising score matching with Langevin dynamics, and our model; On the unconditional CIFAR10 dataset, we obtain an Inception score of 9.46 and a state-of-the-art FID score of 3.17.; On 256x256 LSUN, we obtain sample quality similar to ProgressiveGAN.
- Inputs: paper abstract and metadata; dataset: CIFAR10
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
