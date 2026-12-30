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
| partial fit | data are combined, but a regime's conditions hold only in part | 14 |
| outside | none of the four regimes describes the setting | 1 |

A method that supports several regimes is counted under each. Of the 104 methods, 72 were classified by the authors of the Review from the full publications, and 32 were classified by the daily update from the abstract and are provisional.

## File index

- [Integration methods](integrate_methods/README.md) — 104 records · [CSV](integrate_methods/methods.csv)
- [Classification rules](CLASSIFICATION.md)
- [Integration benchmarking](integrate_benchmarking/README.md) — 28 records · [CSV](integrate_benchmarking/benchmarks.csv)

## Today's additions (2026-12-30)

| Date added | Catalogue | Publication | Source | DOI | Published |
| --- | --- | --- | --- | --- | --- |
| 2026-12-30 | Methods | Integrating Nuclear Graph Interaction Features and Foundation Model's Embeddings in Histopathological Images: Regularized Association Analysis with Spatial Gene Expression. | [MED:43232289](https://europepmc.org/article/MED/43232289) | [10.1109/embc60369.2026.11836611](https://doi.org/10.1109/embc60369.2026.11836611) | 2026-07-01 |
| 2026-12-30 | Methods | Self-Supervised Learning of Molecular Image Representations for Cross-Sample and Multi-modal Integration in Mass Spectrometry Imaging. | [MED:43244903](https://europepmc.org/article/MED/43244903) | [10.1021/acs.analchem.6c06181](https://doi.org/10.1021/acs.analchem.6c06181) | 2026-12-28 |
| 2026-12-30 | Methods | stGPTNet: fine-tuning foundation models enables transferable domains in spatial transcriptomics. | [MED:43245065](https://europepmc.org/article/MED/43245065) | [10.1093/bioinformatics/btag954](https://doi.org/10.1093/bioinformatics/btag954) | 2026-12-28 |

Last updated: 2026-12-30 UTC

## Run log

- 2026-12-30 — 3 records added (Methods: 3, Benchmarking: 0).

[Full update log](UPDATE_LOG.md)
