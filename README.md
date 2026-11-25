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

**Cyto.Identity** is the cell-identity module of the **Cyto virtual cell model family**, jointly developed by **BGI Research** and **Zhongguancun Academy**. Its current implementation, **scVerity**, separates the production of plausible labels from the establishment of their biological support in the query sample. The system combines a continuous manifold candidate generator, cluster-level molecular measurements, ontology and knowledge-graph constraints, and an iterative Analyst/Reviewer review loop.

> **Reference corpus:** 8,718,924 cells and 203 Cell Ontology labels. **Per-cell output:** up to five ranked candidate identities. **Final output:** an ontology-linked identity and state record with evidence, support grade, member scope, and review history for each final cluster.

---

## Why verification is required

### 1. Continuous variation provides local biological context

Single-cell atlases capture continuous changes along differentiation, activation, and tissue adaptation. Related cells can therefore be close in expression space while legitimate ontology terms span several transcriptional states. A global embedding or nearest-neighbour score can place a cell near the correct lineage yet still fail to distinguish its nearest sibling subtype.

scVerity models this local structure directly. Scale-invariant expression views, cell-conditioned geometry, and multiple prototypes per ontology term retain related and multimodal alternatives instead of forcing an early single-label decision. The resulting candidate list provides local biological context and broad hypothesis coverage for later verification.

### 2. Partial discreteness exposes diversity and heterogeneity

Cell populations are not uniformly discrete. A cluster may contain several identities, a single identity may occupy several states, and some distinguishing attributes may be observed only through another assay. Treating a cluster as one label by majority vote hides these distinctions.

scVerity therefore treats **cluster membership** and **identity assignment** as separate objects. It evaluates combinations of lineage, differentiation, functional programme, tissue context, and technical risk. Recentring, splitting, merging, or falling back to a parent term changes the claim and its applicable members, not the underlying measurements.

> **Cell annotation = high-recall candidates from a continuous manifold and knowledge graph + measurable local-population evidence from the Analyst Agent + the finest supported label under Reviewer constraints.**

---

## System overview

[![scVerity framework: Adaptive Manifold Provider, Analyst Agent, Per-Cluster Report, Reviewer Agent, knowledge graph, expert Meta Review, and final evidence-linked annotation](docs/assets/scverity-framework.png)](docs/assets/scverity-framework.pdf)

*Click the figure to open the vector PDF. Blue denotes data and computation, teal denotes evidence and decisions, and amber dashed paths denote targeted re-analysis, regrouping, and optional review.*

| Stage | Question answered | Main output |
| :--- | :--- | :--- |
| **Adaptive Manifold Provider** | Which identities are plausible for each cell? | Up to five ontology candidates with ranks and scores |
| **Analyst Agent** | What do the query measurements show for this local population? | Label-free memberships and a Per-Cluster Report |
| **Reviewer Agent** | Which identity is supported, and what could still change the decision? | A targeted evidence request, a grouping decision, or a supported annotation |
| **Knowledge Graph** | What do definitions, sibling terms, marker panels, tissue context, and modality requirements imply? | Ranked, provenance-linked hypotheses and constraints |
| **Expert Meta Review** | Does an unresolved interpretation need an independent specialist opinion? | Retained free-text review for the Reviewer to verify |
| **Ontology-constrained release** | What is the most specific label justified on these members? | Identity, state, support grade, evidence, scope, and stop reason |

The workflow is deliberately asymmetric. The Provider supplies hypotheses. Fixed bioinformatics scripts calculate measurements. The Analyst interprets local measurements. The Reviewer maintains cross-cluster context, consults external knowledge, and decides the next action. Ground-truth labels are excluded from preparation, retrieval, and decision prompts.

---

## From candidates to evidence-supported identities

### 1. Candidate generation: learn local geometry and retain alternatives

The **Adaptive Manifold Provider (AMP)** is a candidate distribution generator trained on the reference corpus above. Each cell is represented through three complementary, scale-invariant views:

1. the within-cell ordering of expressed genes;
2. detection support across the assayed gene panel;
3. coordinated activity over gene programmes inferred from soft gene-to-programme memberships.

The three views are fused into a unit-normalized cell representation. A cell-conditioned low-rank metric then stretches only the local directions that are informative around the query state:

$$
G_i = I + \frac{1}{r_L}L_i^\top L_i,
\qquad
D_{icr} = (z_i-\mu_{cr})^\top G_i(z_i-\mu_{cr}).
$$

Here, $z_i$ is the cell representation and $\mu_{cr}$ is prototype $r$ of candidate class $c$. Several prototypes allow one ontology term to cover multiple transcriptional states or modes. Direct lineage-conditioned classification, cosine prototype matching, and local metric matching are combined through uncertainty-routed weights. A hierarchy-compatible training objective accommodates reference labels annotated at different ontology depths.

