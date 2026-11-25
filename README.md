<p align="center">
  <a href="https://github.com/Cyto-System">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cyto-System/.github/main/profile/assets/cyto_system_banner_dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cyto-System/.github/main/profile/assets/cyto_system_banner_light.svg">
      <img alt="Cyto System - BGI Research and Zhongguancun Academy" src="https://raw.githubusercontent.com/Cyto-System/.github/main/profile/assets/cyto_system_banner_light.svg" width="84%">
    </picture>
  </a>
</p>

<h1 align="center">Cyto.Identity · scVerity</h1>

<p align="center"><strong>Evidence-grounded reasoning for open-world single-cell annotation</strong></p>

<p align="center">
  <a href="https://github.com/Cyto-System"><img src="https://img.shields.io/badge/Family-Cyto%20System-1B6B63.svg" alt="Cyto System"></a>
  <a href="https://github.com/Cyto-System"><img src="https://img.shields.io/badge/Institution-BGI%20Research%20%7C%20Zhongguancun%20Academy-1B6B63.svg" alt="BGI Research | Zhongguancun Academy"></a>
  <img src="https://img.shields.io/badge/Scope-cell%20identity%20%7C%20state-2B6F88.svg" alt="Cell identity and state">
</p>

**Cyto.Identity** is the cell-identity module of the **Cyto virtual cell model family**, jointly developed by **BGI Research** and **Zhongguancun Academy**. Its current implementation, **scVerity**, separates candidate generation from evidence-based annotation: a continuous manifold proposes identities, while measured population evidence and ontology constraints determine which label can be released.

> **Reference corpus:** 8,718,924 cells and 203 Cell Ontology labels. **Per-cell output:** up to five ranked candidates. **Final output:** an ontology-linked identity and state, with evidence, support grade, applicable members, and review history.

---

## Motivation

**Continuous variation provides local context.** Differentiation, activation, and tissue adaptation place related cells along continuous trajectories. A global embedding can recover the right lineage while failing to separate its nearest sibling subtype. scVerity therefore learns local geometry and multiple prototypes, retaining competing identities instead of forcing an early decision.

**Partial discreteness reveals heterogeneity.** A cluster may contain several identities or states, and one identity may occupy several transcriptional modes. scVerity treats cluster membership and identity assignment separately, then tests combinations of lineage, differentiation, function, tissue context, and technical risk.

> **Cell annotation = high-recall candidates from the manifold and knowledge graph + measurable local-population evidence from the Analyst + the finest supported label under Reviewer constraints.**

---

## System overview

[![scVerity main figure: Adaptive Manifold Provider, Analyst Agent, Per-Cluster Report, Reviewer Agent, knowledge graph, Meta Review, and ontology-constrained output](docs/assets/scverity-fig1.png)](docs/assets/scverity-fig1.pdf)

*Click the figure to open the vector PDF.*

The system has four responsibilities:

1. the **Adaptive Manifold Provider** ranks ontology candidates for every cell;
2. the **Analyst** builds label-free populations and measures local evidence;
3. the **Reviewer** compares clusters, recalls discriminating knowledge, and selects the next action;
4. the **release layer** exports only claims supported on a declared set of cells.

Ground-truth labels are excluded from preparation, retrieval, and decision prompts.

---

## From candidates to evidence-supported identities

### Candidate generation

Let $x_i$ be the expression profile of cell $i$. The Adaptive Manifold Provider encodes three scale-invariant views: gene rank $r_i$, detection support $d_i$, and gene-programme activity $p_i$. Their fused representation is $z_i\in\mathbb{R}^{512}$.

Each candidate class $c$ has multiple prototypes $\mu_{cr}$. A cell-conditioned metric stretches only the locally discriminative directions:

$$
G_i=I+\frac{1}{r_L}L_i^\top L_i,
\qquad
D_{icr}=(z_i-\mu_{cr})^\top G_i(z_i-\mu_{cr}).
$$

Direct classification, prototype matching, and metric matching produce branch posteriors $q_{ic}^{j}$ for $j\in\{\mathrm{dir},\mathrm{proto},\mathrm{met}\}$. Uncertainty-routed weights $\alpha_{i\ell(c)j}$ combine them under the lineage prior:

