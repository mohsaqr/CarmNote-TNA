# CarmNote TNA

> **Reference:** Saqr, M., & López-Pernas, S. (2026). *CarmNote: A Portable,
> Reproducible, Single-File Computational Software Purely in JavaScript.*
> The 26th International Symposium on Computers in Education (SIIE 2026).

**A portable, reproducible, single-file computational software for Transition
Network Analysis**

[**Mohammed Saqr**](https://saqr.me) — Professor of Learning Analytics and
Artificial Intelligence, University of Eastern Finland ·
[**Sonsoles López-Pernas**](https://sonsoles.me) — Associate Professor,
University of Eastern Finland

CarmNote TNA is a self-contained JavaScript implementation of Transition
Network Analysis (TNA) and its higher-order extensions delivered as a single
HTML document. The software integrates computation, visualisation, user
interaction, and analysis-state persistence within a single executable file
that requires neither internet connectivity nor server-side infrastructure.
All computation executes locally within the browser, allowing analyses to be
created, distributed, reproduced, and preserved without external dependencies,
software installation, or environment reconstruction.

This repository distributes the compiled software only. Every file under
[`versions/`](./versions/) is the complete software: download one file, open
it in a web browser, load a CSV or TSV of sequence data, and analyse. Nothing
is installed and no data leave the machine. The current build is
[`index.html`](./index.html); the table at the end of this page lists every
published version with its checksum.

## In Depth

CarmNote TNA is a reactive notebook for sequential and process data. Build
first-order transition networks, fit **higher-order Markov models**, detect
path anomalies against the **hypergeometric null**, compute **simplicial
complexes** with their topological summaries, mine recurring sequential
patterns, and validate every claim with bootstrap and permutation tests —
eight methodological families and twenty-five named procedures. Every method
is a notebook cell: configured inline with named arguments, executed on
demand, and exportable as a table or vector graphic. Results are paginated
and persist across browser refreshes, and the notebook itself saves as a
single self-contained HTML report, so the analysis you hand over is the
analysis that ran.

It is research software you can give a colleague without a setup guide, a
Conda environment, or a list of system prerequisites. The notebook is one
file and the file is the whole program:

- **No installation.** Save the file and open it — that is the entire setup.
- **No prior software.** Python, R, Conda, pip, Node — none of them need to
  be on the computer first. Everything the notebook needs is already inside it.
- **No admin rights.** The notebook opens the way any ordinary document does.
- **No internet.** It works the same way online and offline; nothing is
  fetched and nothing is sent.
- **No compiler.** No Xcode, Rtools, or build tools — there is nothing to
  assemble before it runs.
- **No server.** Nothing runs in the background and nothing communicates
  with another computer. The whole program is the page you have open.
- **No extra files.** One file; there is no folder of supporting material to
  keep alongside it.
- **No system-specific version.** The same file works on Mac, Windows,
  Linux, iPhone, Android, and Chromebook.
- **No desktop required.** The notebook is usable on a phone or a tablet,
  not only on a computer.

The analytical surface covers what a typical transition-network study would
normally assemble from several R and Python libraries — `tna`, `Nestimate`,
`TraMineR`, `igraph`, `qgraph`, `bootnet`, and `cluster` on the R side;
`pathpy`, `networkx`, `scikit-learn`, `statsmodels`, and `scipy` on the
Python side. The higher-order Markov family is numerically equivalent to its
R reference implementation; the remaining methods reproduce the canonical
implementations from those ecosystems.

## Gallery

A sample of CarmNote TNA output — scroll horizontally.

<table>
  <tr>
    <td><img src="./assets/screenshots/grouped-transition-network.png" width="640" alt="Grouped transition network comparing Human and AI states, with edge probabilities and self-loops"></td>
    <td><img src="./assets/screenshots/higher-order-patterns.png" width="640" alt="Higher-order pathway panels: order-3 simplicial pathways with their support counts"></td>
    <td><img src="./assets/screenshots/markov-order-test.png" width="640" alt="Markov order selection: log-likelihood, AIC, and BIC across orders with permutation LRT null distributions"></td>
    <td><img src="./assets/screenshots/split-half-reliability.png" width="640" alt="Split-half reliability of the network over 1000 random 50/50 splits"></td>
    <td><img src="./assets/screenshots/cluster-comparison.png" width="640" alt="Edge-count comparison between two clusters with permutation p-values and standardised residuals"></td>
    <td><img src="./assets/screenshots/state-distribution.png" width="640" alt="State distribution across time steps as a stacked proportion plot"></td>
    <td><img src="./assets/screenshots/case-dropping-stability.png" width="640" alt="Case-dropping stability diagnostics: correlation and edge-weight differences"></td>
    <td><img src="./assets/screenshots/q-analysis-persistent-homology.png" width="640" alt="Q-analysis structure and persistent-homology Betti curve"></td>
    <td><img src="./assets/screenshots/cluster-transition-networks.png" width="640" alt="Cluster-specific transition networks with communities and weighted pathways"></td>
    <td><img src="./assets/screenshots/cluster-pathway-residuals.png" width="640" alt="Standardised pathway residuals across sequence clusters"></td>
    <td><img src="./assets/screenshots/significant-transition-patterns.png" width="640" alt="Ranked transition patterns with permutation-test p-values"></td>
    <td><img src="./assets/screenshots/simplicial-hypa-pathways.png" width="640" alt="Order-four simplicial pathways with HYPA anomalies"></td>
  </tr>
  <tr>
    <td align="center"><em>Grouped transition network (Human vs AI)</em></td>
    <td align="center"><em>Higher-order pathways (order 3)</em></td>
    <td align="center"><em>Markov order test with permutation LRT</em></td>
    <td align="center"><em>Split-half reliability</em></td>
    <td align="center"><em>Cluster comparison with permutation tests</em></td>
    <td align="center"><em>State distribution over time</em></td>
    <td align="center"><em>Case-dropping stability diagnostics</em></td>
    <td align="center"><em>Q-analysis and persistent homology</em></td>
    <td align="center"><em>Cluster transition networks</em></td>
    <td align="center"><em>Cluster pathway residuals</em></td>
    <td align="center"><em>Significant transition patterns</em></td>
    <td align="center"><em>Simplicial HYPA pathways</em></td>
  </tr>
</table>

## Design

CarmNote belongs to the family of Carm software and stands for **Contained**,
**Architecture**-driven, **Runnable**, and **Model**-based design. Contained
refers to the integration of code, interface, visualisations, data, and
results within a single self-sufficient artefact, so that distribution,
execution, and preservation are unified. Architecture-driven refers to the
fact that guarantees such as reproducibility and confidentiality arise from
structural design rather than external policy or user behaviour. Runnable
refers to execution directly within a standard web browser without
installation, configuration, or elevated privileges. Model-based refers to
the embedding of the complete analytical model — data, parameters,
procedures, and outputs — within the same file, so that the analysis can be
inspected, executed, and reproduced as a single unit.

![CarmNote TNA data flow: data ingestion, the in-memory working document, network construction, the analysis units and numerical engine, the rendering backbone, and local persistence](./assets/dataflow.svg)

Because the whole workflow lives in one file, an analysis can be initiated by
one researcher, extended by another, and redistributed without any shared
computational environment or software stack. Each saved file preserves the
complete analytical state, allowing subsequent users to resume work directly
from the last computed configuration, modify parameters, extend the analysis,
and re-export the updated artefact. All data remain on the client side,
loaded into local memory and processed by the browser's native JavaScript
runtime, which ensures that sensitive data never leave the user's device.

CarmNote TNA is part of [**Dynalytics**](https://dynasite.org/) — an
overarching framework and methodological ecosystem for the analysis and
rigorous validation of the dynamics of dynamical systems. Dynalytics
encompasses a diverse family of models — transition networks, co-occurrence
networks, psychological networks, and higher-order networks — unified by a
single philosophy of scientific rigour, in which analysis and validation are
inseparable: a multi-level confirmatory testing battery validates every
supported model and every analytical claim, through split-half reliability
for internal consistency, bootstrapping for edge-level stability,
case-dropping for centrality stability, and permutation-based comparisons
for groups, conditions, and temporal phases.

---

## Functions and Analytical Workflow

CarmNote TNA features a full end-to-end numerical stack written in pure JavaScript, handling matrix algebra, network topologies, and sequence mathematics directly within the client-side environment.

![The analysis verbs of CarmNote TNA in eight groups — build, describe, validate, analyze, sequences, compare, high-order, and note — over the shared visualisation layer, numerical engine, and local state](./assets/architecture.svg)

### Network Analysis & Community Structure

* **Centrality Metrics:** Includes calculations for degree, betweenness, closeness, and eigenvector centrality.
* **Advanced Centralities:** Supports stationary-distribution centrality (PageRank form), randomized shortest-path betweenness, and diffusion centrality.
* **Algorithmic Framework:** Employs Brandes’ algorithm for computing betweenness centrality and Bron–Kerbosch backtracking with pivoting for maximal-clique enumeration.
* **Community Detection:** Evaluates complex network groupings using multiple community detection algorithms powered by modularity optimization routines.

### Sequence Analysis & Pattern Discovery

* **Sequence-Level Indices:** Computes established sequence metrics including transition rate, state diversity, normalized entropy, complexity, turbulence, and spell-duration statistics.
* **Pattern Discovery:** Provides contiguous and gapped sequence mining architectures.
* **Group Testing:** Executes permutation-based group comparisons for discovered sequential patterns using chi-square tests integrated with Benjamini–Hochberg multiple-testing corrections.

### Higher-Order Modelling & Topology

* **Markov Frameworks:** Implements higher-order Markov networks, parameter-free higher-order refinements, and higher-order embeddings.
* **Anomaly & Order Testing:** Conducts hypergeometric path-anomaly detection, multi-order graphical modeling, and likelihood-ratio tests for evaluating Markov order correctness.
* **Topological Summaries:** Extracts algebraic and topological data from clique complexes, providing face vectors, Euler characteristics, and Betti numbers.

### Statistical Validation & Outcome Modelling

* **Robust Validation:** Integrates block bootstrap confidence intervals, case-dropping stability analysis, permutation-based group comparisons, and edge reliability estimations.
* **Group Network Comparisons:** Supports stratified network construction and formal, structured network comparison tests.
* **Outcome Predictive Modeling:** Computes odds-ratio analysis and runs multivariable logistic regression using iteratively reweighted least squares. Statistical significance is managed via Benjamini–Hochberg or Holm multiple-testing corrections.

### Core Numerical Implementation

* **Native Linear Algebra:** Operates on an internal, explicitly defined numerical stack for basic matrix calculations, bypassing external Fortran or C library requirements.
* **Eigen Decomposition:** Stationary distribution estimations, Kemeny–Snell fundamental matrices, and higher-order embeddings are powered natively by power iteration and Jacobi-based eigen decomposition.
* **Exact Integer Algebra:** Employs fraction-free elimination when processing sparse graph structures and Betti numbers to eliminate rounding artifacts and preserve exact structures.
* **Stable Statistical Functions:** Special statistical test probabilities rely on series expansions, continued fractions, and stable log-space recurrences using log-Gamma as a shared numerical foundation.
* **Stochastic Control:** Manages all probabilistic and stochastic algorithms using a single, seeded pseudo-random number generator.
* **State Persistence:** Implements robust workspace caching through the browser’s local storage layer using isolated, specific keys for the overall notebook library, the active notebook workspace, and distinct document states.

---

## Equivalence to Existing Software

To ensure numerical correctness, CarmNote TNA underwent cross-language verification against the reference R implementation for higher-order Markov analysis:

* **Rigorous Testing:** An equivalence framework evaluated 8 method families across 36 parameterised cases, encompassing roughly 5,000 atomic field comparisons and over 27,000 additional simulated dataset comparisons.
* **Stochastic Identity:** Exact reproducibility for random-number generation was accomplished by index replay, where streams generated by R were injected into the JavaScript client sandbox.
* **Precision Limits:** Across all test profiles, the tool matched the R reference to the order of 10⁻¹⁷, which is well below the double-precision machine epsilon boundary of 2.2 × 10⁻¹⁶.

---

## Technical Appendix: Core Algorithms

The following table summarizes the mathematical and algorithmic framework implemented inside the pure JavaScript runtime environment of CarmNote TNA:

| Functional Category | Core Algorithms / Methods | Mathematical Foundations |
| --- | --- | --- |
| **Linear Algebra** | Power iteration, Jacobi-based eigen decomposition | Stationary distribution estimation, Kemeny–Snell fundamental matrices, higher-order embeddings |
| **Sparse Graph Structures** | Fraction-free elimination | Exact integer structure preservation, Betti number calculations |
| **Statistical Special Functions** | Series expansions, continued fractions, stable log-space recurrences | Chi-square tail probabilities, hypergeometric distributions via log-Gamma base |
| **Graph-Theoretic Routines** | Brandes’ algorithm, Bron–Kerbosch backtracking with pivoting | Betweenness centrality, modularity optimization, maximal-clique enumeration |
| **Stochastic Procedures** | Single seeded pseudo-random generator with index replay | Exact cross-language reproducibility and computational identity matching |
| **Persistence Layer** | Browser local storage API | Segmented state isolation for notebook libraries, active workspaces, and active documents |

---

## Citation

If CarmNote TNA supports your published work, please cite the software
paper:

> Saqr, M., & López-Pernas, S. (2026). *CarmNote: A Portable, Reproducible,
> Single-File Computational Software Purely in JavaScript.* The 26th
> International Symposium on Computers in Education (SIIE 2026).

```bibtex
@inproceedings{saqr2026carmnote,
  author    = {Saqr, Mohammed and L{\'o}pez-Pernas, Sonsoles},
  title     = {{CarmNote}: A Portable, Reproducible, Single-File
               Computational Software Purely in {JavaScript}},
  booktitle = {The 26th International Symposium on Computers
               in Education (SIIE 2026)},
  year      = {2026}
}
```

To reference the software itself, cite the version you actually ran —
update the `version` field to match the file you used (the repository URL
is stable):

```bibtex
@software{carmnote_tna,
  author  = {Saqr, Mohammed and L{\'o}pez-Pernas, Sonsoles},
  title   = {{CarmNote TNA}: A Portable, Reproducible, Single-File
             Software for Transition Network Analysis},
  year    = {2026},
  version = {2.3.68},
  url     = {https://github.com/mohsaqr/CarmNote-TNA},
  note    = {Numerically equivalent to the R reference implementations
             for the higher-order Markov family.}
}
```

---

## Variants

Each version is published in two computationally equivalent variants,
distinguished by the final engine letter in the filename. The `j` variant
implements the entire numerical engine in pure
TypeScript-compiled JavaScript and is the default — it is the smaller file
and the one `index.html` points to. The `w` variant accelerates the
computational kernels with WebAssembly and is preferable for large datasets.
Files containing `-min-` are minified builds of the same variants.

## Releases

Released payloads are immutable: the checksummed bytes are never altered.
Asset names and links follow the current public naming convention. Downloads
can be verified against the SHA-256 checksums below.

<!-- releases:begin -->
| Version | Date | File | Size | SHA-256 |
|---|---|---|---|---|
| 2.6.0 | 2026-12-02 | [tna-notebook_V2.6.0-full-j.html](./versions/tna-notebook_V2.6.0-full-j.html) | 1.55 MB | `49058b2503e51f9876be6d3e0b0895a078219e7721fc04e88338000c5bf99377` |
| 2.6.0 | 2026-12-02 | [tna-notebook_V2.6.0-full-w.html](./versions/tna-notebook_V2.6.0-full-w.html) | 2.23 MB | `f3e5fcbdd47af273c2bed126af6be3ef6fe14b850a7cb306ab9d6de737b821c1` |
| 2.6.0 | 2026-12-02 | [tna-notebook_V2.6.0-min-j.html](./versions/tna-notebook_V2.6.0-min-j.html) | 1.13 MB | `0ba86acb2ae340f0acb6e86362024d3b09bbe9a4e15884c5b5c7defb8056a54c` |
| 2.6.0 | 2026-12-02 | [tna-notebook_V2.6.0-min-w.html](./versions/tna-notebook_V2.6.0-min-w.html) | 1.82 MB | `9a232ca26a5cae3500f86477e1c8cb8ef7528ab9efa4976f5edb5b916a381db9` |
| 2.5.6 | 2026-11-20 | [tna-notebook_V2.5.6-full-j.html](./versions/tna-notebook_V2.5.6-full-j.html) | 1.50 MB | `c0c2c3597260df38e81b92a19aa815b5d1218f44fab5c218f3abdb2e2ebb548f` |
| 2.5.6 | 2026-11-20 | [tna-notebook_V2.5.6-full-w.html](./versions/tna-notebook_V2.5.6-full-w.html) | 2.19 MB | `a470a4d9e4fef621180f901159d43366b22501c532790838f90b184c696bf84c` |
| 2.5.6 | 2026-11-20 | [tna-notebook_V2.5.6-min-j.html](./versions/tna-notebook_V2.5.6-min-j.html) | 1.10 MB | `c2983159f031aec2b5272467220dae39817c135590d2ff811735e6ed0d83a6d1` |
| 2.5.6 | 2026-11-20 | [tna-notebook_V2.5.6-min-w.html](./versions/tna-notebook_V2.5.6-min-w.html) | 1.79 MB | `eed683fde3d687b80249cb60cf5ed391509329539e9af6daec2fcaf87f511746` |
| 2.5.5 | 2026-11-19 | [tna-notebook_V2.5.5-full-j.html](./versions/tna-notebook_V2.5.5-full-j.html) | 1.47 MB | `878867e1ec669c6967ffd619379d617594e7c26f2b945723e9d96a1cf0794ccf` |
| 2.5.5 | 2026-11-19 | [tna-notebook_V2.5.5-full-w.html](./versions/tna-notebook_V2.5.5-full-w.html) | 2.16 MB | `5008e67e31fdfb2301c3dff872ae896ab1a496a0bbf850104cc5b1acb599d3e1` |
| 2.5.5 | 2026-11-19 | [tna-notebook_V2.5.5-min-j.html](./versions/tna-notebook_V2.5.5-min-j.html) | 1.09 MB | `b726d7e686e294977e5e1b4cac25dbe0d276927fcd10c95c0557222c66e6190a` |
| 2.5.5 | 2026-11-19 | [tna-notebook_V2.5.5-min-w.html](./versions/tna-notebook_V2.5.5-min-w.html) | 1.77 MB | `4fc88a5455acff5e51aea99e487a6dcd4d43fc02155ecff7f494709ee06c6e15` |
| 2.5.3 | 2026-11-19 | [tna-notebook_V2.5.3-full-j.html](./versions/tna-notebook_V2.5.3-full-j.html) | 1.46 MB | `3c74eb32f197f3c59812cb5c3d3b553d284b8f9f6d7b6feab00e0d1975755e90` |
| 2.5.3 | 2026-11-19 | [tna-notebook_V2.5.3-full-w.html](./versions/tna-notebook_V2.5.3-full-w.html) | 2.14 MB | `3153adc2060cc64e388bb38ff021391fb76aa130ead553961030603926657e80` |
| 2.5.3 | 2026-11-19 | [tna-notebook_V2.5.3-min-j.html](./versions/tna-notebook_V2.5.3-min-j.html) | 1.08 MB | `ffb6833014c5320aec06ecd60c2c1e2b828b198c939c34718538a353d3edefb8` |
| 2.5.3 | 2026-11-19 | [tna-notebook_V2.5.3-min-w.html](./versions/tna-notebook_V2.5.3-min-w.html) | 1.76 MB | `9e5a7ae00f198a900372a7726cd14cd3256a9b8fb259c2b9b72991d80380f6de` |
| 2.5.0 | 2026-11-18 | [tna-notebook_V2.5.0-full-j.html](./versions/tna-notebook_V2.5.0-full-j.html) | 1.45 MB | `0f21830415251a636f3bf750f3bdef07393812f7f1c471a1d7a98e3f61a7447b` |
| 2.5.0 | 2026-11-18 | [tna-notebook_V2.5.0-full-w.html](./versions/tna-notebook_V2.5.0-full-w.html) | 2.14 MB | `ed15082f4fa7a8ebda15729825a09031c8c5d759bbdccd4ba148953f38b5d257` |
| 2.5.0 | 2026-11-18 | [tna-notebook_V2.5.0-min-j.html](./versions/tna-notebook_V2.5.0-min-j.html) | 1.08 MB | `630bea41a9b622212ba953af527aa65a7e4cf033d5646c0bf0108a53f442054f` |
| 2.5.0 | 2026-11-18 | [tna-notebook_V2.5.0-min-w.html](./versions/tna-notebook_V2.5.0-min-w.html) | 1.76 MB | `958470f8552fc02de13968143656ada5ea180cefa1933550963b08928dfe2d39` |
| 2.4.4 | 2026-11-18 | [tna-notebook_V2.4.4-full-j.html](./versions/tna-notebook_V2.4.4-full-j.html) | 1.45 MB | `559284cf92e18aaf57862212cd16b7bdb4e654c30cf4be0e6920cf73152707b4` |
| 2.4.4 | 2026-11-18 | [tna-notebook_V2.4.4-full-w.html](./versions/tna-notebook_V2.4.4-full-w.html) | 2.14 MB | `e0a8bf7094d7c2ebc72c1513eb3f1959f6bb5c529f522129486c93114ed95964` |
| 2.4.4 | 2026-11-18 | [tna-notebook_V2.4.4-min-j.html](./versions/tna-notebook_V2.4.4-min-j.html) | 1.08 MB | `70b8c46439b297b97b1c87c0263bcbe1173b26fe58e4baafb74a9c1ac3beff24` |
| 2.4.4 | 2026-11-18 | [tna-notebook_V2.4.4-min-w.html](./versions/tna-notebook_V2.4.4-min-w.html) | 1.76 MB | `e7764ddc0e003b2bd9e7d913d3c079ea94d895f2fd60653c9b2788deddaeb323` |
| 2.4.3 | 2026-11-17 | [tna-notebook_V2.4.3-full-j.html](./versions/tna-notebook_V2.4.3-full-j.html) | 1.42 MB | `3b0671790ba89d99940a7d782f5dec666b25a913d69671e57fc29438fad6acd5` |
| 2.4.3 | 2026-11-17 | [tna-notebook_V2.4.3-full-w.html](./versions/tna-notebook_V2.4.3-full-w.html) | 2.10 MB | `02b134c20674742c99e3e34ba2a99e5f5eb2b658208870f42b2b401eb2690498` |
| 2.4.3 | 2026-11-17 | [tna-notebook_V2.4.3-min-j.html](./versions/tna-notebook_V2.4.3-min-j.html) | 1.06 MB | `3989f630a8a90b7872152aae70b3411d08ed17551296da88c0dd5cc8b7179519` |
| 2.4.3 | 2026-11-17 | [tna-notebook_V2.4.3-min-w.html](./versions/tna-notebook_V2.4.3-min-w.html) | 1.74 MB | `3bd4099e34d3751e0f470e674f00c8b652def7e662e943915d4cc4e1df1161cb` |
| 2.3.102 | 2026-11-03 | [tna-notebook_V2.3.102-full-j.html](./versions/tna-notebook_V2.3.102-full-j.html) | 1.34 MB | `16f314e9fbde73f5c113b82e7c7c3e4a1535a5406c5cdd0950212c3502a3919e` |
| 2.3.102 | 2026-11-03 | [tna-notebook_V2.3.102-full-w.html](./versions/tna-notebook_V2.3.102-full-w.html) | 2.03 MB | `3855e71e25a9b70bd699e2f1c4511b66f38164880f1df20ea88eb46a427ae948` |
| 2.3.102 | 2026-11-03 | [tna-notebook_V2.3.102-min-j.html](./versions/tna-notebook_V2.3.102-min-j.html) | 0.99 MB | `efa0b97a5d56491cef64d4fce6f15aba5ffb28f5d537717b0e5b5e72821ba049` |
| 2.3.102 | 2026-11-03 | [tna-notebook_V2.3.102-min-w.html](./versions/tna-notebook_V2.3.102-min-w.html) | 1.68 MB | `05de84f7941405430c1b1e32c1b9b753b6dc63c192713042883aa4a7779e92da` |
| 2.3.97 | 2026-10-05 | [tna-notebook_V2.3.97-full-j.html](./versions/tna-notebook_V2.3.97-full-j.html) | 1.32 MB | `7948192d6fc4c8e6174a96e4f23e8834351aa9c998aa7ba219bcda74f867babe` |
| 2.3.97 | 2026-10-05 | [tna-notebook_V2.3.97-full-w.html](./versions/tna-notebook_V2.3.97-full-w.html) | 1.99 MB | `414f035e1a6e6afc41c9f1ef8b1a68c8dcdee1070c4062fd151e0b7f43de7726` |
| 2.3.97 | 2026-10-05 | [tna-notebook_V2.3.97-min-j.html](./versions/tna-notebook_V2.3.97-min-j.html) | 0.97 MB | `adb924c96366acbac2aaef4f8d47c8bee44af0ee3f005087825e942a6a5602ae` |
| 2.3.97 | 2026-10-05 | [tna-notebook_V2.3.97-min-w.html](./versions/tna-notebook_V2.3.97-min-w.html) | 1.65 MB | `121773231b19450a5562ba239aa878c0eadaf925e25bbc8469f4339c008d23a9` |
| 2.3.96 | 2026-10-04 | [tna-notebook_V2.3.96-full-j.html](./versions/tna-notebook_V2.3.96-full-j.html) | 1.29 MB | `729c6faa7acaf04b449025c43d09db6fc64384fd35d162d3eeabaeabc8032dff` |
| 2.3.96 | 2026-10-04 | [tna-notebook_V2.3.96-full-w.html](./versions/tna-notebook_V2.3.96-full-w.html) | 1.96 MB | `f9d0257fefb2a4977c7d7ef5a5905f8064e598b5dc21216a250f3f682af773b3` |
| 2.3.96 | 2026-10-04 | [tna-notebook_V2.3.96-min-j.html](./versions/tna-notebook_V2.3.96-min-j.html) | 0.94 MB | `319547d5bc87f412709ea6ec288b5a5a406dc409737b2384a7666b08056529f9` |
| 2.3.96 | 2026-10-04 | [tna-notebook_V2.3.96-min-w.html](./versions/tna-notebook_V2.3.96-min-w.html) | 1.61 MB | `f27573c8e441a0c6c659ecfc0353799e58861b77db4534670e95ae2df798ebde` |
| 2.3.91 | 2026-09-21 | [tna-notebook_V2.3.91-full-j.html](./versions/tna-notebook_V2.3.91-full-j.html) | 1.29 MB | `f5138307bf81483d24004e2343bf9b3b38b36ebdbda104ddcc56281d090a27ec` |
| 2.3.91 | 2026-09-21 | [tna-notebook_V2.3.91-full-w.html](./versions/tna-notebook_V2.3.91-full-w.html) | 1.96 MB | `ca7d082320cc2051ed483083f22f522cc5843874dab1b2b95ac2a9a2fab13add` |
| 2.3.91 | 2026-09-21 | [tna-notebook_V2.3.91-min-j.html](./versions/tna-notebook_V2.3.91-min-j.html) | 0.94 MB | `345b61a38b16b5628a7e96ffac403e31ad00c83407d2a7e6c7178dd9a262f847` |
| 2.3.91 | 2026-09-21 | [tna-notebook_V2.3.91-min-w.html](./versions/tna-notebook_V2.3.91-min-w.html) | 1.61 MB | `23ff6c912c78c2baa477a6f0f21d941f6eed672afe7484ed43a5f5076c284cba` |
| 2.3.90 | 2026-09-21 | [tna-notebook_V2.3.90-full-j.html](./versions/tna-notebook_V2.3.90-full-j.html) | 1.29 MB | `73fd9ae3051484d2ad6844c682714d00715531c040ca5584abec5c36d2f3c448` |
| 2.3.90 | 2026-09-21 | [tna-notebook_V2.3.90-full-w.html](./versions/tna-notebook_V2.3.90-full-w.html) | 1.96 MB | `4eb2506b9bf0c7898189614513d01f55a3a629c890afe0bab3761f2d31b1815d` |
| 2.3.90 | 2026-09-21 | [tna-notebook_V2.3.90-min-j.html](./versions/tna-notebook_V2.3.90-min-j.html) | 0.94 MB | `d7b456e758b408210ff4f9d8342e1b933482e5f44891db715fca3e401bf5d5b1` |
| 2.3.90 | 2026-09-21 | [tna-notebook_V2.3.90-min-w.html](./versions/tna-notebook_V2.3.90-min-w.html) | 1.61 MB | `d6335ecb7b9726dcc51fb5eef56ae5dd08b65f8c648fb756ea174c1e43158536` |
| 2.3.89 | 2026-09-17 | [tna-notebook_V2.3.89-full-j.html](./versions/tna-notebook_V2.3.89-full-j.html) | 1.28 MB | `1f49573ee1f09472902717c40e28cd787a1a2d703f462f19d4e77a9e4e9acafd` |
| 2.3.89 | 2026-09-17 | [tna-notebook_V2.3.89-full-w.html](./versions/tna-notebook_V2.3.89-full-w.html) | 1.95 MB | `9a2c6fb7bb519cc204a29487add5695f5dd45b496dd52e236d1f70763ecf1144` |
| 2.3.89 | 2026-09-17 | [tna-notebook_V2.3.89-min-j.html](./versions/tna-notebook_V2.3.89-min-j.html) | 0.93 MB | `077dd262ab76652e7ec57bb7afdc060c53464d486c7eeba84a65058001760e75` |
| 2.3.89 | 2026-09-17 | [tna-notebook_V2.3.89-min-w.html](./versions/tna-notebook_V2.3.89-min-w.html) | 1.61 MB | `bb1873b5773247605b71f1f33c06e40d65df59692b1bd254d1cea254c499ebb4` |
| 2.3.88 | 2026-09-17 | [tna-notebook_V2.3.88-full-j.html](./versions/tna-notebook_V2.3.88-full-j.html) | 1.27 MB | `60947ff9ff58307d93b112d95d1798f31cbb2352b958ae4ea60b18316a9d36ad` |
| 2.3.88 | 2026-09-17 | [tna-notebook_V2.3.88-full-w.html](./versions/tna-notebook_V2.3.88-full-w.html) | 1.94 MB | `a8ad40a3a40b0f135a437c4a0561848b6ea1553e88c2ba1a544248d7143909b6` |
| 2.3.88 | 2026-09-17 | [tna-notebook_V2.3.88-min-j.html](./versions/tna-notebook_V2.3.88-min-j.html) | 0.93 MB | `9d2ea9e88ea7c6cc720b4988cbbe46e3ea96c1bcdea4fa6434b1a5e8da5245fe` |
| 2.3.88 | 2026-09-17 | [tna-notebook_V2.3.88-min-w.html](./versions/tna-notebook_V2.3.88-min-w.html) | 1.60 MB | `98c11fa72338328428c8a4db0b10e1d9078ca99139ed143205a76c8277b4cec0` |
| 2.3.87 | 2026-09-16 | [tna-notebook_V2.3.87-full-j.html](./versions/tna-notebook_V2.3.87-full-j.html) | 1.26 MB | `b401cb92da4cb922f4ae7ff8a29eb044555341ccf153503b85cc9efda2f3a7d5` |
| 2.3.87 | 2026-09-16 | [tna-notebook_V2.3.87-full-w.html](./versions/tna-notebook_V2.3.87-full-w.html) | 1.94 MB | `9a22f027e0f1e65c3d88b9f2fadc78fcb443361e5a40eff3fd2dc3a7dec75e9d` |
| 2.3.87 | 2026-09-16 | [tna-notebook_V2.3.87-min-j.html](./versions/tna-notebook_V2.3.87-min-j.html) | 0.93 MB | `ef5888a961e4d61fa0bd9e0a2d31b77323b5d10a71bf83355ea501f0562571d4` |
| 2.3.87 | 2026-09-16 | [tna-notebook_V2.3.87-min-w.html](./versions/tna-notebook_V2.3.87-min-w.html) | 1.60 MB | `883b4a47a57a0722301ffba6b5ed86d97a0e5c2c13be678d3a0166bbb4ee6b60` |
| 2.3.86 | 2026-08-30 | [tna-notebook_V2.3.86-full-j.html](./versions/tna-notebook_V2.3.86-full-j.html) | 1.26 MB | `48789323f568f8416265bfc94dd1191b5c9fb38acae8bc054d0de52b884de904` |
| 2.3.86 | 2026-08-30 | [tna-notebook_V2.3.86-full-w.html](./versions/tna-notebook_V2.3.86-full-w.html) | 1.94 MB | `c76393442f90998b244fa1ed465a5ad2c14fedc63bdb7bfe208ff9f378044b7e` |
| 2.3.86 | 2026-08-30 | [tna-notebook_V2.3.86-min-j.html](./versions/tna-notebook_V2.3.86-min-j.html) | 0.92 MB | `c6a16e162cd6a15b2b7d58ed75fc0eb2d0d1b235a662fd372f4240623437aabe` |
| 2.3.86 | 2026-08-30 | [tna-notebook_V2.3.86-min-w.html](./versions/tna-notebook_V2.3.86-min-w.html) | 1.60 MB | `abf8a3a33b575f4be795a226da3c67a5364676b21c04004fb429081d5be3c97b` |
| 2.3.85 | 2026-08-30 | [tna-notebook_V2.3.85-full-j.html](./versions/tna-notebook_V2.3.85-full-j.html) | 1.26 MB | `c7bac82f598e8b76fa296c1003f9519975470ad8c84df12c3360375b07d99600` |
| 2.3.85 | 2026-08-30 | [tna-notebook_V2.3.85-full-w.html](./versions/tna-notebook_V2.3.85-full-w.html) | 1.93 MB | `a6bf5cf76cdc5cb2110a18bae155afa45aeb7473d882406f2b5d813349d38c25` |
| 2.3.85 | 2026-08-30 | [tna-notebook_V2.3.85-min-j.html](./versions/tna-notebook_V2.3.85-min-j.html) | 0.92 MB | `0f58b74c6a10dd23212066bfe6a6e4a8b7eaca92d477c116f62a6bfd590accff` |
| 2.3.85 | 2026-08-30 | [tna-notebook_V2.3.85-min-w.html](./versions/tna-notebook_V2.3.85-min-w.html) | 1.60 MB | `9328a152d7a50a4dcaab0e835d29315a2e63d789e4459baef62815b8347e351d` |
| 2.3.84 | 2026-08-29 | [tna-notebook_V2.3.84-full-j.html](./versions/tna-notebook_V2.3.84-full-j.html) | 1.26 MB | `f47e1520ee97a53e4eb2070aac92fc0598da2ebab199dfb535adeb4d5d29acdc` |
| 2.3.84 | 2026-08-29 | [tna-notebook_V2.3.84-full-w.html](./versions/tna-notebook_V2.3.84-full-w.html) | 1.93 MB | `7db7a786fa15ecbc159088a6018b1be38eaae001c96cb2a9ff198c2609c8d96b` |
| 2.3.84 | 2026-08-29 | [tna-notebook_V2.3.84-min-j.html](./versions/tna-notebook_V2.3.84-min-j.html) | 0.92 MB | `f84f3736afcf39366dba1e8753e8cc6465ed366164b297ed72e744aea371b8e7` |
| 2.3.84 | 2026-08-29 | [tna-notebook_V2.3.84-min-w.html](./versions/tna-notebook_V2.3.84-min-w.html) | 1.60 MB | `0b266e66557440a0ae7eb3f2454593a8941501e6c5eadc14006924e1a786697a` |
| 2.3.71 | 2026-08-29 | [tna-notebook_V2.3.71-full-j.html](./versions/tna-notebook_V2.3.71-full-j.html) | 1.23 MB | `cebb5fba7537300113ef681eb7070098c11fdde748fd50bdb552ac77458b50e2` |
| 2.3.71 | 2026-08-29 | [tna-notebook_V2.3.71-full-w.html](./versions/tna-notebook_V2.3.71-full-w.html) | 1.90 MB | `74eb9c4b8df68f7e66025278af5002fe30d3d5b3e9194a5d3145414137968ed6` |
| 2.3.71 | 2026-08-29 | [tna-notebook_V2.3.71-min-j.html](./versions/tna-notebook_V2.3.71-min-j.html) | 0.90 MB | `46caede4f961354c8a59c8046f29020f2482b925fd8efc498fcecab5ebb07b8c` |
| 2.3.71 | 2026-08-29 | [tna-notebook_V2.3.71-min-w.html](./versions/tna-notebook_V2.3.71-min-w.html) | 1.57 MB | `2a92a3d52d7e92e3764498eebb161b204f7b95d6312f30a61fb236c16b209170` |
| 2.3.70 | 2026-08-29 | [tna-notebook_V2.3.70-full-j.html](./versions/tna-notebook_V2.3.70-full-j.html) | 1.21 MB | `71fe775d16e452fab744e98e48ff8aae1e639e6e494315193b19a64bf086d492` |
| 2.3.70 | 2026-08-29 | [tna-notebook_V2.3.70-full-w.html](./versions/tna-notebook_V2.3.70-full-w.html) | 1.88 MB | `0210f232de4e0893e88eb664ea0ce18f6d0ed0134593efc627d488d807bf4948` |
| 2.3.70 | 2026-08-29 | [tna-notebook_V2.3.70-min-j.html](./versions/tna-notebook_V2.3.70-min-j.html) | 0.89 MB | `5e07b59987e6f5288164a34e0c1961fe7d68bf3c1f7e71ee8493a1a3d9ea4262` |
| 2.3.70 | 2026-08-29 | [tna-notebook_V2.3.70-min-w.html](./versions/tna-notebook_V2.3.70-min-w.html) | 1.56 MB | `f3a2b49390d72354b1231e3304b3d15e755e699003245ced1bcee407d0d68c4f` |
| 2.3.69 | 2026-08-24 | [tna-notebook_V2.3.69-full-j.html](./versions/tna-notebook_V2.3.69-full-j.html) | 1.21 MB | `a9443da310dffee483d20bce6f7af862b7c6bff270effbbce2e36dea02041ffe` |
| 2.3.69 | 2026-08-24 | [tna-notebook_V2.3.69-full-w.html](./versions/tna-notebook_V2.3.69-full-w.html) | 1.88 MB | `a47e88674460c27ec90b6d4229c205a78d0fa2393a2998119f7f7fc87342a6d9` |
| 2.3.69 | 2026-08-24 | [tna-notebook_V2.3.69-min-j.html](./versions/tna-notebook_V2.3.69-min-j.html) | 0.88 MB | `48c446c77a2ed3df52482775c3e5167e707d7c9569c57225cd064bf8385e8600` |
| 2.3.69 | 2026-08-24 | [tna-notebook_V2.3.69-min-w.html](./versions/tna-notebook_V2.3.69-min-w.html) | 1.56 MB | `b91a0c7000a146f2f05aeb4b734bae4b4ec88030e9c8db801d2493e933e0abc7` |
| 2.3.68 | 2026-08-12 | [tna-notebook_V2.3.68-full-j.html](./versions/tna-notebook_V2.3.68-full-j.html) | 1.18 MB | `a55f7f86a9d20f453b2d170fd88bc0813130e8fe6e233504aef3316f5e5b8c3a` |
| 2.3.68 | 2026-08-12 | [tna-notebook_V2.3.68-full-w.html](./versions/tna-notebook_V2.3.68-full-w.html) | 1.85 MB | `55d7a61fa9151cc9d7a340e78f7c49adeb9f883d8430bd28433aaf8578237e00` |
| 2.3.68 | 2026-08-12 | [tna-notebook_V2.3.68-min-j.html](./versions/tna-notebook_V2.3.68-min-j.html) | 0.86 MB | `de98e2f88a8619091ceecedf43c672b90d4de2402994b0c3bd19b88525302ace` |
| 2.3.68 | 2026-08-12 | [tna-notebook_V2.3.68-min-w.html](./versions/tna-notebook_V2.3.68-min-w.html) | 1.53 MB | `ca51e07bc0f30246b2338407374f1d28d47a190d2c912f8429131a63b2e00535` |
| 2.3.67 | 2026-08-12 | [tna-notebook_V2.3.67-full-j.html](./versions/tna-notebook_V2.3.67-full-j.html) | 1.18 MB | `0bc29c96d5958721e93234e7304d37b3061c49203b26268d6194d4bf17d335da` |
| 2.3.67 | 2026-08-12 | [tna-notebook_V2.3.67-full-w.html](./versions/tna-notebook_V2.3.67-full-w.html) | 1.85 MB | `ef40e0b1411a3b8cdda31a78caa77bae25cc545fbd65197b4bed95b051ff2a97` |
| 2.3.67 | 2026-08-12 | [tna-notebook_V2.3.67-min-j.html](./versions/tna-notebook_V2.3.67-min-j.html) | 0.86 MB | `57bae53f2eee609c35769aaa16df206546caffb5faca9153feb9e12688433b99` |
| 2.3.67 | 2026-08-12 | [tna-notebook_V2.3.67-min-w.html](./versions/tna-notebook_V2.3.67-min-w.html) | 1.53 MB | `0ba93e32abfe1729134b5cb6c0b3b451f1936d65198ddbcea8c1dff794715d47` |
| 2.3.66 | 2026-08-11 | [tna-notebook_V2.3.66-full-j.html](./versions/tna-notebook_V2.3.66-full-j.html) | 1.18 MB | `2625e7a30283cc9339640bdb63d8f588774bfd8a6ae9ade9181855eafd53409c` |
| 2.3.66 | 2026-08-11 | [tna-notebook_V2.3.66-full-w.html](./versions/tna-notebook_V2.3.66-full-w.html) | 1.85 MB | `b6684c4114069a909a2551a82369574178c8846eeaea40c6511b7a6ae2ab4a01` |
| 2.3.66 | 2026-08-11 | [tna-notebook_V2.3.66-min-j.html](./versions/tna-notebook_V2.3.66-min-j.html) | 0.86 MB | `158102395e86d5547f3be4f8847333405d37e2afed1add4fd417adb2e5dedd07` |
| 2.3.66 | 2026-08-11 | [tna-notebook_V2.3.66-min-w.html](./versions/tna-notebook_V2.3.66-min-w.html) | 1.53 MB | `a9a1f76ae5f33058eff19680f729bbdb93d49726906f37535b99a41238462c75` |
| 2.3.64 | 2026-07-14 | [tna-notebook_V2.3.64-full-j.html](./versions/tna-notebook_V2.3.64-full-j.html) | 1.09 MB | `00844f48d54ebb25d2e54934800a73d7fbba68931468930ea44f8642d0f23bfe` |
| 2.3.64 | 2026-07-14 | [tna-notebook_V2.3.64-full-w.html](./versions/tna-notebook_V2.3.64-full-w.html) | 1.77 MB | `a2be7d1bf0201477ed77f681219d5049a505f5d93208894b89aa09f6577c6bb5` |
| 2.3.64 | 2026-07-14 | [tna-notebook_V2.3.64-min-j.html](./versions/tna-notebook_V2.3.64-min-j.html) | 0.78 MB | `66bec055320f4ec55f533eca43d2b16b7c034bbf0beab400b281008c82af9b3b` |
| 2.3.64 | 2026-07-14 | [tna-notebook_V2.3.64-min-w.html](./versions/tna-notebook_V2.3.64-min-w.html) | 1.46 MB | `68f07bb9144fc6b2260f68e260b1e2dd0991e99e723126f7b4dad7ee668070f4` |
| 2.3.63 | 2026-07-12 | [tna-notebook_V2.3.63-full-j.html](./versions/tna-notebook_V2.3.63-full-j.html) | 1.08 MB | `3ecce4d8f5116b34d1714c028057c00fa3def8d5c3a34412fe03a83bbb3d6809` |
| 2.3.63 | 2026-07-12 | [tna-notebook_V2.3.63-full-w.html](./versions/tna-notebook_V2.3.63-full-w.html) | 1.76 MB | `c8f78222f73f42fc6d5a1525b09a8f154b1f86b22874abfcd4e9e5b286dd5648` |
| 2.3.63 | 2026-07-12 | [tna-notebook_V2.3.63-min-j.html](./versions/tna-notebook_V2.3.63-min-j.html) | 0.78 MB | `988a2f10e207abdad316f359b6d196692bcf051624bbf7812ab5667276bd7cb3` |
| 2.3.63 | 2026-07-12 | [tna-notebook_V2.3.63-min-w.html](./versions/tna-notebook_V2.3.63-min-w.html) | 1.46 MB | `5acd013ad05649a22c95b50a4ce548f5af49bf13b8abd5d1884ea392c4b90e6e` |
<!-- releases:end -->
