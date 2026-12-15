# Notebook guide

[Project](../README.md) · [Methods](../docs/README.md) · [Reproducibility](../docs/reproducibility.md) · [Output index](../results/README.md)

Open the saved notebooks to inspect code, plots and observations. A complete reconstruction follows the order below. Use `notebooks/` as the kernel working directory for these files. Paths such as `../data/prepared/` resolve from here.

| Stage | Reads | Writes |
|---|---|---|
| [02a · Data collection](02a_data_collection.ipynb) | Live UniProtKB REST results | [Collected sequences and metadata](../data/collected/) |
| [02b · Data preparation](02b_data_preparation.ipynb) | Collected FASTA and TSV files | Local MMseqs2 intermediates and [representatives with splits](../data/prepared/) |
| [02c · Data analysis](02c_data_analysis.ipynb) | Prepared data | [Context alignments](../data/analysis/) and [descriptive figures](../results/figures/02c/) |
| [03 · von Heijne](03_von_heijne_method.ipynb) | Prepared training proteins | [CV records](../results/tables/03/) and [figures](../results/figures/03/) |
| [04 · SVM + PSWM](04_svm_method.ipynb) | Prepared training proteins | [Cached sequence features, fitted matrices and CV records](../results/tables/04/) and [figures](../results/figures/04/) |
| [05 · Final models and analysis](05_benchmarking_and_analysis.ipynb) | Both prepared splits, 03 and 04 summaries, compatible caches when available | [Predictors, benchmark predictions and error tables](../results/tables/05/) and [figures](../results/figures/05/) |

With the saved prepared files, 02c, 03 and 04 can each start independently. They do not share live kernel state. The scoring method carries from 03 to 04, while each SVM fit learns its own PSWM. Stage 05 reads the CV summaries for reporting and selects its final settings separately.

## Supporting material

- [04 feature exploration](04_feature_exploration.ipynb) describes the 11 non-composition sequence descriptors on training data. It writes [a descriptive table](../results/tables/04/feature_exploration/1_7_training_feature_summary.tsv) and [three figures](../results/figures/04/feature_exploration/).
- [Experiments](experiments/README.md) preserves the four descriptor sets and the earlier 31-feature benchmark. Each experiment runs from its own directory. Saved output paths can predate promotion of the 32-feature evaluation.
- [Archive](archive/README.md) contains teaching and development material outside the main workflow.

Running notebooks can replace the files linked above. Preserve the supplied tree and use a separate copy for reproduction.
