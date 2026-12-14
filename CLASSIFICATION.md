# How records are classified

Every record in this catalogue is described with the framework of our Review of spatial omics data integration. The rules are short on purpose. They are applied by the daily update from the title and abstract of each new paper, so they ask only for what an abstract can answer, and they allow a paper to fit the framework partly or not at all.

## Terms

- A **dataset** is the measurements of one modality on one tissue section. Two modalities co-profiled on the same section are two datasets that share their cells or spots (or units that can be mapped to each other).
- **Integration** combines two or more spatial omics datasets.
- The **anchor** is what links the datasets: shared molecular features, shared cells or spots, or non-omics information such as histological images, section geometry or prior knowledge.

## 1. Regime

Ask two questions about the datasets that the method integrates: do they share cells or spots, and do they share molecular features?

| Regime | Shared cells or spots | Shared features | Typical case |
| --- | --- | --- | --- |
| horizontal | no | yes | the same modality in different sections, specimens, conditions or platforms; serial sections of one modality stay horizontal even when geometry helps to register them |
| vertical | yes | not required | several modalities co-profiled on the same section |
| mosaic | not required | partly | sections that overlap only partly in the modalities or feature panels measured on them |
| diagonal | no | no | different modalities on separate sections, linked by histology, geometry or prior knowledge |

- A method can support more than one regime. Record a regime only when the abstract describes data in that configuration, and separate several regimes with semicolons.
- A spatial dataset used only for training counts as one of the datasets. A co-profiled RNA and protein reference used to predict protein in RNA-only sections makes the setting mosaic. A reference whose two modalities come from adjacent sections makes it diagonal.

## 2. Fit

The four regimes do not cover every paper. State how well the record fits.

| Fit | Meaning | Regime field |
| --- | --- | --- |
| full | Two or more spatial omics datasets are modelled jointly or matched to each other, and the setting matches one or more regimes. | the regime or regimes |
| partial | Data are combined across sections, modalities or a reference, but the conditions of a regime hold only in part. The usual cases: one of the inputs is not a spatial omics dataset (a dissociated single-cell reference, an image or other non-omics measurement used as a second modality); the method was built for single sections and is extended to several that are processed jointly; or the datasets are stored or analysed side by side and not modelled jointly. | the nearest regime or regimes |
| outside | Nothing is combined across sections, modalities or a reference (for example, the analysis of single sections, also when a method is applied to several sections one at a time), or the setting resembles none of the regimes. | none |

- The nearest regime is the one the data would form if every input were a spatial omics dataset. A dissociated scRNA-seq reference combined with spatial transcriptomics is nearest to horizontal. An image of the same section used as a second modality is nearest to vertical.
- Extra inputs do not lower the fit when two or more spatial omics datasets are integrated. This holds for a single-cell reference, and for an image or section geometry that links the datasets as an anchor.
- Do not force a fit. When two values remain possible, choose the weaker one and name the stronger one in the note (for example, "Possibly full: ...").
- For partial and outside, say in the note what the setting is, in one sentence.
- Records marked partial or outside stay in the catalogue.

## 3. Output

The main output is the integration operation that the method performs. Downstream results, such as spatial domains or differential expression, go to other outputs. Use `other` as the main output only when no operation in the table is applied across the datasets.

| Output | What the method returns |
| --- | --- |
| harmonization | datasets in a shared representation with technical variation reduced, most often a batch-corrected embedding; this includes a joint embedding of datasets from separate sections |
| correspondence | matches between cells, spots or regions of different datasets |
| multimodal fusion | a joint representation of modalities co-profiled on the same cells or spots |
| registration and reconstruction | sections placed in a common coordinate frame, including three-dimensional reconstruction |
| imputation | estimates of features or modalities that were not measured |
| other | anything else; name it in a few words (for example, deconvolution) |

"Alignment" in an abstract can mean three of these operations: aligning embeddings is harmonization, matching cells or spots is correspondence, and aligning coordinates is registration.

## 4. Input

- **Data resolution**: cell, spot, both (written `cell; spot`), or `not stated`. The resolution may be taken from a named platform (for example, Visium is spot, MERFISH and Xenium are cell).
- **Extra input** beyond the spatial omics data: histology image, scRNA-seq reference, cell type labels, prior knowledge, paired training reference, or other (name it). Write `none` when no extra input is named. For a record classified from its abstract, `none` therefore means that the abstract names none.

## 5. Model class (optional)

Fill this only when the abstract states it plainly. Write `not assessed` when it does not, or when the method mixes several classes.

| Model class | Short description |
| --- | --- |
| probabilistic | a statistical model fitted by Bayesian or likelihood-based inference, without a neural encoder |
| deep generative | a neural model with a prior on its latent variables, or adversarial or diffusion-based generation |
| neural encoder | a deterministic network trained by a loss, such as a graph neural network or contrastive model |
| optimal transport or registration | the main computation is a coupling or a deformation between sections |
| factorization or linear | a low-rank linear decomposition of the expression matrix |
| feature engineering | neighbourhood features computed by a fixed rule and then clustered or reduced |

## 6. Who classified the record

- `review`: classified by the authors of the Review from the full primary publication (Fig. 2 and Supplementary Table 1 of the Review). The daily update does not change these rows.
- `tracker`: classified by the daily update from the title and abstract. These entries are provisional.

## Benchmarking records

Benchmarking records use the same regime and fit fields. Outputs evaluated are the integration operations that the study assesses, chosen as in section 3, also when an operation is scored through a downstream task such as domain detection. One more field states the kind of evidence:

- `independent benchmark`: the authors compare methods that are not their own. A benchmark that also proposes a small tool or metric remains an independent benchmark.
- `method-developer comparison`: a method paper whose comparison against other methods is the reason it is listed.
- `other`: name it in a few words (for example, community challenge).

## Columns added to the data files

`integrate_methods/methods.csv`: `method`, `fit`, `regime`, `primary_output`, `other_outputs`, `data_resolution`, `extra_input`, `model_class`, `classified_by`, `note`.

`integrate_benchmarking/benchmarks.csv`: `evidence_type`, `fit`, `regime`, `outputs_evaluated`, `classified_by`, `note`.

The six original columns (`source_id`, `doi`, `title`, `publication_date`, `date_found`, `url`) are unchanged.
