# Network Calculus Notes

Learning materials for the doctoral thesis *Certified Dynamic Reconfiguration of Time-Sensitive Networks: Online Admission Control under Worst-Case Determinism Guarantees* (LyRIDS, ECE × CEDRIC, Cnam). The repository is a companion to [CNAM-ECE/network-calculus](https://github.com/CNAM-ECE/network-calculus) [7].

## Introduction

Time-Sensitive Networking (TSN) guarantees worst-case latency only for a configuration that has been fixed and verified offline. Reconfiguring such a network online, to admit new flows, migrate existing ones or recover from a link fault, requires a fast and sound argument that every admitted flow still meets its deadline. Deterministic network calculus provides that argument [1, 2]: from an upper envelope on what each flow may send (the *arrival curve*) and a lower envelope on what each network element guarantees (the *service curve*), it derives delay and backlog bounds that hold for every admissible trajectory.

The material is organised in three parts. The **website** develops the theory from the min-plus algebra to its use as a certificate for TSN reconfiguration, in a sequence of research notes, and records the doctoral training. The **article** is the survey manuscript that consolidates this reading. The **ressource** folder holds the articles read for both, annotated paragraph by paragraph. The state of the art is tracked in a shared [literature review spreadsheet](https://docs.google.com/spreadsheets/d/1jbG-N9UpTw_vmJzJUMY6U7wN4mEwk8g2QfGTYSZxOZc/edit?gid=442894160#gid=442894160), which states the research questions and records, for each paper, its venue, TSN mechanism, network view and use of artificial intelligence.

## Repository structure

```
├── article/        Survey manuscript (LaTeX, IEEEtran journal class)        → article/README.md
├── ressource/      Annotated articles (PDF, highlights and margin notes)    → ressource/README.md
├── website/        Docusaurus site: research notes, doctoral training,     → website/README.md
│                   reference pages, React components and site configuration
└── .github/        GitHub Actions workflow that builds and deploys website/
```

| Part | Content | Documentation |
| :--- | :--- | :--- |
| Survey article | Manuscript for *IEEE Communications Surveys & Tutorials* on network calculus for TSN | [article/README.md](article/README.md) |
| Annotated articles | Eight articles and standards documents with colour-coded highlights and one margin note per paragraph | [ressource/README.md](ressource/README.md) |
| Website | Research understanding (42 posts in six topics), doctoral training, reference pages | [website/README.md](website/README.md) |

The website is published at <https://cnam-ece.github.io/learning-materials/>. It is rebuilt and deployed by `.github/workflows/deploy.yml` on every push to `main`.

## References

1. J.-Y. Le Boudec, P. Thiran, *Network Calculus: A Theory of Deterministic Queuing Systems for the Internet*, LNCS 2050, Springer, 2001. [Online edition](https://leboudec.github.io/netcal/)
2. A. Bouillard, M. Boyer, E. Le Corronc, *Deterministic Network Calculus: From Theory to Practical Implementation*, Wiley-ISTE, 2018.
3. N. Sertbaş Bülbül, D. Ergenç, M. Fischer, "Towards SDN-based Dynamic Path Reconfiguration for Time Sensitive Networking," IEEE/IFIP NOMS 2022. [IEEE Xplore](https://ieeexplore.ieee.org/document/9789890)
4. M. Boyer, R. Henia, "Designing a Resilient Time-Aware Shaper Configuration for TSN," Ethernet & IP @ Automotive Technology Day, 2025. [Slides](https://standards.ieee.org/wp-content/uploads/2025/10/D1_09_Marc-Boyer-TSN-reconfiguration.pdf)
5. TSF Technology, "Migration vers TSN : guide pratique." [Link](https://tsf-technology.com/fr/ressources/guides-techniques/migration-tsn-guide-pratique)
6. Lectures: J.-Y. Le Boudec, *Networks and Calculus*, EPFL IC [YouTube](https://www.youtube.com/watch?v=NpoqqPM4LYA); LCA2 EPFL, *An Introduction to Network Calculus* [YouTube](https://www.youtube.com/watch?v=ABQ327BTc_o); LINCS, *Network Calculus: Guaranteed performance analysis in networks* [YouTube](https://www.youtube.com/watch?v=1funUBUL2II).
7. CNAM-ECE, *Certified Admission Control for TSN*. [CNAM-ECE/network-calculus](https://github.com/CNAM-ECE/network-calculus)

References specific to each part are listed in its own README.
