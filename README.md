# Spatial-integrate-X

This catalogue tracks publicly indexed papers on spatial omics integration methods and benchmarking. Both catalogues are updated daily at 00:00 UTC.

> **Caveat:** An automated agent updates both catalogues daily. Results and classifications may contain errors. Please verify them against the original publications.

## How records are classified

Each record is described with the framework of our Review of spatial omics data integration: the integration regime, how well the paper fits it, the output, the input and, where known, the model class. The rules are in [CLASSIFICATION.md](CLASSIFICATION.md).

| Regime | What the integrated datasets share | Methods |
| --- | --- | --- |
| spatial horizontal | molecular features, measured in different sections | 58 |
| spatial vertical | cells or spots, co-profiled for several modalities | 27 |
| spatial mosaic | part of their features or modalities | 11 |
| spatial diagonal | neither; they are linked by histology, geometry or prior knowledge | 12 |
| partial fit | data are combined, but a regime's conditions hold only in part | 11 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 97 methods, 72 were classified by the authors of the Review from the full publications, and 25 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 97 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 25 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-16)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-16 | Methods | SCmapST enables single-cell spatial reconstruction by seeded matches-driven integration of single-cell and spatial transcriptomics. | [MED:43188266](https://europepmc.org/article/MED/43188266) | [10.1186/s13073-026-01778-9](https://doi.org/10.1186/s13073-026-01778-9) | 2026-09-23 |
| 2026-12-16 | Benchmarking | SpaRMA: Robust Multi-Slice Spatial Transcriptomics Integration via Masked Reconstruction and Multi-Positive Attention. | [MED:43177428](https://europepmc.org/article/MED/43177428) | [10.3390/biology15232241](https://doi.org/10.3390/biology15232241) | 2026-12-02 |

Last updated: 2026-12-16 UTC

## Run log

- 2026-12-16 — 2 records added (Methods: 1, Benchmarking: 1).

[Full update log](UPDATE_LOG.md)