The Provider returns the top $K$ classes, currently at most five:

- **Scope:** per-cell hypotheses, not cluster annotations.
- **Use:** ranks and scores guide which identities to compare.
- **Constraint:** candidate scores are not treated as calibrated correctness probabilities or as substitute measurements.
- **Boundary:** Provider outputs, embeddings, and evaluation labels do not define the Analyst's initial clusters.

The retained candidates maximize coverage for downstream testing. A term outside the top five can still enter through expression-guided knowledge retrieval when the observed programme does not support any retained candidate.

### 2. Analyst Agent: turn candidates into measurable, population-level questions

#### Label-free preparation

The Analyst workflow starts from the raw expression matrix and sample metadata. The fixed preparation script currently performs:

1. technical QC based on library depth, detected genes, and source/donor strata, excluding zero-count cells over the assayed panel while retaining interpretable partial quality information;
2. normalization of each retained cell to 10,000 counts over the full jointly assayed panel, followed by `log1p`;
3. selection of up to 2,000 highly variable genes by a cross-source ranking;
4. PCA using up to the first 50 available components;
5. a two-dimensional UMAP layout;
6. construction of a new Euclidean $k$-nearest-neighbour graph on the UMAP coordinates, with $k=15$ by default;
7. Leiden clustering on the fuzzy-weighted graph, with comparisons across resolutions and seeds.

These steps use no Provider representation, Provider prediction, or evaluation label. The reported benchmark uses frozen, matched initial memberships across methods; the current raw-count workflow follows the label-free geometry above.

Clusters are **research units**, not labels. A true type may span several clusters, and one cluster may contain multiple types or states. The workflow therefore preserves cell-level differences inside every group.

#### Candidate aggregation

Only after memberships are established does the Analyst link cells to their Provider candidates. For each cluster it records:

- prediction coverage and members without predictions;
- how often each term is the first-ranked candidate;
- how often each term appears anywhere in the top five;
- candidate ranks, score distributions, and overlap between candidate sets;
- minority, low-support, and locally anomalous members, indexed by cell and sample;
- sample, donor, condition, and batch composition of every observed pattern.

This is a **composition summary**, not a vote. A majority candidate can be wrong for a mixed population, while a minority candidate may reveal a biologically meaningful subpopulation. Original names and normalized ontology names remain linkable, and parent and child terms are retained separately.

#### Targeted evidence

The Analyst selects fixed tools according to the scientific question. Typical measurements include:

| Question | Measurement |
| :--- | :--- |
| Is a proposed identity supported? | Coverage, expression, detection fraction, and coordinated expression of its defining programme |
| Can the nearest sibling be excluded? | Targeted candidate-versus-reference contrasts, effect sizes, detection differences, and negative evidence |
| Is a candidate missing? | Complete marker rankings, exploratory contrasts, functional programmes, and expression-guided knowledge lookup |
| Does a programme describe identity or state? | Programme scores and enrichment relative to appropriate references |
| Is heterogeneity hiding in the cluster? | Cell-level co-detection, local structure, endpoint comparisons, and sample-wise composition |
| Could a technical factor explain the signal? | Depth, doublet, ambient RNA, batch, and assay-coverage checks within their actual scope |

Every result reports its unit, denominator, comparison group, and measurement coverage. A feature that was never assayed is not equivalent to a feature that was measured and contradicted. Statistical significance from a partition discovered in the same data is labelled exploratory rather than independent confirmation.

#### Per-Cluster Report

Each cluster receives a structured evidence card spanning three biological questions and three recording layers:

| Dimension | Internal measurement | External comparison | Action record |
| :--- | :--- | :--- | :--- |
| **Identity path** | Observed lineage, differentiation, and functional features; minority members | Candidate definition, sibling distinctions, support and alternatives | Refine, request evidence, name, or retain uncertainty |
| **Technical risk** | Quality, sample composition, doublets, ambient RNA, and coverage | Which risk could affect which claim | Keep, control, recheck, or limit the claim |
| **Evidence conflict** | Conflicting or mixed observations at cell level | Whether explanations are compatible and what remains missing | Select a discriminating test, regroup, or escalate |

Every candidate requirement is recorded as **supported (`SUP`)**, **insufficiently resolved (`UNK`)**, **contradicted (`CON`)**, or **not measured (`N/A`)**. Missing surface-protein, spatial, or receptor evidence remains `N/A`; it does not become evidence against an RNA-supported claim. Each Per-Cluster Report is indexed to the original measurement rows so the Reviewer can inspect a gene, cell group, donor subset, or ranked table without copying raw matrices into a language-model prompt.

