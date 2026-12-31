# Spatial-integrate-X

This catalogue tracks publicly indexed papers on spatial omics integration methods and benchmarking. Both catalogues are updated daily at 00:00 UTC.

> **Caveat:** An automated agent updates both catalogues daily. Results and classifications may contain errors. Please verify them against the original publications.

## How records are classified

Each record is described with the framework of our Review of spatial omics data integration: the integration regime, how well the paper fits it, the output, the input and, where known, the model class. The rules are in [CLASSIFICATION.md](CLASSIFICATION.md).

| Regime | What the integrated datasets share | Methods |
| --- | --- | --- |
| spatial horizontal | molecular features, measured in different sections | 62 |
| spatial vertical | cells or spots, co-profiled for several modalities | 27 |
| spatial mosaic | part of their features or modalities | 11 |
| spatial diagonal | neither; they are linked by histology, geometry or prior knowledge | 12 |
| partial fit | data are combined, but a regime's conditions hold only in part | 15 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 105 methods, 72 were classified by the authors of the Review from the full publications, and 33 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 105 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 28 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-31)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31 | Methods | Histology-guided modeling of anisotropic diffusion and effective signaling range in spatial transcriptomics | [PPR:PPR1404601](https://europepmc.org/article/PPR/PPR1404601) | [10.64898/2026.12.18.775199](https://doi.org/10.64898/2026.12.18.775199) | 2026-12-29 |

Last updated: 2026-12-31 UTC

## Run log

- 2026-12-31 — 1 record added (Methods: 1, Benchmarking: 0).

[Full update log](UPDATE_LOG.md)
