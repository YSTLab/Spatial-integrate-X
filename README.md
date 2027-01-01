# Spatial-integrate-X

This catalogue tracks publicly indexed papers on spatial omics integration methods and benchmarking. Both catalogues are updated daily at 00:00 UTC.

> **Caveat:** An automated agent updates both catalogues daily. Results and classifications may contain errors. Please verify them against the original publications.

## How records are classified

Each record is described with the framework of our Review of spatial omics data integration: the integration regime, how well the paper fits it, the output, the input and, where known, the model class. The rules are in [CLASSIFICATION.md](CLASSIFICATION.md).

| Regime | What the integrated datasets share | Methods |
| --- | --- | --- |
| spatial horizontal | molecular features, measured in different sections | 64 |
| spatial vertical | cells or spots, co-profiled for several modalities | 28 |
| spatial mosaic | part of their features or modalities | 12 |
| spatial diagonal | neither; they are linked by histology, geometry or prior knowledge | 12 |
| partial fit | data are combined, but a regime's conditions hold only in part | 18 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 111 methods, 72 were classified by the authors of the Review from the full publications, and 39 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 111 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 29 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2027-01-01)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | Methods | 3D Spatial Biology via Reference-Free Coordinate Transforms | [PPR:PPR1405849](https://europepmc.org/article/PPR/PPR1405849) | [10.64898/2026.12.14.774000](https://doi.org/10.64898/2026.12.14.774000) | 2026-12-21 |
| 2027-01-01 | Methods | An energy-based model of transcript interactions reveals multiscale tissue architecture | [PPR:PPR1407172](https://europepmc.org/article/PPR/PPR1407172) | [10.64898/2026.12.29.777394](https://doi.org/10.64898/2026.12.29.777394) | 2026-12-31 |
| 2027-01-01 | Methods | ComFlow: an optimal transport framework for deciphering intra- and intercellular signaling landscapes in 2D and 3D tissue systems | [PPR:PPR1406202](https://europepmc.org/article/PPR/PPR1406202) | [10.64898/2026.12.18.775275](https://doi.org/10.64898/2026.12.18.775275) | 2026-12-21 |
| 2027-01-01 | Methods | GRACE: Spatial Domain Identification in Serial Sections via Spatial Expression Gradient Graph and Continual Learning | [PPR:PPR1406232](https://europepmc.org/article/PPR/PPR1406232) | [10.64898/2026.12.28.777211](https://doi.org/10.64898/2026.12.28.777211) | 2026-12-29 |
| 2027-01-01 | Methods | Integrating spatial multi-omics through adaptive microenvironment weighting with SIGMA | [PPR:PPR1406135](https://europepmc.org/article/PPR/PPR1406135) | [10.64898/2026.12.14.773525](https://doi.org/10.64898/2026.12.14.773525) | 2026-12-21 |
| 2027-01-01 | Methods | SPIC: Spatial reconstruction of scRNA-seq data via cross-modal manifold alignment. | [MED:43257819](https://europepmc.org/article/MED/43257819) | [10.1371/journal.pcbi.1015026](https://doi.org/10.1371/journal.pcbi.1015026) | 2026-12-30 |
| 2027-01-01 | Benchmarking | SPIC: Spatial reconstruction of scRNA-seq data via cross-modal manifold alignment. | [MED:43257819](https://europepmc.org/article/MED/43257819) | [10.1371/journal.pcbi.1015026](https://doi.org/10.1371/journal.pcbi.1015026) | 2026-12-30 |

Last updated: 2027-01-01 UTC

## Run log

- 2027-01-01 — 7 records added (Methods: 6, Benchmarking: 1).

[Full update log](UPDATE_LOG.md)
