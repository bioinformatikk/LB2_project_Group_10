# Laboratory of Bioinformatics 2 - Group 10

Project on signal-peptide prediction in eukaryotic proteins.

The active project notebooks correspond one-to-one with the course parts and use the same identifiers. Supplementary notebooks provide worked examples and feature exploration.

## Repository structure

```text
LB2_project_Group_10/
|-- notebooks/
|   |-- 02a_data_collection.ipynb
|   |-- 02b_data_preparation.ipynb
|   |-- 02c_data_analysis.ipynb
|   |-- 03_von_heijne_method.ipynb
|   |-- 04_svm_method.ipynb
|   |-- 04_feature_exploration.ipynb
|   |-- 05_benchmarking_and_analysis.ipynb
|   |-- experiments/
|   |   |-- 04_svm_22/
|   |   |-- 04_svm_23_pswm/
|   |   |-- 04_svm_31/
|   |   `-- 04_svm_32_pswm/
|   `-- archive/
|-- data/
|   |-- collected/
|   |-- prepared/
|   `-- analysis/
|-- results/
|   |-- figures/
|   |   |-- 02c/
|   |   |-- 03/
|   |   |-- 04/
|   |   `-- 05/
|   `-- tables/
|       |-- 03/
|       |-- 04/
|       `-- 05/
|-- docs/
|   |-- 04_feature_candidates.md
|   `-- notes.txt
|-- .gitignore
|-- requirements.txt
`-- README.md
```

- `notebooks/`: main course notebooks and supplementary examples/exploration.
- [05 benchmarking and analysis](notebooks/05_benchmarking_and_analysis.ipynb): canonical 32-feature SVM + PSWM workflow executed and checked, with saved final predictors, benchmarking/error analyses and completed interpretations; ready for the professor's review.
- [04 feature exploration](notebooks/04_feature_exploration.ipynb): training profiles and distributions for the 11 non-composition sequence descriptors, with observations.
- `notebooks/experiments/`: SVM variants and the [historical 31-feature baseline](notebooks/experiments/04_svm_31/04_svm_31.ipynb), each with separate outputs. Its [benchmark notebook](notebooks/experiments/04_svm_31/05_benchmarking_and_analysis_31.ipynb) preserves the previous 05 execution and predictor.
- `notebooks/archive/`: archived notebooks.
- `data/`: positive and negative datasets in TSV and FASTA formats.
- `data/collected/`: preliminary UniProt datasets.
- `data/prepared/`: representative sequences and metadata, including split and CV fold assignments.
- `data/analysis/`: cleavage-site FASTA windows for training and benchmarking.
- `results/figures/02c/`: exported data-analysis figures.
- `results/figures/03/`: PSWM, validation-score, precision–recall and CV evaluation PDFs.
- `results/tables/03/`: per-round CV results and metric summaries in TSV format.
- `results/figures/04/` and `results/tables/04/`: feature exploration, inner-search, feature-ranking and CV figures, with predictions and feature/metric tables.
- `results/tables/05/`: final von Heijne and SVM + PSWM predictors, training/selection records, benchmark predictions and metrics, and TM, false-negative and taxonomic analyses. Previous 31-feature files are preserved under `notebooks/experiments/04_svm_31/results/tables/benchmarking/`.
- `results/figures/05/`: 15 PDFs covering training diagnostics, feature ranking, benchmark evaluation, CV comparison and error analysis. Previous benchmark figures are preserved with the 31-feature baseline.
- `docs/`: project notes and documentation.

The plotting cells save each figure as a PDF, print its path and display it in the notebook. Rerunning a cell updates the corresponding file.

Python dependencies are listed in `requirements.txt`. Part 02b also requires the MMseqs2 command-line tool. Parts 02c and 05 use local WebLogo and requires Ghostscript for PDF and PNG output; its setup cell includes the Conda installation command.

## SVM experiments

The variants use the same five training folds and fixed 27-candidate search, with k adjusted to the feature count. PSWM is fitted separately within each training subset. Values are mean ± SE across the outer folds. These runs evaluate the prediction procedures. The 32-feature procedure is now canonical in 04; its existing nested-CV outputs are reused without retraining. Final training-only selection and benchmarking are executed in 05. Adoption followed benchmark inspection, so comparisons informing this choice remain exploratory.

