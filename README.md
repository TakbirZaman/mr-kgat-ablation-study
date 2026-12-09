# MR-KGAT Ablation Study

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25021331.svg)](https://doi.org/10.5281/zenodo.25021331)

Supplementary code for the journal manuscript. This repository contains the eight
Jupyter notebooks used for the ablation study of the proposed **MR-KGAT** model
(Variant E) for drug side-effect prediction on a knowledge graph.

Each notebook differs only in the combination of three innovations that is
enabled, so the contribution of each component can be isolated:

| Innovation | Abbreviation in file names | Description |
|---|---|---|
| K-Bins degree-based stratification | `kbins` | Head-node degrees are discretized with `KBinsDiscretizer` and used as strata for stratified K-fold cross-validation. |
| 3-channel multi-relation graph | `3channel` | Background triples from three relations are added to the training graph: drug–side-effect (target), drug–drug chemical similarity, and drug–protein. |
| Relation-aware graph attention | `rel-attn` | Relation embeddings are included (L2-normalized) in the attention input of the graph attention layers. |

## Ablation configurations

File names encode the full configuration explicitly
(`<number>_mr-kgat_<variant>_kbins-<on/off>_3channel-<on/off>_rel-attn-<on/off>.ipynb`)
so that no file name has to be interpreted on its own.

| # | File name | K-Bins | 3-Channel | Rel. Attention | Setting |
|---|---|---|---|---|---|
| 01 | `01_mr-kgat_full-model_kbins-on_3channel-on_rel-attn-on.ipynb` | ON | ON | ON | Full proposed model |
| 02 | `02_mr-kgat_without-kbins_kbins-off_3channel-on_rel-attn-on.ipynb` | OFF | ON | ON | Leave-one-out: without K-Bins |
| 03 | `03_mr-kgat_without-3channel_kbins-on_3channel-off_rel-attn-on.ipynb` | ON | OFF | ON | Leave-one-out: without 3-channel graph |
| 04 | `04_mr-kgat_without-rel-attn_kbins-on_3channel-on_rel-attn-off.ipynb` | ON | ON | OFF | Leave-one-out: without relation-aware attention |
| 05 | `05_mr-kgat_kbins-only_kbins-on_3channel-off_rel-attn-off.ipynb` | ON | OFF | OFF | Single innovation: K-Bins only |
| 06 | `06_mr-kgat_3channel-only_kbins-off_3channel-on_rel-attn-off.ipynb` | OFF | ON | OFF | Single innovation: 3-channel only |
| 07 | `07_mr-kgat_rel-attn-only_kbins-off_3channel-off_rel-attn-on.ipynb` | OFF | OFF | ON | Single innovation: relation-aware attention only |
| 08 | `08_mr-kgat_baseline_kbins-off_3channel-off_rel-attn-off.ipynb` | OFF | OFF | OFF | Baseline: all innovations off |

## Running

The notebooks were developed for Kaggle. Each notebook installs its own
dependencies (`torch`, `pandas`, `scikit-learn`, `matplotlib`, `tqdm`) in its
first code cell, loads the dataset from the Kaggle input paths referenced in
the *Dataset Loading* section, and writes checkpoints and the metrics summary
(`*_metrics_summary.csv`) to `/kaggle/working/`. Training uses
`N_FOLDS`-fold cross-validation with the seed and hyperparameters defined in
each notebook.

## Dataset

Public dataset (CC0 1.0):
<https://www.kaggle.com/datasets/takbirzamannahin/stitch-sider-dataset>

It contains `sider.tsv` (SIDER drug side-effect associations),
`stitch_chch.tsv` (STITCH chemical–chemical channel), and
`stitch_chg.tsv` (STITCH chemical–gene channel), which the notebooks attach
from `/kaggle/input/`.

## Renaming note

The notebooks were renamed from their original working titles
(`ProvaE.ipynb`, `K-Bins ON .ipynb`, `3-Channel OFF.ipynb`, …) to the explicit
names above, and the title/`Ablation setting` header of each notebook was
corrected to match the configuration actually implemented in its code.
No model, training, or evaluation code was changed during renaming.

## Licence and citation

The code in this repository is released under the MIT Licence (see
`LICENSE`). The dataset is released under CC0 1.0 (see the Dataset section
above). If you use this code, please cite it using `CITATION.cff`
(DOI: [10.5281/zenodo.25021331](https://doi.org/10.5281/zenodo.25021331), concept DOI covering all versions).
