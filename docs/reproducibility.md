# Reproducing the analysis

[Project](../README.md) · [Notebook order](../notebooks/README.md) · [Dataset definitions](../data/README.md) · [Results](../results/README.md)

## Choose a starting point

| Goal | Start here | Required inputs |
|---|---|---|
| Inspect reported results | [Result index](../results/README.md) | Saved tables, PDFs and notebook outputs. No execution required. |
| Review the submitted model comparison | [Benchmark predictions](../results/tables/05/3_1_benchmark_predictions.tsv) and [metrics](../results/tables/05/3_2_benchmark_metrics.tsv) | Join by accession and model. The same protein occurs once for each method. |
| Reproduce the analysis with the reported splits | [02c](../notebooks/02c_data_analysis.ipynb), then [03](../notebooks/03_von_heijne_method.ipynb), [04](../notebooks/04_svm_method.ipynb) and [05](../notebooks/05_benchmarking_and_analysis.ipynb) | Four [prepared files](../data/prepared/), including the exact split and fold assignments |
| Repeat clustering and partitioning | [02b](../notebooks/02b_data_preparation.ipynb) | Four [collected files](../data/collected/) and MMseqs2 |
| Repeat live retrieval | [02a](../notebooks/02a_data_collection.ipynb) | Network access to UniProtKB. Current responses may differ from the saved snapshot. |

**Preserve the supplied files.** Use a separate working copy for execution. Notebook cells write to fixed filenames. Saving a notebook after execution also changes stored outputs and execution counters. Record the revision, environment and starting snapshot used for any new run.

## Environment

The saved canonical notebooks record Python 3.13.12. The local Conda environment was named `LB2` and the Jupyter kernel was displayed as `Python (LB2, WSL)`. The [environment specification](../environment.yml) records selected direct dependencies observed on Linux x86-64. It excludes unrelated local extensions. Transitive dependencies are not fully locked. A clean installation from this file has not been tested. The original [requirements file](../requirements.txt) remains available and pins only WebLogo and setuptools.

| Purpose | Observed packages |
|---|---|
| Kernel and retrieval | Python 3.13.12, IPython 9.17.1, ipykernel 7.3.0, requests 2.34.2 |
| Numerical analysis | NumPy 2.5.3, pandas 3.0.6, scikit-learn 1.9.1, Biopython 1.88 |
| Figures and progress | Matplotlib 3.11.2, seaborn 0.13.2, tqdm 4.70.1 |
| External tools | MMseqs2 18.8cc5c, WebLogo 3.7.12, Ghostscript 10.04.0 |
| Packaging | setuptools 80.9.0 for WebLogo’s use of `pkg_resources` |

For an isolated reconstruction, the following commands use the specification at the repository root and give the environment a separate name. The commands assume an existing Conda installation on Linux.

```bash
conda env create --name LB2-reproduction --file environment.yml
conda activate LB2-reproduction
python --version
mmseqs version
gs --version
command -v weblogo
```

Choose the environment’s Python interpreter in a Jupyter-compatible editor such as VS Code. The specification provides an IPython kernel. A notebook front end is supplied separately. The kernel must see the command-line programs on its PATH. MMseqs2 is used by 02b. In 02c and 05, WebLogo generates EPS and Ghostscript renders the exported PDF and inline PNG. The notebooks include a workaround for very small letters in the EPS.

## Working directories and dependencies

Run each canonical notebook from top to bottom with a fresh kernel whose working directory is `notebooks/`. The relative paths are part of the implementation. The full sequence is **02a → 02b → 02c → 03 → 04 → 05**. With the saved prepared files, 02c, 03 and 04 run independently. Stage 05 reads the two CV summaries for its comparison and can use compatible 04 caches.

| Stage | Files that execution can create or replace |
|---|---|
| 02a | `../data/collected/` FASTA and TSV pairs. The exact upstream release cannot be established from the exports alone. |
| 02b | `../data/mmseqs2/` working files and `../data/prepared/` including split and fold assignments |
| 02c | `../data/analysis/` context FASTAs and `../results/figures/02c/` PDFs |
| 03 | `../results/tables/03/` round and summary tables and `../results/figures/03/` |
| 04 | `../results/tables/04/` including matrices, contexts, feature caches, search and prediction records, and `../results/figures/04/` |
| 05 | `../results/tables/05/` including the fitted SVM pickle, matrices, threshold, predictions and error analyses, and `../results/figures/05/` |

The [feature exploration notebook](../notebooks/04_feature_exploration.ipynb) is optional. Its outputs are under the 04 `feature_exploration/` subdirectories. The [four experiments](../notebooks/experiments/README.md) use their respective directories as working directories, read `../../../data/prepared/` and write local `results/` trees. The historical 05 reads the main 03 summary and local 31-feature CV summary and writes into its own `benchmarking/` subdirectories. Printed paths in preserved outputs may refer to a previous location. Follow the current path definitions in the first cells.

## What is cached?

The canonical 04 notebook derives $n$ from fitting positives for each split. At a fixed $n$, the 31 sequence descriptors are deterministic functions of the input sequence. The notebook keeps training-wide tables in memory and checks [the disk cache](../results/tables/04/feature_cache/) for `training_features_n21.tsv` or `training_features_n22.tsv` as needed. For a missing length, it can reuse the 11 fixed-region columns and recompute the 20 fractions. It then selects rows by accession. Every PSWM is fitted separately. Its scores never enter this shared cache.

Stage 05 searches its own `feature_cache/` first and the 04 cache second. It checks ordered columns, the set of training accessions and values recomputed on a sample of rows (every 400th row). If no compatible table is available, it builds a training table under 05. Benchmark descriptors are calculated directly from sequences. The sample check is not a full integrity check. Keep caches paired with their source snapshot and definitions. For changed inputs, start with empty cache directories in a separate reproduction copy.

## Checking a reproduction

1. Confirm the [class and fold counts](02b_data_preparation/README.md) and accession assignments. The split uses seed 13 and depends on representative order. The Random Forest uses `random_state=0`.
2. Compare [03 round records](../results/tables/03/5_4_cv_per_round.tsv) and [04 outer predictions](../results/tables/04/6_1_cv_predictions.tsv). Each training accession should appear once in the SVM outer predictions. Compare mean fold metrics with mean fold metrics.
3. Check [final settings](../results/tables/05/2_2_svm_settings.tsv), the [threshold](../results/tables/05/1_2_von_heijne_threshold.tsv) and [confusion counts](../results/tables/05/3_2_benchmark_metrics.tsv). The 05 selection MCC is used to choose settings. It is distinct from nested CV and benchmarking.
4. To inspect the final predictor, use the [bundle description](05_benchmarking/README.md) and the notebook’s feature functions. Only load a pickle from a trusted source in a compatible environment. The TSVs allow inspection without deserialization.

Versions, clustering order, numerical libraries and rendering tools can affect a fresh run. The saved files document the reported analysis. See [limitations](limitations.md) for what the estimates support.
