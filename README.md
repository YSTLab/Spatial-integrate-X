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
| partial fit | data are combined, but a regime's conditions hold only in part | 10 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 96 methods, 72 were classified by the authors of the Review from the full publications, and 24 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 96 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 24 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-15)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-15 | Methods | Integrated Spatial Analysis of Atomic Force Microscopy and Transcriptomics Dissects Biophysical Properties of Tumor Ecosystems. | [MED:43152757](https://europepmc.org/article/MED/43152757) | [10.1158/0008-5472.can-25-1550](https://doi.org/10.1158/0008-5472.can-25-1550) | 2026-12-08 |
| 2026-12-15 | Methods | MetaboCast: predicting spatial metabolite maps from spatial transcriptomics with per-ion reliability | [PPR:PPR1391857](https://europepmc.org/article/PPR/PPR1391857) | [10.21203/rs.3.rs-11851042/v1](https://doi.org/10.21203/rs.3.rs-11851042/v1) | 2026-12-14 |
| 2026-12-15 | Methods | Spatially extended Flow Phixer (SpeF-Phixer): A spatially extended &lt;i&gt;ϕ&lt;/i&gt;-mixing framework for spatial regulatory motif discovery in reconstructed gene fields. | [MED:43182367](https://europepmc.org/article/MED/43182367) | [10.1016/j.jpi.2026.100752](https://doi.org/10.1016/j.jpi.2026.100752) | 2026-11-05 |
| 2026-12-15 | Benchmarking | MetaboCast: predicting spatial metabolite maps from spatial transcriptomics with per-ion reliability | [PPR:PPR1391857](https://europepmc.org/article/PPR/PPR1391857) | [10.21203/rs.3.rs-11851042/v1](https://doi.org/10.21203/rs.3.rs-11851042/v1) | 2026-12-14 |

Last updated: 2026-12-15 UTC

## Run log

- 2026-12-15 — 4 records added (Methods: 3, Benchmarking: 1).

[Full update log](UPDATE_LOG.md)
