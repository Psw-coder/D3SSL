# D3SSL

**Decoupled Diffusion with Spectral Alignment for Decentralized Semi-Supervised Learning**

Shuwei Peng, Xunhao Jiang, Xinyang Liu, Jiayan Xu, Aiwen Jiang, Yuxing Tian, Yichen Li, Xiaoyu Mo, and Bo Liu

The D3SSL implementation will be made publicly available in this repository.

## Method

D3SSL addresses decentralized semi-supervised learning under extreme label scarcity and heterogeneous client data. Clients collaboratively train an unconditional diffusion model to build a label-independent consensus data space. Spectral space alignment assigns pseudo-labels at the cluster level, a neighbor-based filter checks their reliability, and sample-utility aggregation adjusts the weights of neighboring models.

![D3SSL framework showing the consensus data space, spectral space alignment, and sample-utility aggregation](assets/d3ssl-framework.png)

*Figure 2 from the paper. D3SSL follows a decouple-then-align learning process.*

## Benchmark results

Selected results from Table 1 at the lowest labeled-data ratio for each dataset. Values are mean classification accuracy (%) ± standard deviation across clients. Smaller Dirichlet α indicates greater client data heterogeneity.

| Dataset | Labeled data | α | SemiDFL | D3SSL |
| --- | ---: | ---: | ---: | ---: |
| Fashion-MNIST | 0.02% | 10 | 47.44 ± 0.05 | **51.44 ± 3.69** |
| SVHN | 0.2% | 10 | 32.21 ± 0.12 | **52.07 ± 2.84** |
| CIFAR-10 | 0.2% | 10 | 25.47 ± 0.16 | **63.96 ± 1.05** |
| Fashion-MNIST | 0.02% | 0.1 | 33.05 ± 0.46 | **45.83 ± 0.53** |
| SVHN | 0.2% | 0.1 | 20.55 ± 0.51 | **42.21 ± 5.07** |
| CIFAR-10 | 0.2% | 0.1 | 14.41 ± 0.17 | **58.45 ± 2.61** |

[Download the full Table 1 results as CSV](results/table1.csv). The labeled-ratio field is empty for DFL-UR, which uses fully labeled data and has one result per dataset and α setting.