### 3. Knowledge Graph: constrain recall and expose discriminating knowledge

The Knowledge Graph links Cell Ontology terms to curated marker panels, tissue contexts, sibling relations, and assay-modality requirements. It integrates the ontology hierarchy with provenance-tracked candidate profiles from CellMarker 2.0 and PanglaoDB. For an observed local population, two retrieval channels rank candidate profiles:

- **BM25 breadth** rewards coverage of informative positive markers;
- **panel containment** rewards the fraction of a curated panel observed in the population.

The two rankings are combined by reciprocal rank fusion. Retrieval is bidirectional: a candidate can be expanded into its definition and nearest alternatives, and observed genes or programmes can be used to retrieve identities not present in the Provider's top five.

The Reviewer writes a focused query containing the candidate and aliases, observed gene combination or function, species, tissue, assay modality, and the exact distinction it needs. Returned records retain:

- ontology identifiers and parent/child relations;
- positive and negative marker evidence;
- tissue and assay context;
- source provenance and modality;
- sibling terms and contradictory requirements.

Knowledge retrieval expands the hypothesis space; it does not prove a label. The Reviewer checks every proposed explanation against measurements from the current cells. Retrieval count, graph degree, and textual agreement do not increase evidence grade. A knowledge gap is recorded as a coverage limitation rather than interpreted as evidence that a cell type does not exist.

### 4. Reviewer Agent: compare populations and choose the next scientific action

The Reviewer maintains an **All-Cluster Context** that grows as clusters are reviewed. It indexes:

1. members, size, donor and condition composition, and split/merge ancestry;
2. Provider coverage, top-five composition, minority members, and uncertainty;
3. measured expression, detection, programme, and targeted contrasts;
4. quality and assay coverage;
5. current identity and state hypotheses with support grade and counterevidence;
6. dependencies on other clusters and outstanding comparisons.

The Reviewer does not pool every long table into its context. It first selects relevant references by biological relation and expression evidence, then reads the necessary summary or underlying row. A previously reviewed cluster is a source of measurements, not automatic truth. Its label remains a hypothesis when used for a new comparison.

#### Cross-cluster comparison

A comparison asks whether a feature is **shared across related populations** or **specific enough to distinguish the current candidate**. A broad T-cell marker can support the parent lineage without resolving a T-cell subtype. A cytotoxic programme can be shared by T and NK cells and does not by itself establish a shared identity. A cluster mean that contains two marker sets is not sufficient for either label; the system checks whether those signals occur in the same cells, separate cells, or only one observable subset.

#### Decision logic

The Reviewer chooses one of five outcomes:

| Outcome | Condition | Result |
| :--- | :--- | :--- |
| **Request evidence** | A feasible measurement can distinguish current alternatives | A focused task naming the cells, reference, observation, and how each result would change the decision |
| **Split** | Cell-level differences define distinct biological components and survive technical explanations | Local geometry is refitted when needed; descendant clusters re-enter review |
| **Merge** | Multiple clusters share a supported identity and the original boundary no longer carries a meaningful identity or state difference | Exact member union is used; the graph is rebuilt only when a new structural question requires it |
| **Reconsider / fall back** | The available measurements do not distinguish finer candidates | The claim returns to the most specific supported ancestor; finer alternatives remain recorded as unresolved |
| **Annotate and stop** | The definition is supported, the nearest alternative is distinguished, and remaining counterevidence is handled | Report the supported identity and state on the declared member scope |

Splits require direct evidence, not UMAP separation alone. Merges require shared identity evidence and evidence that a meaningful boundary would not be erased. Rare members, single-donor patterns, and local gaps are questions for review; they are not automatic new types. Continuous expression can reflect activation, cell cycle, or a transition, and is separated from the stronger biological interpretation of "transition" unless lineage or time-resolved evidence supports it.

Grouping and annotation are **revisable**. Every membership change, evidence state, decision, and transition is logged. New subgroups inherit the parent's review budget; merged groups inherit the maximum budget already used by their sources. Measurements remain attached to their original cell scope and are reused only when still applicable.

### 5. Expert Meta Review: inspect difficult interpretations

Meta Review is optional and targeted. It is used when a consequential identity or grouping conflict remains, or when the next discriminating question needs a specialist interpretation. It is not a mandatory vote and does not replace an unmeasured assay.

The review card contains:

- the draft annotation and its member scope;
- competing ontology terms or explanations;
- decisive observations, counterevidence, and supporting figures;
- the unresolved question;
- references to the Per-Cluster Report and original results.

The **Expert Meta Review Memory** retains the free-text opinion, source, and provenance. The Reviewer then verifies any proposed identity or numerical claim against the original data. A suggested test returns to the Analyst. An unverified opinion remains provisional and cannot be used to raise support grade. If the Reviewers disagree, both evidence-linked positions are retained rather than forced into consensus.

