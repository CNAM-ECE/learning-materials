# Annotated articles

Articles and standards documents read for the research notes and the survey, kept as annotated PDF files. It is part of the [Network Calculus Notes](../README.md) repository. The *From the articles* sections of the [website](../website/README.md) posts expand these annotations, and the [survey article](../article/README.md) cites them.

## Annotation convention

Every paragraph that carries an argument receives one margin note, in blue Helvetica, that restates its idea in a few words. Key phrases inside the paragraph are highlighted, and from the AI-related articles onwards the highlight colour states the role of the phrase:

| Colour | Role of the highlighted phrase |
| :--- | :--- |
| Yellow | Problem statement or claim |
| Green | Contribution or method |
| Blue | Definition or concept |
| Pink | Result or number |
| Red | Limitation, cost or caveat |

Reference lists, acknowledgements and author biographies are not annotated.

In `dl-tsn-scheduler.pdf`, two pages are inserted after page 3 ("13 + 2" pages in the table below). The first shows the building blocks of a graph neural network (message, aggregate, update, propagate) and maps them to Eqs. (1)–(4) of Section 3.1. The second shows the gated recurrent unit (GRU) cell of the GGNN and maps its gates to Eqs. (6)–(10). It also notes that the paper's text swaps the names of the reset and update gates. The figures are taken from G. Futia, "Understanding the Building Blocks of Graph Neural Networks (Intro)", *TDS Archive*, and A. Gupta, "All about Gated Recurrent Units (GRUs)", *Medium*; neither page is part of the article.

## Contents

| File | Article | Pages | Margin notes |
| :--- | :--- | ---: | ---: |
| `tsn for automation.pdf` | L. Lo Bello, W. Steiner, "A Perspective on IEEE Time-Sensitive Networking for Industrial Communication and Automation Systems," *Proceedings of the IEEE*, vol. 107, no. 6, 2019. [DOI](https://doi.org/10.1109/JPROC.2019.2905334) | 25 | 186 |
| `tsn in distributed sys.pdf` | V. Gavriluţ, A. Pruski, M. S. Berger, "Constructive or Optimized: An Overview of Strategies to Design Networks for Time-Critical Applications," *ACM Computing Surveys*, vol. 55, no. 3, 2022. [DOI](https://doi.org/10.1145/3501294) | 35 | 164 |
| `tsn survey.pdf` | C. Xue, T. Zhang, Y. Zhou, M. Nixon, A. Loveless, S. Han, "Real-Time Scheduling for 802.1Qbv Time-Sensitive Networking (TSN): A Systematic Review and Experimental Study," arXiv:2305.16772, 2023. [arXiv](https://arxiv.org/abs/2305.16772) | 24 | 155 |
| `desnet vs tsn.pdf` | X. Yang, D. Scholz, M. Helm, "Deterministic Networking (DetNet) vs Time Sensitive Networking (TSN)," Seminar IITM SS 19, TU Munich, 2019. [DOI](https://doi.org/10.2313/NET-2019-10-1_15) | 6 | 53 |
| `deterministic networking architecture.pdf` | N. Finn, P. Thubert, B. Varga, J. Farkas, *Deterministic Networking Architecture*, RFC 8655, 2019. [RFC Editor](https://www.rfc-editor.org/rfc/rfc8655) | 38 | 170 |
| `gnn-nc.pdf` | F. Geyer, S. Bondorf, "DeepTMA: Predicting Effective Contention Models for Network Calculus using Graph Neural Networks," IEEE INFOCOM, 2019. [arXiv](https://arxiv.org/abs/1911.10522) | 9 | 79 |
| `dl-tsn-scheduler.pdf` | F. Geyer, S. Bondorf, "Graph-based Deep Learning for Fast and Tight Network Calculus Analyses," *IEEE Transactions on Network Science and Engineering*, 2021. [Preprint](https://www.net.in.tum.de/fileadmin/bibtex/publications/papers/geyer2020tnse-preprint.pdf) | 13 + 2 | 97 |
| `rl-tsn-scheduler.pdf` | X. He, X. Zhuge, F. Dang, W. Xu, Z. Yang, "DeepScheduler: Enabling Flow-Aware Scheduling in Time-Sensitive Networking," IEEE INFOCOM, 2023. [Project page](https://people.gix.tsinghua.edu.cn/dangfan/publication/infocom23-deep-scheduler/) | 10 | 93 |

## Reading of the AI-related articles

The last three articles address the use of learning in deterministic networking, the subject of research question RQ-L5 in the literature review.

- **DeepTMA** (`gnn-nc.pdf`) and its journal extension (`dl-tsn-scheduler.pdf`) keep network calculus in control: a graph neural network predicts which tandem decomposition the Tandem Matching Analysis (TMA) should use, and the bound is then computed by the analysis itself, so it remains provably valid. The prediction replaces the exhaustive search over 2^(n−1) decompositions per tandem, with a relative error to TMA below 6 % (conference version) and 12 % (journal version), and execution times up to four orders of magnitude shorter. The journal version also uses the prediction for arrival bounding and shows that the service rate is the feature that drives the choice of cuts. Despite its file name, `dl-tsn-scheduler.pdf` is not a scheduler.
- **DeepScheduler** (`rl-tsn-scheduler.pdf`) learns, with deep reinforcement learning, which flow to schedule next and on which route for IEEE 802.1Qbv; time slots are then assigned by an earliest-valid-slot rule inside the centralised network configuration (CNC). It is fast and improves schedulability, but it gives no formal delay bound and generalises poorly to networks larger than those seen in training.

The contrast between the two approaches, learning a decision inside a formal analysis versus learning the configuration itself, is the main point carried into the survey.
