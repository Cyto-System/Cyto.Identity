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

**Cyto.Identity** is the cell-identity module of the **Cyto virtual cell model family**, jointly developed by **BGI Research** and **Zhongguancun Academy**. The **scVerity** model first proposes candidate cell identities and then tests those candidates against the molecular programmes measured in the query sample.

> **Reference corpus:** 8,718,924 cells and 203 Cell Ontology labels. **Candidates:** up to five ranked identities per cell. **Final annotation:** an ontology-linked identity and state, together with the supporting evidence and affected cells.

---

## Motivation

**Continuous variation provides local context.** Differentiation, activation, and tissue adaptation place related cells along continuous trajectories. A global embedding may recover the correct lineage while failing to distinguish its nearest sibling subtype. scVerity therefore learns local geometry and multiple prototypes, preserving competing identities until their differences are tested.

**Partial discreteness reveals heterogeneity.** A cluster may contain several identities or states, while one identity may span several transcriptional modes. scVerity separates cluster membership from identity assignment and evaluates lineage, differentiation, function, tissue context, and technical quality as distinct evidence dimensions.

> **Cell annotation = high-recall candidates from the manifold and knowledge graph + measurable local-population evidence from the Analyst + the finest supported label under Reviewer constraints.**

---

## System overview

[![scVerity main figure: Adaptive Manifold Provider, Analyst Agent, Per-Cluster Report, Reviewer Agent, knowledge graph, Meta Review, and ontology-linked annotation](docs/assets/scverity-fig1.png)](docs/assets/scverity-fig1.pdf)

*Click the figure to open the vector PDF.*

The framework combines four connected parts:

1. the **Adaptive Manifold Provider** ranks ontology candidates for each cell;
2. the **Analyst** constructs label-free populations and measures local evidence;
3. the **Reviewer** compares clusters and consults biological knowledge;
4. the resulting annotation states the supported identity, its evidence, and the cells to which it applies.

Reference labels are reserved for evaluation and do not enter clustering, knowledge retrieval, or annotation decisions.

---

## From candidates to evidence-supported identities

### Candidate generation

For cell $i$ with expression profile $x_i$, the Adaptive Manifold Provider encodes gene rank, detection support, and gene-programme activity into a representation $z_i\in\mathbb{R}^{512}$. Each candidate identity $c$ has multiple prototypes $\mu_{cr}$. A cell-conditioned metric stretches the locally discriminative directions:

$$
G_i=I+\frac{1}{r_L}L_i^{\top} L_i,
\qquad
D_{icr}=(z_i-\mu_{cr})^{\top} G_i(z_i-\mu_{cr}).
$$

Direct classification, prototype matching, and metric matching give branch posteriors $q_{ic}^{j}$. Their uncertainty-dependent weights $\alpha_{i\ell(c)j}$ are combined under the lineage prior $\pi_i$:

$$
p_i(c)=\pi_i(\ell(c))\sum_j\alpha_{i\ell(c)j}q_{ic}^{j},
\qquad
P_i=\mathrm{Top5}_c\,p_i(c).
$$

Candidate scores prioritize hypotheses and are not interpreted as calibrated probabilities. The Provider does not define clusters. Identities outside $P_i$ can still be proposed by knowledge-guided matching to the observed expression programme.

### Label-free populations and local evidence

The Analyst constructs populations independently of the Provider:

$$
C^{(0)}=\Pi_{\theta}(X,M),
$$

where $X$ is expression, $M$ is sample metadata, and $\Pi_{\theta}$ denotes QC, CP10k with `log1p`, up to 2,000 HVGs, up to 50 PCs, a two-dimensional UMAP, a new 15-nearest-neighbour graph, and Leiden clustering across resolutions and seeds.

After clustering, candidate support within population $C_k$ is summarized using the first-ranked term $P_{i1}$ and the full candidate set $P_i$:

$$
\rho_{kv}^{(1)}=\frac{1}{|C_k|}\sum_{i\in C_k}\mathbf{1}\!\left[v=P_{i1}\right],
\qquad
\rho_{kv}^{(5)}=\frac{1}{|C_k|}\sum_{i\in C_k}\mathbf{1}\!\left[v\in P_i\right].
$$

These statistics describe population composition and are not treated as votes. For each candidate $v$, the Analyst tests defining features, nearest competing identities, cell-level heterogeneity, and technical explanations. Each requirement is assigned one evidence category:

$$
e_{kv}\in\{\mathrm{Supported},\mathrm{Unresolved},\mathrm{Contradicted},\mathrm{Unmeasured}\}.
$$

These categories distinguish measurable support, insufficient resolution, direct contradiction, and an unobserved modality. An unmeasured feature is never treated as negative evidence. The Per-Cluster Report links these observations and comparisons to the source cells.

### Knowledge-guided comparison

