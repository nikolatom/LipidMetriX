# LipidMetriX

**A web platform for mass-spectrometry lipidomics: from raw quantities to statistics, machine learning and
reports, in the browser.**

> This page describes the project. The source code is maintained privately by the
> **Lipidomics Core Facility, Danish Cancer Institute** (Copenhagen).
> For access or collaboration, contact the facility.

| | |
|---|---|
| **Where** | Lipidomics Core Facility, Danish Cancer Institute (head: Mesut Bilgin) |
| **My role** | Primary developer and maintainer, Nov 2022 – Dec 2025 |
| **Built on** | LipidQ, the facility's earlier R/Shiny tool (2017–2020) |
| **Stack** | R package with a Shiny app · Docker · ShinyProxy · Azure |

---

## What it does

A lipidomics experiment ends with a large table: hundreds of lipid species, measured in many samples, with internal
standards, blanks and missing values. LipidMetriX takes that table through the whole analysis, step by step or as one
automatic workflow, without the user writing code.

| Step | What happens |
|---|---|
| **Quantification** | Converts measured intensities to amounts using internal standards |
| **Data handling** | Filtering, merging, renaming and reshaping of samples and lipid classes |
| **Pre-processing** | Quality control, normalisation, batch correction, outlier handling and imputation of missing values (several methods) |
| **Fatty-acid aggregation** | Sums lipid species by fatty-acid composition and class |
| **Statistics** | Group comparisons (t-test, ANOVA, Mann–Whitney, Kruskal–Wallis, limma) with multiple-testing correction, at species, class and lipidome level |
| **Visualisation** | Heatmaps, PCA, UMAP, volcano, circos, UpSet and Venn plots, fatty-acid length and saturation profiles, ready for publication |
| **Machine learning** | Trains and evaluates classification models, ranks the most important lipids, and classifies new samples |
| **Multi-omics** | Integrates lipidomics with transcriptomics (DIABLO) |
| **Automatic workflow** | Runs the full chain with saved settings, for reproducible re-analysis |

Each step comes with a tutorial written for biologists.

## How it runs

Researchers use it in the browser. Each session gets its own container, which is destroyed when the session ends, so
one user's data is never visible to another.

```mermaid
flowchart LR
  U["Researcher<br/>(browser)"] -->|HTTPS| N["Nginx<br/>reverse proxy"]
  N --> S["ShinyProxy"]
  S -->|"one container<br/>per session"| C["LipidMetriX<br/>(Docker)"]
  C -->|results| U
  subgraph AZ["Azure virtual machine"]
    N
    S
    C
  end
```

It can also run locally with Docker or as an R package, and a lock file of exact package versions makes builds
reproducible.

## What I did

- Took over the facility's earlier tool, which covered quantification, heatmaps and PCA, and developed it into
  LipidMetriX: pre-processing, statistics, fatty-acid analyses, most visualisations, machine learning, multi-omics
  integration and the automatic workflow
- Packaged it with Docker and deployed it as a multi-user web service on Azure
- Extended the user tutorials to cover the new modules, and supported the facility's users and collaborators
- Built companion Python tools that use large language models to help interpret and report multi-omics results

## Related

- [CAMPP2](https://github.com/ELELAB/CAMPP2): my R/Bioconductor package for biomarker discovery from omics data
- Profile: [github.com/nikolatom](https://github.com/nikolatom) · [LinkedIn](https://www.linkedin.com/in/nikola-tom-682921159)