The recorded airway demonstration used an independent automated specialist model, not a human annotation or a direct label overwrite.

### 6. Ontology-constrained release: publish the support, not just the name

For final cluster $C_k$ and declared member scope $S \subseteq C_k$, a candidate ontology term $v$ is eligible for release when:

1. its defining identity evidence is supported on $S$;
2. no blocking measurable contradiction remains;
3. the modalities required for that specific claim were observed.

The Reviewer reports the **most specific eligible identity**. If the nearest alternatives remain indistinguishable, it reports a supported common ancestor and preserves the finer candidates as unresolved. An unavailable modality such as surface protein or spatial context restricts only the claims that require it.

Support is graded separately for identity and state:

- **Strong:** the defining features are supported, nearest alternatives are distinguished, the applicable members are clear, and material counterevidence is addressed.
- **Tentative:** a discriminating observation favours the claim, but a material alternative or coverage issue remains.
- **Undetermined:** the available observations do not distinguish the alternatives.

These grades describe the current evidence, not the model's confidence. A cluster-level claim is also separated from the question of whether that claim applies to every member. Unresolved cells retain their own alternative or pending status rather than inheriting a majority label.

Each final record contains the identity, state, ontology reference, support grade, decisive evidence, counterevidence, applicable members, unresolved alternatives, stop reason, and links to the measurement and decision history. One review round consists of one completed Analyst report and one substantive Reviewer decision. The current protocol allows up to five completed rounds per group; stopping at the budget is a resource boundary and does not increase confidence.

---

## How scVerity differs from candidate-only annotation

Each annotation family remains useful for the task it was designed to solve. scVerity focuses on the step after a model has proposed a label: deciding which proposal is supported by the current sample.

| Representative path | Examples | Primary strength | What scVerity adds |
| :--- | :--- | :--- | :--- |
| Reference mapping and label transfer | SingleR and related reference-based methods | Fast transfer from annotated atlases | Manifold candidates become hypotheses that are verified against local query measurements |
| Supervised classification and representation retrieval | CellTypist, SCimilarity | Efficient closed-vocabulary prediction and embedding similarity | Label-free query clusters, population-level evidence, knowledge-guided candidate expansion, and explicit handling of unresolved terms |
| Unsupervised clustering plus marker annotation | Manual or scripted marker review | Interpretable gene-level evidence | A repeatable Analyst/Reviewer loop that can request targeted evidence, split mixed groups, merge supported groups, and return to an ancestor |
| Knowledge- and agent-assisted annotation | CASSIA, mLLMCelltype | Flexible marker and ontology interpretation | A separate measured-evidence layer, cross-cluster context, member-scoped release, versioned decisions, and optional Meta Review |

The key distinction is architectural: a candidate score is not treated as the final biological argument, and an agent summary is not treated as a substitute for a measured statistic.

---

## Six-dataset benchmark

Each entry reports **ontology-compatible accuracy / Macro-F1 (%)**. Higher is better. The highest accuracy and the highest Macro-F1 are marked separately in each row, including rows where different methods achieve the two maxima.

[![Three-line table comparing scVerity, SCimilarity, CellTypist, SingleR, CASSIA, and mLLMCelltype across six datasets](docs/assets/benchmark.svg)](docs/assets/benchmark.png)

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

The action replay follows the review loop as scores, candidate decisions, local UMAP populations, relabelling, and evidence checks accumulate. It illustrates how a grouping can be inspected and revised rather than accepting the first cluster-level majority label.

[![Animated scVerity case showing Agent Review, Inspect, Relabel, Consult, Split, Retain, and Defer actions alongside local UMAP populations](docs/assets/fig1-action.gif)](docs/assets/fig1-action.mp4)

**[Watch the full MP4](https://github.com/Cyto-System/Cyto.Identity/blob/main/docs/assets/fig1-action.mp4)** &nbsp;|&nbsp; **[Download MP4](https://raw.githubusercontent.com/Cyto-System/Cyto.Identity/main/docs/assets/fig1-action.mp4)**

The animation is an interface and decision-path replay. The quantitative claim is the benchmark; the case is not counted as an additional benchmark sample.

---

## Cyto System

**Cyto** organizes virtual-cell modeling into composable, biologically grounded modules. Cyto.Identity addresses cell identity and state. The family also includes modules for perturbation-response prediction and spatial transcriptomics, with additional releases indexed through the organization.

Explore **[Cyto-System](https://github.com/Cyto-System)** for the current model family and release status.

<p align="center"><sub>Developed by BGI Research and Zhongguancun Academy.</sub></p>
