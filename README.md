# Spatial-integrate-X

This catalogue tracks publicly indexed papers on spatial omics integration methods and benchmarking. Both catalogues are updated daily at 00:00 UTC.

## How records are classified

Each record is described with the framework of our Review of spatial omics data integration: the integration regime, how well the paper fits it, the output, the input and, where known, the model class. The rules are in [CLASSIFICATION.md](CLASSIFICATION.md).

| Regime | What the integrated datasets share | Methods |
| --- | --- | --- |
| horizontal | molecular features, measured in different sections | 58 |
| vertical | cells or spots, co-profiled for several modalities | 27 |
| mosaic | part of their features or modalities | 10 |
| diagonal | neither; they are linked by histology, geometry or prior knowledge | 12 |
| partial fit | data are combined, but a regime's conditions hold only in part | 8 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 93 methods, 72 were classified by the authors of the Review from the full publications, and 21 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 93 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 23 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-13)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 | Methods | Achieving spatial multiomics diagonal integration from unaligned serial sections with DIME. | [MED:42648898](https://europepmc.org/article/MED/42648898) | [10.1101/gr.282244.126](https://doi.org/10.1101/gr.282244.126) | 2026-08-26 |
| 2026-12-13 | Methods | Alignment-aware spatial inference of differential expression across tissue sections with MAISE | [PPR:PPR1391230](https://europepmc.org/article/PPR/PPR1391230) | [10.64898/2026.12.09.772618](https://doi.org/10.64898/2026.12.09.772618) | 2026-12-12 |
| 2026-12-13 | Methods | DVCAlign: A Dual-View Graph Alignment Framework for Spatial Transcriptomics Data | [PMC:PMC13857919](https://europepmc.org/article/PMC/PMC13857919) | — | 2026-11-28 |
| 2026-12-13 | Methods | Mosaic integration of spatial multiomic data based on hierarchical graph contrastive learning with SpatialMOSI. | [MED:42486651](https://europepmc.org/article/MED/42486651) | [10.1101/gr.281568.125](https://doi.org/10.1101/gr.281568.125) | 2026-08-03 |
| 2026-12-13 | Methods | SpaRMA: Robust Multi-Slice Spatial Transcriptomics Integration via Masked Reconstruction and Multi-Positive Attention. | [MED:43177428](https://europepmc.org/article/MED/43177428) | [10.3390/biology15232241](https://doi.org/10.3390/biology15232241) | 2026-12-02 |
| 2026-12-13 | Methods | SpatialFuser: a unified framework for integrative analysis of unpaired spatial multi-omics data. | [MED:43172549](https://europepmc.org/article/MED/43172549) | [10.1016/j.jgg.2026.12.003](https://doi.org/10.1016/j.jgg.2026.12.003) | 2026-12-11 |
| 2026-12-13 | Benchmarking | Benchmarking computational methods for spatial multi-omics integration | [PPR:PPR1390876](https://europepmc.org/article/PPR/PPR1390876) | [10.64898/2026.12.10.772854](https://doi.org/10.64898/2026.12.10.772854) | 2026-12-11 |
| 2026-12-13 | Benchmarking | DVCAlign: A Dual-View Graph Alignment Framework for Spatial Transcriptomics Data | [PMC:PMC13857919](https://europepmc.org/article/PMC/PMC13857919) | — | 2026-11-28 |

Last updated: 2026-12-13 UTC

## Run log

- 2026-12-13 — 8 records added (Methods: 6, Benchmarking: 2).

[Full update log](UPDATE_LOG.md)
