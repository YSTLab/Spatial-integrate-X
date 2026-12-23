# Spatial-integrate-X

This catalogue tracks publicly indexed papers on spatial omics integration methods and benchmarking. Both catalogues are updated daily at 00:00 UTC.

> **Caveat:** An automated agent updates both catalogues daily. Results and classifications may contain errors. Please verify them against the original publications.

## How records are classified

Each record is described with the framework of our Review of spatial omics data integration: the integration regime, how well the paper fits it, the output, the input and, where known, the model class. The rules are in [CLASSIFICATION.md](CLASSIFICATION.md).

| Regime | What the integrated datasets share | Methods |
| --- | --- | --- |
| spatial horizontal | molecular features, measured in different sections | 60 |
| spatial vertical | cells or spots, co-profiled for several modalities | 27 |
| spatial mosaic | part of their features or modalities | 11 |
| spatial diagonal | neither; they are linked by histology, geometry or prior knowledge | 12 |
| partial fit | data are combined, but a regime's conditions hold only in part | 12 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 100 methods, 72 were classified by the authors of the Review from the full publications, and 28 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 100 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 27 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-23)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 | Methods | An agentic AI spatial molecular foundation model of the brain. | [MED:43224071](https://europepmc.org/article/MED/43224071) | [10.1038/s41592-026-03322-4](https://doi.org/10.1038/s41592-026-03322-4) | 2026-12-21 |
| 2026-12-23 | Methods | Atlas-Level Single-Cell and Spatial Transcriptomics Data Integration via PRIME. | [MED:43218273](https://europepmc.org/article/MED/43218273) | [10.1002/advs.79097](https://doi.org/10.1002/advs.79097) | 2026-12-20 |
| 2026-12-23 | Benchmarking | Atlas-Level Single-Cell and Spatial Transcriptomics Data Integration via PRIME. | [MED:43218273](https://europepmc.org/article/MED/43218273) | [10.1002/advs.79097](https://doi.org/10.1002/advs.79097) | 2026-12-20 |

Last updated: 2026-12-23 UTC

## Run log

- 2026-12-23 — 3 records added (Methods: 2, Benchmarking: 1).

[Full update log](UPDATE_LOG.md)
