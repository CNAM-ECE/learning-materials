# Website

Source of the [Docusaurus](https://docusaurus.io) site published at <https://cnam-ece.github.io/learning-materials/>. It is part of the [Network Calculus Notes](../README.md) repository: the site develops the theory behind the [survey article](../article/README.md) and draws its *From the articles* sections from the [annotated articles](../ressource/README.md).

## Sections

| Section | Route | Source | Content |
| :--- | :--- | :--- | :--- |
| Research understanding | `/blog` | `blog/` | 42 posts in six topics, listed below. Posts on a standard end with a *From the articles* section built from the margin notes on the PDF files in `../ressource/` |
| Doctoral training | `/doctoral-training` | `doctoral-training/` | The thirteen 2026–2027 ED SMI courses grouped by theme, with hours and session notes |
| Reference | `/reference` | `docs/` | Notation and results, abbreviations, TSN glossary, annotated resources |

## Structure

```
website/
├── blog/                         Research understanding posts (MDX, KaTeX), authors.yml, tags.yml
├── doctoral-training/            Doctoral training: catalogue (index.md) and one page per course
├── docs/                         Reference: about, notation, abbreviations, glossary, resources
├── src/
│   ├── components/               BoundsFigure, Diagram (SVG kit), figures/, HomepageFeatures, ...
│   ├── data/                     researchUnderstanding.ts (blog sidebar topics), abbreviations.ts
│   ├── theme/                    Swizzled blog layout and sidebar, grouped by topic instead of by year
│   ├── css/                      Theme and KaTeX styles
│   └── pages/                    Home page
├── static/img/                   Logo, favicon, commons/ (figures), notes/ and doctoral-training/ (scans)
├── docusaurus.config.ts          Site configuration: blog, two docs instances, remark-math, rehype-katex
├── sidebars.ts                   Reference sidebar
├── sidebarsDoctoralTraining.ts   Doctoral training sidebar, grouped by theme
├── package.json, pnpm-lock.yaml  Dependencies (pnpm)
└── tsconfig.json                 TypeScript configuration for the type check
```

A post appears in the sidebar under the topic and section that list its slug in `src/data/researchUnderstanding.ts`; a post whose slug is not listed falls into *Other*.

## Research understanding

| Topic | Post | Content |
| :--- | :--- | :--- |
| Deterministic networks | Determinism: from OSI and TCP/IP to TSN | Determinism, the seven OSI and four TCP/IP layers, why Ethernet is best effort, IT/OT convergence, what TSN adds |
| Deterministic networks | Why deterministic guarantees? | Average versus worst case; why measurement cannot certify TSN |
| Deterministic networks | Deterministic networking | Deterministic service, requirements, the three techniques, what each layer provides, IntServ and DiffServ, SDN |
| Network calculus | Min-plus algebra | Cumulative functions, convolution, deconvolution, sub-additive closure |
| Network calculus | Arrival curves | Token bucket, staircase, good arrival curves, greedy shapers |
| Network calculus | Service curves | Min-plus and strict service curves, rate-latency, TAS window |
| Network calculus | The three fundamental bounds | Delay, backlog, output arrival curve; worked example |
| Network calculus | Concatenation | End-to-end service curve; pay bursts only once |
| Network calculus | Aggregate multiplexing | Blind, FIFO, static-priority residual service; TFA versus path-based analyses |
| Network calculus | Packetizers and greedy shapers | The packetizer and its effect on bounds, fluid and packetised greedy shapers, why re-shaping costs no worst-case delay |
| Network calculus | Max-plus view and interleaved regulators | Pseudo-inverses, arrival curves on packet dates, the interleaved regulator behind IEEE 802.1Qcr ATS |
| Network calculus | Per-class FIFO networks | Burstiness cascades, the ring example as a fixed point, stability of FIFO networks |
| Network calculus | Clock non-idealities | Why bounds computed with perfect clocks can fail; change-of-clock inequalities |
| Network calculus | ATM and MPLS | GCRA as an arrival curve, VBR worked example, LSPs and aggregates, then and now |
| IEEE 802.1 | IEEE 802.1 and the TSN task group | Organisation, AVB to TSN, naming rules, tiers of standards, process |
| IEEE 802.1 | Base standards, amendments and revisions | Kinds of projects, development process, 802.1Q editions and roll-ups, maintenance, grouping |
| IEEE 802.1 | The IEEE 802.1Q bridge | Control and data planes, data-plane actions, forwarding process (802.1Q clause 8.6), topology layers |
| IEEE 802.1 | RSTP | Spanning tree, port roles and states, proposal/agreement, what reconvergence means for bounds |
| IEEE 802.1 | MSTP | MST regions and instances, one BPDU with an MD5 digest, a region seen as one bridge |
| IEEE 802.1 | SPB (802.1aq) | IS-IS link state, SPBV and SPBM, equal-cost trees, failure recovery |
| IEEE 802.1 | Path control (802.1Qca) | Explicit trees, PCE and PCA, five control modes, disjoint paths for FRER |
| IEEE 802.1 | MRP and MVRP | Declarations and registrations, VLAN registration, MMRP and MSRP |
| IEEE 802.1 | SRP (802.1Qat) | Talker advertise and listener ready, advertise fields, AVB domains |
| IETF | IETF DetNet | Charter, RFC 8655 sub-layers, node types, planes, DetNet over TSN |
| TSN | The TSN toolbox | Each TSN mechanism and the stage of the 802.1Q bridge it extends |
| TSN | IEEE 802.1AS | gPTP, grandmaster election, peer delay, synchronisation error in schedules |
| TSN | Credit-Based Shaper | Credit rules, AVB classes, limits of the 802.1BA formula |
| TSN | Time-Aware Shaper | Gates, GCL, guard band, scheduling models and lessons from 17 methods |
| TSN | IEEE 802.3br | MAC Merge sublayer, verification, mPacket formats, hold and release |
| TSN | IEEE 802.1Qbu | Express and preemptable status per class, preemption with scheduled traffic, worst-case blocking |
| TSN | Cyclic Queuing and Forwarding | PSFP and TAS jointly configured; cycle-time condition |
| TSN | Asynchronous Traffic Shaping | Per-stream token buckets, queue allocation rules, shaper-to-shaper segments |
| TSN | Per-Stream Filtering and Policing | Stream identification, filter, gate, MEF 10.3 meter |
| TSN | Frame Replication and Elimination | FRER functions, recovery algorithms, burst after merging |
| TSN | Stream reservation | SRP, RAP, information for local bounds, the per-class bound |
| TSN | Network calculus for TSN shapers | TAS, CBS, ATS, PSFP, FRER; analysis tools |
| TSN (profiles) | IEEE 802.1BA | What a profile is; AVB goals, base standards and plug-and-play operation |
| TSN (profiles) | IEEE 802.1CM | Fronthaul, functional splits, Profiles A and B |
| TSN (profiles) | IEC/IEEE 60802 | Industrial requirements, IA-station, conformance classes, common resource management |
| TSN (profiles) | IEEE 802.1DG | Automotive PHYs, what TSN brings to vehicles, how the profile was written |
| SDN | SDN and TSN configuration | SDN planes, 802.1Qcc models, what the CNC computes, central versus decentralised |
| SDN | Dynamic reconfiguration | SDN path migration, resilient TAS schedules, certified admission gate |

The **Reference** section collects the notation sheet, the abbreviations, a TSN glossary and an annotated list of the lectures and articles from which the posts were prepared.

## Building the site

Node.js 22 or later and [pnpm](https://pnpm.io) are required. The pnpm version is pinned by the `packageManager` field of `package.json`; with Corepack enabled (`corepack enable`), that exact version is used. Installing with npm or Yarn is rejected by a `preinstall` check. All commands run from this folder:

```bash
cd website
pnpm install
pnpm start           # development server at http://localhost:3000/learning-materials/
pnpm build           # static site in website/build/
pnpm serve           # serve the production build
pnpm typecheck       # TypeScript check of the configuration and components
```

The build fails on broken links (`onBrokenLinks: 'throw'`) and on inline tags or authors not declared in `blog/tags.yml` and `blog/authors.yml`. The deployment workflow in `../.github/workflows/deploy.yml` runs `pnpm typecheck` and `pnpm build` in this folder before publishing `website/build/` to GitHub Pages.