Curated Cell Ontology profiles are ranked by BM25 marker breadth $B(c)$ and inverse-frequency-weighted panel containment $C(c)$:

$$
R(c)=\frac{1}{60+r_B(c)}+\frac{1}{60+r_C(c)}.
$$

The Reviewer queries with observed genes, programmes, tissue, assay modality, and the sibling distinction under consideration. Retrieval can introduce identities outside the initial candidate list and returns ontology relations, positive and negative markers, modality requirements, and provenance. The knowledge graph expands the set of hypotheses; query measurements determine their support.

Related clusters provide comparative context. A shared lineage marker can support a broad parent term without resolving a subtype, and a functional programme may occur across distinct identities. The relevant evidence is therefore a target-versus-reference contrast for the nearest competing explanation.

### Cluster revision

The Reviewer can respond in five ways:

- **Inspect:** request the smallest additional measurement that can distinguish competing identities.
- **Split:** separate $C_k$ into $C_{k1}$ and $C_{k2}$ only when cell-level biological differences remain after technical explanations are considered.
- **Merge:** combine populations only when they share a supported identity and no meaningful identity or state boundary would be lost.
- **Return to an ancestor:** report a supported higher-level term when finer alternatives cannot be distinguished.
- **Report:** assign the most specific supported identity and state to the cells for which the evidence applies.

For a split, the two resulting populations satisfy

$$
C_{k1}\cap C_{k2}=\emptyset,
\qquad
C_{k1}\cup C_{k2}=C_k.
$$

Separation in a UMAP, occurrence in a single donor, or a majority candidate is not sufficient evidence for a split. Revisions retain the observations and rationale that supported earlier conclusions.

### Meta Review and final annotation

**Meta Review is optional.** For a difficult cluster, the review request includes the draft annotation, competing terms, decisive measurements, counterevidence, and unresolved question. The returned opinion is stored with its source and is accepted only after its claims are checked against the measured results. It is not treated as an additional assay.

For the cells $S\subseteq C_k$ covered by a claim, let $E(S)$ contain the candidate terms whose identity evidence is supported, whose measurable contradictions have been resolved, and whose required assay modalities were observed.

$$
v^{\star}\in E(S),
\qquad
\mathrm{depth}(v^{\star})=\max_{v\in E(S)}\mathrm{depth}(v).
$$

The Reviewer assigns $v^{\star}$. If multiple alternatives remain supported and are incomparable in the ontology hierarchy, a supported common ancestor is assigned instead. Evidence strength is described as strong, tentative, or undetermined; these categories summarize the available support rather than model confidence.

The final annotation reports the identity, state, ontology reference, evidence strength, counterevidence, affected cells, and alternative interpretations that remain.

---

## Positioning

| Path | Examples | What scVerity adds |
| :--- | :--- | :--- |
| Reference mapping | SingleR and related methods | Manifold candidates become hypotheses checked against query measurements |
| Classification and retrieval | CellTypist, SCimilarity | Label-free populations, population evidence, knowledge-guided expansion, and explicit unresolved terms |
| Clustering with marker review | Manual or scripted annotation | Targeted evidence, split/merge decisions, ancestor-level annotation, and retained rationale |
| Knowledge and agent annotation | CASSIA, mLLMCelltype | A separate measured-evidence layer, cross-cluster comparison, cell-level applicability, and Meta Review |

Candidate scores are not treated as the final biological argument, and agent summaries are not treated as substitutes for measured statistics.

---

## Benchmark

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

## Case study

The case uses GSE249684, comprising pediatric thymus and adult peripheral-blood T cells from 13 donors. The analysis retains 78,228 cells after quality control and uses the original 11-cluster UMAP as a fixed reference. scVerity builds a traceable evidence trail from donor-matched RNA comparisons, paired T-cell receptor RNA, and the original population structure. This review corrects CD4/CD8 assignments and reassesses rare MAIT and iNKT cells.

Meta Review raises CD8 recall across donors from 61.25% to 74.22%. At the final stage, paired receptor and same-cell RNA evidence support 179 iNKT relabels and 432 MAIT relabels; 177/179 and 430/432 agree with the published sorting labels. Five-lineage accuracy increases from 52.29% to 56.63%, and Macro-F1 from 0.4304 to 0.4761.

![Animated scVerity case showing evidence review, relabeling, and cluster splitting](docs/assets/case-animation.gif)

The animation shows evidence review, candidate reassessment, relabeling, and cluster splitting in a local UMAP population.

---

## Cyto System

**Cyto** organizes virtual-cell modeling into composable, biologically grounded modules. Cyto.Identity addresses cell identity and state; the organization indexes perturbation-response, spatial, and other modules as they become available.

Explore **[Cyto-System](https://github.com/Cyto-System)**.

<p align="center"><sub>Developed by BGI Research and Zhongguancun Academy.</sub></p>
