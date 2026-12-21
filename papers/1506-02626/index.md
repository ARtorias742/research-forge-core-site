# Learning both Weights and Connections for Efficient Neural Networks

- Paper: [1506.02626](https://arxiv.org/abs/1506.02626v3)
- Authors: Song Han, Jeff Pool, John Tran, William J. Dally
- Published: 2015-06-08 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.0812
- Topics: Computer Vision, Efficient LLMs, Retrieval & RAG, Systems & Efficiency

## Abstract

Neural networks are both computationally intensive and memory intensive, making them difficult to deploy on embedded systems. Also, conventional networks fix the architecture before training starts; as a result, training cannot improve the architecture. To address these limitations, we describe a method to reduce the storage and computation required by neural networks by an order of magnitude without affecting their accuracy by learning only the important connections. Our method prunes redundant connections using a three-step method. First, we train the network to learn which connections are important. Next, we prune the unimportant connections. Finally, we retrain the network to fine tune the weights of the remaining connections. On the ImageNet dataset, our method reduced the number of parameters of AlexNet by a factor of 9x, from 61 million to 6.7 million, without incurring accuracy loss. Similar experiments with VGG-16 found that the number of parameters can be reduced by 13x, from 138 million to 10.3 million, again with no loss of accuracy.

## Summary (pipeline, original wording)

- **Problem:** Neural networks are both computationally intensive and memory intensive, making them difficult to deploy on embedded systems.
- **Method:** First, we train the network to learn which connections are important.
- **Key result:** Also, conventional networks fix the architecture before training starts; as a result, training cannot improve the architecture.
- **Claimed novelty:** First, we train the network to learn which connections are important.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** To address these limitations, we describe a method to reduce the storage and computation required by neural networks by an order of magnitude without affecting their accuracy by learning only the important connections.; Finally, we retrain the network to fine tune the weights of the remaining connections.
- **Datasets:** ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1506.02626v3
- **Key numbers:**
  - 61 reported value — On the ImageNet dataset, our method reduced the number of parameters of AlexNet by a factor of 9x, from 61 million to 6.7 million, without incurring accuracy loss. (source: https://arxiv.org/abs/1506.02626v3)
  - 6.7 reported value — On the ImageNet dataset, our method reduced the number of parameters of AlexNet by a factor of 9x, from 61 million to 6.7 million, without incurring accuracy loss. (source: https://arxiv.org/abs/1506.02626v3)
  - 16 reported value — Similar experiments with VGG-16 found that the number of parameters can be reduced by 13x, from 138 million to 10.3 million, again with no loss of accuracy. (source: https://arxiv.org/abs/1506.02626v3)
  - 13 reported value (x) — Similar experiments with VGG-16 found that the number of parameters can be reduced by 13x, from 138 million to 10.3 million, again with no loss of accuracy. (source: https://arxiv.org/abs/1506.02626v3)
  - 138 reported value — Similar experiments with VGG-16 found that the number of parameters can be reduced by 13x, from 138 million to 10.3 million, again with no loss of accuracy. (source: https://arxiv.org/abs/1506.02626v3)
  - 10.3 reported value — Similar experiments with VGG-16 found that the number of parameters can be reduced by 13x, from 138 million to 10.3 million, again with no loss of accuracy. (source: https://arxiv.org/abs/1506.02626v3)

## Buildability

- Method family: retrieval
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address these limitations, we describe a method to reduce the storage and computation required by neural networks by an order of magnitude without affecting their accuracy by learning only the important connections.; Our method prunes redundant connections using a three-step method.; First, we train the network to learn which connections are important.; Next, we prune the unimportant connections.; Finally, we retrain the network to fine tune the weights of the remaining connections.; On the ImageNet dataset, our method reduced the number of parameters of AlexNet by a factor of 9x, from 61 million to 6.7 million, without incurring accuracy loss.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