| Notebook | Features | MCC | F1 |
| --- | --- | --- | --- |
| [22-feature baseline](notebooks/experiments/04_svm_22/04_svm_22.ipynb) | 20 composition + 2 hydropathy | 0.803 ± 0.014 | 0.824 ± 0.012 |
| [23 features with PSWM](notebooks/experiments/04_svm_23_pswm/04_svm_23_pswm.ipynb) | Baseline + PSWM score | 0.850 ± 0.010 | 0.866 ± 0.008 |
| [31-feature historical baseline](notebooks/experiments/04_svm_31/04_svm_31.ipynb) | 31 sequence descriptors | 0.858 ± 0.010 | 0.873 ± 0.009 |
| [32 features with PSWM](notebooks/experiments/04_svm_32_pswm/04_svm_32_pswm.ipynb) | 31 sequence descriptors + PSWM score; canonical in 04 | 0.887 ± 0.014 | 0.899 ± 0.012 |

## Progress

_Last updated: 10 December 2026._

**Current focus: [05 - Benchmarking and analysis of results](notebooks/05_benchmarking_and_analysis.ipynb).** Canonical SVM + PSWM execution, exported results and interpretations are checked; ready for the professor's review. The previous 31-feature execution is archived, with an exploratory comparison in 05 section 6.2.

| Part                                                         | Status      | Results                                                                                                |
| ------------------------------------------------------------ | ----------- | ------------------------------------------------------------------------------------------------------ |
| [02a - Data collection](notebooks/02a_data_collection.ipynb) | ✅ Reviewed | 2,957 positive and 20,974 negative proteins collected. |
| [02b - Data preparation](notebooks/02b_data_preparation.ipynb) | ✅ Reviewed | 1,102 positive and 9,082 negative representatives in four files. Training: 881 positive / 7,265 negative; benchmarking: 221 positive / 1,817 negative. Five training folds assigned. |
| [02c - Data analysis](notebooks/02c_data_analysis.ipynb) | ✅ Reviewed | Length, SP composition and taxonomy analyses completed, including frequent-species tables and observations. 16 numbered PDF figures exported, including local WebLogo cleavage-site logos for training and benchmarking with a shared axis and improved readability. Training N-terminal composition comparison completed with a 70-residue window. Observations describe shared cleavage-site preferences and upstream hydrophobic patterns in both splits. |
| [03 - Von Heijne method](notebooks/03_von_heijne_method.ipynb) | ✅ Reviewed | Five-round test results (mean ± SE): MCC 0.667 ± 0.018; F1 0.703 ± 0.016; precision 0.665 ± 0.030; recall 0.751 ± 0.021; accuracy 0.931 ± 0.005. Six figures and two tables saved; observations completed. Final benchmarking reported separately in 05. |
| [04 - SVM method](notebooks/04_svm_method.ipynb) | 👀 Ready for review | Canonical 32-feature SVM + PSWM; existing five-round nested-CV execution reused: MCC 0.887 ± 0.014; F1 0.899 ± 0.012 (mean ± SE), 8,146 once-held-out predictions. PSWM is fitted within each training subset. The 31-feature baseline is archived separately. Final benchmarking is reported separately in 05. |
| [05 - Benchmarking and analysis of results](notebooks/05_benchmarking_and_analysis.ipynb) | 👀 Ready for review | Sections 0–6 executed and checked. Benchmark MCC/F1: 0.663/0.700 (von Heijne), 0.890/0.902 (SVM + PSWM); SVM counts: 197 TP, 24 FN, 19 FP, 1,798 TN. Predictors, tables and 15 PDFs saved. TM, false-negative and taxonomic interpretations completed; exploratory comparison with the archived 31-feature baseline included. |

<details>
<summary>Status legend</summary>

- ⏳ **Pending:** not started.
- 🚧 **In progress:** work is underway.
- 👀 **Ready for review:** completed and checked by the group; awaiting the professor's review.
- ✅ **Reviewed:** reviewed by the professor, with no outstanding corrections.

Parts requiring corrections return to 🚧 **In progress**.

</details>