$$
p_i(c)=\pi_i(\ell(c))\sum_j\alpha_{i\ell(c)j}q_{ic}^{j},
\qquad
P_i=\operatorname{TopK}_c\,p_i(c),\quad K\leq 5.
$$

Candidate scores guide comparison; they are not calibrated correctness probabilities. The Provider does not define clusters, and a candidate outside $P_i$ can still be recovered by the knowledge graph.

### Label-free populations and local evidence

For query expression matrix $X$ and metadata $M$, the Analyst first constructs populations independently of the Provider:

$$
C^{(0)}=\Pi_{\theta}(X,M),
$$

where $\Pi_{\theta}$ is QC, CP10k and `log1p`, up to 2,000 HVGs, up to 50 PCs, a two-dimensional UMAP, a new 15-nearest-neighbour graph, and Leiden clustering across resolutions and seeds.

After clustering, candidate composition is summarized as, for $C_k\subseteq X$,

$$
\rho_{kv}^{(1)}=\frac{1}{|C_k|}\sum_{i\in C_k}\mathbf{1}\!\left[v=\operatorname{rank}_1(P_i)\right],
\qquad
\rho_{kv}^{(5)}=\frac{1}{|C_k|}\sum_{i\in C_k}\mathbf{1}\!\left[v\in P_i\right].
$$

These are descriptive statistics, not votes. For each candidate $v$, the Analyst measures its defining features, nearest competing identities, cell-level heterogeneity, and technical explanations. Every requirement receives one evidence state:

$$
e_{kv}\in\{\mathrm{SUP},\mathrm{UNK},\mathrm{CON},\mathrm{N/A}\}.
$$

`SUP` means measurable support, `UNK` insufficient resolution, `CON` a direct contradiction, and `N/A` an unobserved modality. A missing assay never becomes negative evidence. The **Per-Cluster Report** stores internal observations, external comparisons, and actions, all linked to the original cells and result rows.

### Knowledge-graph recall

For a local population, the knowledge graph ranks curated Cell Ontology profiles using BM25 marker breadth $B(c)$ and inverse-frequency-weighted panel containment $C(c)$:

$$
R(c)=\frac{1}{60+r_B(c)}+\frac{1}{60+r_C(c)}.
$$

The Reviewer queries with observed genes, programmes, tissue, assay modality, and the specific sibling distinction it needs. Retrieval can introduce identities outside the Provider vocabulary and returns ontology relations, positive and negative markers, modality requirements, and provenance. The graph expands hypotheses; only query measurements establish support.

### Cross-cluster review and action selection

The Reviewer maintains a growing all-cluster memory

$$
G_t=\{(C_k,\text{members})_k,(\rho_k,E_k)_k,(\text{evidence},v_k,a_k)_k\}.
$$

It uses related clusters as references, but never as automatic truth. A shared lineage marker can support a parent term without resolving a subtype; a shared functional programme can occur across different identities. The decisive comparison is the target-versus-reference contrast for the nearest competing explanation.

At round $t$, the Reviewer selects

$$
a_k=\operatorname{Policy}(I_k,G_t,\mathrm{KG}),
\qquad
a_k\in\{\mathrm{Inspect},\mathrm{Split},\mathrm{Merge},\mathrm{Fallback},\mathrm{Release}\}.
$$

- **Inspect:** request the smallest feasible measurement that can change the identity, support grade, or member scope.
- **Split $C_k\rightarrow(C_{k1},C_{k2})$:** require distinct, cell-level biological components, with $C_{k1}\cap C_{k2}=\varnothing$ and $C_{k1}\cup C_{k2}=C_k$.
- **Merge $C_i\cup C_j$:** require a shared supported identity and evidence that no meaningful identity or state boundary would be erased.
- **Fallback:** if finer candidates remain indistinguishable, return to the deepest supported ancestor.
- **Release:** report a supported identity and state on the declared members.

UMAP separation, a single-donor pattern, or a majority label does not trigger a split. Grouping changes and evidence states are versioned, so decisions are revisable without deleting their history.

### Meta Review and ontology-constrained release

**Meta Review is optional.** A difficult cluster receives a compact card containing the draft annotation, competing terms, decisive measurements, counterevidence, unresolved question, and source links. The opinion is stored as external evidence and accepted only after the Reviewer verifies its claims against the original results. It does not count as a new assay.

