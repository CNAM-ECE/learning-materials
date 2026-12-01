# Survey article

Manuscript of the survey *Network Calculus for Time-Sensitive Networking*, prepared in the IEEEtran journal format for *IEEE Communications Surveys & Tutorials*. It is part of the [Network Calculus Notes](../README.md) repository.

## Scope

The survey traces TSN from Audio Video Bridging to the current IEEE 802.1 standards, introduces deterministic network calculus, and reviews its use to bound delay and backlog under the main TSN mechanisms: the credit-based shaper (CBS), the time-aware shaper (TAS), asynchronous traffic shaping (ATS), frame preemption and cyclic queuing and forwarding (CQF), including the integration with wireline DetNet. The open-challenges section, still in outline, lists tightness versus scalability, joint scheduling and analysis, time synchronisation errors, multi-domain and wireless deterministic networks, dynamic reconfiguration and machine-learning-assisted analysis.

The research questions and the paper-by-paper analysis that feed the manuscript are kept in the [literature review spreadsheet](https://docs.google.com/spreadsheets/d/1jbG-N9UpTw_vmJzJUMY6U7wN4mEwk8g2QfGTYSZxOZc/edit?gid=442894160#gid=442894160). The articles read in detail are annotated in [`../ressource/`](../ressource/README.md), and the background theory is developed in the research notes of the [website](../website/README.md).

## Structure

```
article/
├── tsn-network-calculus-survey.tex   Manuscript
├── Reference.bib                     BibTeX database (IEEEtran style)
├── IEEEtran.cls                      IEEE document class
└── figures/
    ├── architecture/                 Architecture diagrams
    ├── authors/                      Biography photographs (1 in × 1.25 in)
    └── logo/                         ORCID icon
```

## Building the PDF

A TeX Live, MiKTeX or TinyTeX installation is required. `latexmk` runs `pdflatex` and `bibtex` as many times as needed:

```bash
cd article
latexmk -pdf tsn-network-calculus-survey.tex
latexmk -c           # remove auxiliary files, keep the PDF
```

Auxiliary files and the generated PDF are excluded from version control by the repository's `.gitignore`.
