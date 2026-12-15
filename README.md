# Signal Peptide Prediction in Eukaryotic Proteins

**Laboratory of Bioinformatics II · Group 10 · University of Bologna · 2026/2027**

Hector Eduardo Parga Najera, Fatemeh Bayat, Naveen Antony, Amirhossein Heidari and Aleksandr Vekovishchev

[Manuscript](manuscript/README.md) · [Scientific guide](docs/README.md) · [Notebooks](notebooks/README.md) · [Data](data/README.md) · [Results](results/README.md) · [Reproducibility](docs/reproducibility.md)

## Biological question

Secretory signal peptides (SPs) are short N-terminal sequences that direct newly synthesized proteins into the secretory pathway. Identifying them helps predict where proteins go in the cell. Their hydrophobic core can resemble a transmembrane (TM) helix near the start of a membrane protein, making the two difficult to distinguish.

We compared a von Heijne position-specific weight matrix (PSWM) with a support vector machine (SVM) for **protein-level SP detection**. The final SVM combines 31 sequence descriptors with the best match to a cleavage-site profile learned from training positives. This lets the classifier consider both the local sequence around a potential cleavage site and the broader N-terminal region.

## Main results

Within-class redundancy reduction yielded **10,184 proteins** from UniProtKB/Swiss-Prot. Training included 881 positives and 7,265 negatives. Benchmarking included 221 positives and 1,817 negatives.

| Measure | von Heijne | SVM + PSWM |
|---|---:|---:|
| Cross-validation MCC, mean ± SE | 0.667 ± 0.018 | 0.887 ± 0.014 |
| Benchmark MCC | 0.663 | 0.890 |
| Benchmark F1 | 0.700 | 0.902 |
| Benchmark false positives | 69 | 19 |
| Benchmark false negatives | 65 | 24 |

Both procedures used the same five training folds. Von Heijne used three folds to fit the matrix and one to select a threshold. The SVM used nested selection followed by a four-fold refit. Both methods used the remaining fold for testing. MCC denotes the Matthews correlation coefficient. SE is the sample standard deviation of five fold scores divided by the square root of five.

The SVM made **43 errors**, down from 134 for von Heijne. Negatives with a TM segment starting within the first 90 residues remained difficult. The SVM misclassified 11 of 203 such proteins (5.42%) and 8 of 1,614 other negatives (0.50%). See the [benchmark metrics](results/tables/05/3_2_benchmark_metrics.tsv) and [TM analysis](results/tables/05/4_1_fp_tm_analysis.tsv).

## Workflow

```mermaid
flowchart TD
    A["02a · Collect reviewed proteins"] --> B["02b · Cluster by class and assign splits"]
    B --> C["02c · Describe both splits"]
    B -->|Training folds| D["03 · Evaluate von Heijne"]
    B -->|Training folds| E["04 · Evaluate SVM with a PSWM fitted per subset"]
    D -.->|Scoring method only| E
    B -->|Training proteins| F["05 · Select and refit final predictors"]
    E -->|Sequence cache if compatible| F
    F --> G["05 · Benchmark and analyze errors"]
    B -->|Benchmark proteins| G
    D -->|CV summary| G
    E -->|CV summary| G
```

| Stage | Scientific guide | Notebook | Selected evidence |
|---|---|---|---|
| 02a | [Define the two classes](docs/02a_data_collection/README.md) | [Collection](notebooks/02a_data_collection.ipynb) | [Collected sequences and metadata](data/collected/) |
| 02b | [Reduce redundancy and assign folds](docs/02b_data_preparation/README.md) | [Preparation](notebooks/02b_data_preparation.ipynb) | [Prepared datasets](data/prepared/) |
| 02c | [Compare sequence and taxonomic profiles](docs/02c_data_analysis/README.md) | [Analysis](notebooks/02c_data_analysis.ipynb) | [Cleavage-site logo](results/figures/02c/4_3_training_cleavage_site_logo.pdf) |
| 03 | [Estimate a cleavage-site matrix](docs/03_von_heijne/README.md) | [von Heijne](notebooks/03_von_heijne_method.ipynb) | [CV summary](results/tables/03/5_5_cv_summary.tsv) |
| 04 | [Integrate PSWM scores into nested CV](docs/04_svm/README.md) | [SVM](notebooks/04_svm_method.ipynb) | [CV summary](results/tables/04/6_1_cv_summary.tsv) · [Rankings](results/tables/04/6_2_selected_features.tsv) |
| 05 | [Fit final models and interpret errors](docs/05_benchmarking/README.md) | [Benchmarking](notebooks/05_benchmarking_and_analysis.ipynb) | [Predictions](results/tables/05/3_1_benchmark_predictions.tsv) · [Confusion matrices](results/figures/05/3_2_benchmark_confusion.pdf) |

## What did the PSWM add?

We expanded a composition and hydropathy baseline with charge, helix propensity, TM tendency and regional descriptors. We then evaluated both feature sets with and without a continuous PSWM score. Each fitting subset supplied its own matrix. The [four experiments](notebooks/experiments/README.md) used the same folds and search rule.

| Features | PSWM | Role | CV MCC | CV F1 |
|---:|:---:|---|---:|---:|
| 22 | No | Composition and hydropathy baseline | 0.803 ± 0.014 | 0.824 ± 0.012 |
| 23 | Yes | Exploratory extension | 0.850 ± 0.010 | 0.866 ± 0.008 |
| 31 | No | Historical expanded baseline | 0.858 ± 0.010 | 0.873 ± 0.009 |
| 32 | Yes | **Canonical predictor** | 0.887 ± 0.014 | 0.899 ± 0.012 |

Mean outer-fold MCC increased by 0.047 and 0.029 on the two bases. These are descriptive differences between procedures that each selected their own settings.

## Scope and limitations

The group inspected the 31-feature benchmark before adopting the 32-feature configuration. Benchmark proteins never entered fitting or hyperparameter search, but the comparison that informed this choice remains exploratory. Residual sequence similarity, taxonomic imbalance and overlapping training folds also limit interpretation. See [scientific limitations](docs/limitations.md).

## Inspect or reproduce

Open the [saved outputs](results/README.md) for a read-only review. To reproduce the analysis in a separate working copy, use the [environment specification](environment.yml) and a Jupyter-compatible editor with the kernel working in `notebooks/`. The saved [prepared data](data/prepared/) allow a start at 02c, 03 or 04. Running cells can replace existing files. Read the [reproduction guide](docs/reproducibility.md) before execution.

## Manuscript and citation

The authors listed above are members of the Second Cycle Degree Programme in Bioinformatics, Department of Pharmacy and Biotechnology, University of Bologna. The group submitted *Weight matrices and support vector machines for signal peptide detection in eukaryotic proteins: a benchmark on a redundancy-reduced dataset* and its supplement as coursework on 14 December 2026.

[Read the manuscript (PDF)](manuscript/LB2_Group10_manuscript.pdf) · [Supplementary material (PDF)](manuscript/LB2_Group10_supplementary.pdf)

We thank the teaching staff of Laboratory of Bioinformatics II, especially Castrense Savojardo, for guidance on the experimental protocol. To cite the project software, use [CITATION.cff](CITATION.cff) and identify the revision you consulted.