For final members $S\subseteq C_k$, a term $v$ is eligible when its identity evidence is supported, no measurable contradiction remains, and the modalities required by that claim were observed:

$$
\mathcal{V}_{\mathrm{elig}}(S)
=
\left\{
v\in\mathcal{H}(C_k):
e_{Sv}^{\mathrm{id}}=\mathrm{SUP},\;
e_{Sv}^{\mathrm{conflict}}\neq\mathrm{CON},\;
\mathrm{Mod}_{Sv}\text{ observed}
\right\}.
$$

The Reviewer releases the deepest eligible term. If incomparable alternatives remain unresolved, the supported common ancestor is reported instead. Strong, tentative, and undetermined support describe evidence rather than model confidence.

One round is one completed Analyst report plus one substantive Reviewer decision; the current limit is five rounds. Each final cluster exports its identity and state, ontology reference, support grade, evidence, counterevidence, applicable members, unresolved alternatives, and stop reason.

---

## Positioning

| Path | Examples | What scVerity adds |
| :--- | :--- | :--- |
| Reference mapping | SingleR and related methods | Manifold candidates become hypotheses checked against local query measurements |
| Classification and retrieval | CellTypist, SCimilarity | Label-free populations, population evidence, KG expansion, and explicit unresolved terms |
| Clustering with marker review | Manual or scripted annotation | Repeatable evidence requests, split/merge, ancestor fallback, and versioned decisions |
| Knowledge and agent annotation | CASSIA, mLLMCelltype | A separate measured-evidence layer, cross-cluster context, member-scoped release, and Meta Review |

Candidate scores are not treated as the final biological argument, and agent summaries are not treated as substitutes for measured statistics.

---

## Three-line benchmark

Each entry reports ontology-compatible accuracy / Macro-F1 (%). Higher is better. The highest accuracy and the highest Macro-F1 are marked separately in each row.

| Dataset | scVerity | SCimilarity | CellTypist | SingleR | CASSIA | mLLMCelltype |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Lung | **79.30** / **61.73** | 69.88 / 48.84 | 71.49 / 37.87 | 75.98 / 48.67 | 70.08 / 33.86 | 66.09 / 32.01 |
| Small intestine | **64.91** / **69.43** | 56.28 / 50.69 | 60.81 / 61.90 | 54.78 / 53.68 | 61.83 / 46.80 | 61.27 / 38.49 |
| Prostate | **59.60** / **61.91** | 37.09 / 45.56 | 47.01 / 53.69 | 45.84 / 33.44 | 34.16 / 35.54 | 37.19 / 35.04 |
| Pan-cancer T-cell | **52.98** / **41.67** | 10.84 / 15.89 | 19.22 / 13.88 | 32.29 / 29.61 | 19.47 / 11.16 | 16.89 / 12.45 |
| NSCLC T-cell | **66.18** / **38.17** | 33.53 / 17.02 | 44.75 / 21.59 | 52.43 / 30.51 | 49.63 / 22.00 | 43.30 / 24.10 |
| HNSCC CD8+ T-cell | 22.35 / **32.46** | 19.26 / 16.03 | **27.86** / 21.72 | 22.22 / 23.27 | 10.27 / 8.69 | 3.10 / 3.87 |
| **Dataset-equal mean** | **57.55** / **50.90** | 37.81 / 32.34 | 45.19 / 35.11 | 47.26 / 36.53 | 40.91 / 26.34 | 37.97 / 24.33 |

The dataset-equal mean assigns each dataset the same weight.

---

## Case animation

The GIF follows review actions, candidate decisions, relabelling, splitting, and evidence checks on local UMAP populations.

![Animated scVerity case showing review actions and local UMAP population decisions](docs/assets/fig1-action.gif)

The animation is an interface and decision-path replay. The benchmark is the quantitative evaluation.

---

## Cyto System

**Cyto** organizes virtual-cell modeling into composable, biologically grounded modules. Cyto.Identity addresses cell identity and state; the organization indexes perturbation-response, spatial, and additional modules as they are released.

Explore **[Cyto-System](https://github.com/Cyto-System)**.

<p align="center"><sub>Developed by BGI Research and Zhongguancun Academy.</sub></p>
