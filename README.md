<div align="center">
  <h1>Signal Peptide Prediction in Eukaryotic Proteins</h1>
  <p><strong>University of Bologna · Laboratory of Bioinformatics II · Group 10</strong><br>
  Academic year 2026/2027</p>
  <p>Hector Eduardo Parga Najera · Fatemeh Bayat · Naveen Antony · Amirhossein Heidari · Aleksandr Vekovishchev</p>
  <p>
    <a href="manuscript/LB2_Group10_manuscript.pdf">Manuscript</a> ·
    <a href="manuscript/LB2_Group10_supplementary.pdf">Supplement</a> ·
    <a href="docs/README.md">Documentation</a> ·
    <a href="notebooks/README.md">Notebooks</a> ·
    <a href="results/README.md">Results</a> ·
    <a href="docs/reproducibility.md">Reproducibility</a>
  </p>
  <p>
    <img alt="Dataset, 10,184 proteins" src="https://img.shields.io/badge/Dataset-10%2C184%20proteins-24576B">
    <img alt="Final SVM, 32 features" src="https://img.shields.io/badge/Final%20SVM-32%20features-24576B">
    <img alt="Benchmark MCC, 0.890" src="https://img.shields.io/badge/Benchmark%20MCC-0.890-137A77">
    <img alt="Status, report submitted" src="https://img.shields.io/badge/Status-Report%20submitted-526276">
  </p>
  <p>
    <img alt="Python 3.13.12" src="https://img.shields.io/badge/Python-3.13.12-526276?logo=python&amp;logoColor=white">
    <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-526276?logo=jupyter&amp;logoColor=white">
    <img alt="scikit-learn 1.9.1" src="https://img.shields.io/badge/scikit--learn-1.9.1-526276?logo=scikitlearn&amp;logoColor=white">
    <img alt="Biopython 1.88" src="https://img.shields.io/badge/Biopython-1.88-526276">
    <img alt="MMseqs2 18.8cc5c" src="https://img.shields.io/badge/MMseqs2-18.8cc5c-526276">
    <img alt="Conda environment LB2" src="https://img.shields.io/badge/Conda-LB2-526276">
  </p>
</div>

## Project overview

Secretory signal peptides (SPs) are short sequences at the N terminus that direct newly synthesized proteins into the secretory pathway. Detecting them helps annotate protein localization and function. The hydrophobic core of an SP can resemble an N-terminal transmembrane (TM) helix, making membrane proteins a particularly informative source of errors.

We compared a von Heijne position-specific weight matrix (PSWM) with a support vector machine (SVM) for **protein-level SP detection**. The final SVM combines 31 sequence descriptors with a continuous score from a cleavage-context matrix learned from training positives. This tests whether local cleavage preferences add predictive information to broader N-terminal properties. The [submitted manuscript](manuscript/LB2_Group10_manuscript.pdf) describes the experimental design.

| Matthews correlation coefficient (MCC) | von Heijne | SVM + PSWM |
|---|---:|---:|
| Cross-validation mean ± standard error | 0.667 ± 0.018 | 0.887 ± 0.014 |
| Benchmark | 0.663 | **0.890** |

The methods use the same five training folds with different fitting and selection procedures. On the 2,038-protein benchmark, total errors fell from **134 to 43**. See the [benchmark results](#final-benchmarking) and the [scope of the comparison](#scientific-limitations).

## Contents

- [Dataset and exploratory analysis](#dataset-and-exploratory-analysis)
- [Project workflow](#project-workflow)
- [Von Heijne method](#von-heijne-method)
- [Support vector machine](#support-vector-machine) and [data leakage prevention](#data-leakage-prevention)
- [Model evolution and feature-set experiments](#model-evolution-and-feature-set-experiments)
- [Final benchmarking](#final-benchmarking) and [biological error analysis](#biological-error-analysis)
- [Scientific limitations](#scientific-limitations)
- [Repository structure](#repository-structure) and [reproducibility](#reproducibility)
- [Manuscript, supplement and citation](#manuscript-supplement-and-citation)

## Dataset and exploratory analysis

### Collection and partitions

UniProtKB/Swiss-Prot queries selected reviewed, non-fragment eukaryotic proteins at least 40 residues long with protein-level evidence. A positive entry needed an experimentally supported cleavable SP with a usable annotated end position of at least 14. Negatives needed experimental localization evidence in one of six selected compartments and had no annotated signal peptide. The collection retained membrane proteins among the negatives and recorded whether an annotated TM segment began in the first 90 residues. See the [queries and filtering rules](docs/02a_data_collection/README.md).

MMseqs2 clustered full-length proteins separately for each class using connected components, 30% minimum sequence identity and 40% bidirectional alignment coverage. One representative per cluster entered the prepared dataset. Each class was shuffled with seed 13 and split into approximately 80% training and 20% benchmarking. The shuffled training lists were assigned round-robin to five folds to preserve class proportions as closely as possible.

| Population | SP | Negative | Total |
|---|---:|---:|---:|
| Collected | 2,957 | 20,974 | 23,931 |
| Redundancy-reduced representatives | 1,102 | 9,082 | 10,184 |
| ↳ Training | 881 | 7,265 | 8,146 |
| ↳ Benchmarking | 221 | 1,817 | 2,038 |

[Data dictionary](data/README.md) · [Clustering and partitioning](docs/02b_data_preparation/README.md) · [Saved split records](data/prepared/)

### Sequence and taxonomic patterns

- **Length.** The median annotated SP length was 22 residues in both splits. The distributions have a right tail. The notebook also provides percentile-restricted views for visual inspection.
- **Composition.** Pooled SP regions contained more leucine and alanine than the fixed Swiss-Prot background. Positives also showed higher fractions of both residues in a separate analysis of up to 70 N-terminal residues per training protein.
- **Cleavage context.** Alanine is prominent at −1, alanine and valine at −3, and leucine further upstream. This pattern motivated scoring aligned residues by position.
- **Taxonomy.** Metazoa account for 80.2% of training positives and 53.0% of training negatives. This difference can contribute to class-specific sequence patterns.

![Aligned training cleavage-site logo showing upstream leucine and a prominent alanine at position minus one](docs/assets/training-cleavage-logo.png)

*Training cleavage-site logo. Positions −13 through −1 precede the cleavage bond. Positions +1 and +2 begin the mature chain. Stack height shows conservation relative to a uniform background.* [Original PDF](results/figures/02c/4_3_training_cleavage_site_logo.pdf)

<details>
<summary>Signal peptide length distributions</summary>

![Training and benchmark histograms of annotated signal peptide lengths, with most observations concentrated at short lengths](docs/assets/signal-peptide-lengths.png)

*Full-range SP length distributions by split.* [Original PDF](results/figures/02c/1_2_1_sp_length_histogram_full.pdf)

</details>

[Exploratory analysis and figure index](docs/02c_data_analysis/README.md)

## Project workflow

```mermaid
flowchart TD
    A["02a · Collect reviewed proteins"] --> B["02b · Cluster by class and assign splits"]
    B --> C["02c · Describe lengths, composition, taxonomy and motifs"]
    B -->|Training folds| D["03 · Evaluate the von Heijne classifier"]
    B -->|Training folds| E["04 · Evaluate SVM with a PSWM fitted per subset"]
    D -.->|Matrix estimation and scoring method| E
    B -->|Training proteins| F["05 · Select and fit final predictors"]
    E -.->|Sequence cache when compatible| F
    F --> G["05 · Evaluate benchmark predictions and analyze errors"]
    B -->|Benchmark proteins| G
    D -->|CV summary for reporting| G
    E -->|CV summary for reporting| G
```

| Stage | Scientific guide | Notebook |
|---|---|---|
| 02a | [Protein selection](docs/02a_data_collection/README.md) | [Collection](notebooks/02a_data_collection.ipynb) |
| 02b | [Redundancy reduction and partitions](docs/02b_data_preparation/README.md) | [Preparation](notebooks/02b_data_preparation.ipynb) |
| 02c | [Sequence and taxonomic profiles](docs/02c_data_analysis/README.md) | [Analysis](notebooks/02c_data_analysis.ipynb) |
| 03 | [Cleavage-context matrix](docs/03_von_heijne/README.md) | [von Heijne](notebooks/03_von_heijne_method.ipynb) |
| 04 | [Feature extraction and nested evaluation](docs/04_svm/README.md) | [SVM](notebooks/04_svm_method.ipynb) |
| 05 | [Final predictors and biological errors](docs/05_benchmarking/README.md) | [Benchmarking](notebooks/05_benchmarking_and_analysis.ipynb) |

## Von Heijne method

Each fitting positive supplies a 15-residue context comprising the last 13 SP residues and the first two residues of the mature chain. Let $N_{aj}$ count amino acid $a$ at position $j$ and let $A$ be the canonical alphabet. Adding one pseudocount per cell and normalizing each column gives a position-specific probability matrix (PSPM). Dividing by the normalized Swiss-Prot background $q_a$ and taking the natural logarithm gives the PSWM.

$$
P_{aj}=\frac{N_{aj}+1}{\sum_{b\in A}(N_{bj}+1)},\qquad
W_{aj}=\ln\left(\frac{P_{aj}}{q_a}\right).
$$

For a sequence $x$, the score is the largest sum over complete windows in its first $L=\min(90,\operatorname{length}(x))$ residues. Unknown residues add zero to a window score.

$$
S(x)=\max_{1\le s\le L-14}\sum_{j=1}^{15} W_{x_{s+j-1},j},
\qquad \widehat y=\mathbf{1}\{S(x)\ge\theta\}.
$$

In each CV round, three folds fit the matrix, one fold selects $\theta$ by maximizing validation F1, and the remaining fold measures test performance. In the final fit, folds 1–4 provide the initial matrix and fold 5 selects the cutoff (6.494, rounded). The cutoff stays fixed while the matrix is re-estimated on all 881 training positives. [Per-round results](results/tables/03/5_4_cv_per_round.tsv) · [Final threshold](results/tables/05/1_2_von_heijne_threshold.tsv)

![Final log-odds heatmap with amino acids as rows and 15 positions aligned around the cleavage bond as columns](docs/assets/final-pswm.png)

*Final von Heijne PSWM. Positive weights indicate enrichment at a position relative to the Swiss-Prot background.* [Original PDF](results/figures/05/1_4_final_pswm.pdf) · [Matrix TSV](results/tables/05/1_3_von_heijne_matrix.tsv)

## Support vector machine

The model represents each protein as a vector of N-terminal descriptors. The composition length $n$ is the ceiling of the median cleavage position among fitting positives.

| Feature family | Columns | Information captured |
|---|---:|---|
| Amino-acid composition | 20 | Canonical residue fractions in the first $n$ positions |
| Kyte–Doolittle hydropathy | 2 | Mean and maximum of the hydropathy profile |
| N-terminal charge | 1 | Charge balance in the first five positions |
| Chou–Fasman helix propensity | 2 | Mean and maximum of the helix-propensity profile |
| Zhao–London TM tendency | 2 | Mean and maximum of the TM-tendency profile |
| Regional organization | 4 | Hydropathy peak location, hydrophobic span, small residues after the peak and cleavage-motif compatibility |
| PSWM score | 1 | Maximum cleavage-context log-odds sum over the first 90 residues |

Within each fit, a Random Forest ranks descriptors by impurity reduction. The top $k$ columns are standardized using the fitting subset. In the equation below, a constant feature uses a scale of one. The soft-margin classifier trades margin width against violations penalized by $C$. Its radial basis function (RBF) kernel measures similarity between standardized feature vectors $z$ and $z'$.

$$
z_j=\frac{x_j-\mu_j}{\sigma_j},\qquad
K(z,z')=\exp\!\left(-\gamma\lVert z-z'\rVert^2\right),\qquad
\min_{w,b,\xi}\ \frac{1}{2}\lVert w\rVert^2+C\sum_i\xi_i.
$$

Here $\xi_i\ge 0$ permits a margin violation under the constraint $y_i(w^\top\phi(z_i)+b)\ge 1-\xi_i$ for class signs $y_i$.

The canonical nested CV searches 27 combinations of $k\in\{8,16,32\}$, $C\in\{1,4,16\}$ and $\gamma\in\{0.5/k,1/k,2/k\}$. Mean MCC across the inner validations determines the settings for the outer refit. Each training protein contributes one held-out outer prediction. For the final predictor, a separate five-fold search within training chose $n=22$, $k=32$, $C=4$ and $\gamma=0.015625$, followed by a refit on the full training split. The composition length is estimated from fitting positives, while the grid searches $k$, $C$ and $\gamma$.

[Feature catalog](results/tables/04/6_2_feature_catalog.tsv) · [Nested CV summary](results/tables/04/6_1_cv_summary.tsv) · [Final settings](results/tables/05/2_2_svm_settings.tsv)

<details>
<summary>Final Random Forest feature ranking</summary>

![Impurity-based feature ranking from the final training fit, with the PSWM score ranked first](docs/assets/final-feature-ranking.png)

*Final training-set ranking. The PSWM score ranked first in the forest. The final SVM retained all 32 descriptors. Impurity importance describes the ranking model and does not measure a descriptor’s individual contribution to the SVM.* [Original PDF](results/figures/05/2_4_final_feature_ranking.pdf)

</details>

### Data leakage prevention

Estimating a PSWM uses class membership and annotated cleavage positions, so it is a supervised transformation. A single matrix estimated before CV would carry held-out annotations into the features. The SVM estimates a fresh matrix from the positives in each fitting subset. Held-out proteins supply sequences for scoring and their labels are used separately to compute metrics.

```mermaid
flowchart TD
    A["Choose one of five outer test folds"] --> B["Four development folds"]
    A --> T["Reserve one outer test fold"]
    B --> C["Rotate four inner splits"]
    C --> D["Fit n, PSWM, feature ranking, scaling and SVM on three folds"]
    C --> V["Hold out one inner validation fold"]
    D --> F["Score the validation fold for each candidate"]
    V --> F
    F --> G["Select by mean MCC across four inner validations"]
    G --> H["Refit the whole pipeline on all four development folds"]
    B --> H
    H --> I["Measure performance on the outer test fold"]
    T --> I
```

This isolates held-out folds during fitting. A training positive can contribute its own annotated context to the matrix used for its training feature. These are in-sample scores computed with a shared matrix for the fitting subset. Final hyperparameter selection uses matrices fitted on four folds at a time, and the final all-training model uses a matrix fitted on all five. Benchmark inspection later informed adoption of the 32-feature configuration, which affects the interpretation of model choice separately from held-out feature computation. [Fit-specific matrix records](results/tables/04/pswm/) · [Detailed protocol](docs/04_svm/README.md#fold-specific-pswm-estimation-and-data-leakage-prevention)

## Model evolution and feature-set experiments

The baseline uses composition and hydropathy. The expanded base adds charge, helix propensity, TM tendency and regional descriptors. Each base was evaluated with and without a PSWM score using the same nested-CV folds and search rule, with candidate subset sizes scaled to the feature count.

| Features | Configuration | CV MCC | CV F1 |
|---:|---|---:|---:|
| 22 | Composition + hydropathy baseline | 0.803 ± 0.014 | 0.824 ± 0.012 |
| 23 | Baseline + PSWM | 0.850 ± 0.010 | 0.866 ± 0.008 |
| 31 | Expanded descriptors, historical predictor | 0.858 ± 0.010 | 0.873 ± 0.009 |
| **32** | **Expanded descriptors + PSWM, canonical predictor** | **0.887 ± 0.014** | **0.899 ± 0.012** |

![Two dot plots of mean outer-fold MCC and F1 with standard errors for all four SVM descriptor sets](docs/assets/svm-feature-set-comparison.png)

*Documentation chart generated from the saved CV tables. Error bars show standard errors across five outer folds. Adding the PSWM increased mean MCC by 0.047 on the baseline and 0.029 on the expanded set. These are descriptive differences between procedures that each selected their own settings.* [Experiment index and source tables](notebooks/experiments/README.md)

## Final benchmarking

The fitted predictors were evaluated on the same 221 positives and 1,817 negatives. The SVM + PSWM reduced both types of error, from 69 to 19 false positives and from 65 to 24 false negatives.

| Metric | von Heijne | SVM + PSWM |
|---|---:|---:|
| MCC | 0.663 | **0.890** |
| F1 | 0.700 | **0.902** |
| Precision | 0.693 | **0.912** |
| Recall | 0.706 | **0.891** |
| Accuracy | 0.934 | **0.979** |

| Predictor | True positives | False negatives | False positives | True negatives | Total errors |
|---|---:|---:|---:|---:|---:|
| von Heijne | 156 | 65 | 69 | 1,748 | 134 |
| SVM + PSWM | 197 | 24 | 19 | 1,798 | **43** |

![Benchmark confusion matrices showing actual classes on rows and predicted classes on columns for both models](docs/assets/benchmark-confusion-matrices.png)

*Benchmark confusion matrices. Percentages are normalized within each actual class to show errors under class imbalance.* [Original PDF](results/figures/05/3_2_benchmark_confusion.pdf) · [Prediction TSV](results/tables/05/3_1_benchmark_predictions.tsv) · [Metrics TSV](results/tables/05/3_2_benchmark_metrics.tsv)

<details>
<summary>Cross-validation and benchmark metrics</summary>

![Five metrics comparing cross-validation means and benchmark estimates for von Heijne and SVM plus PSWM](docs/assets/cv-versus-benchmark.png)

*CV results summarize held-out folds under the procedure for each model. Benchmark results come from the final fitted predictors. Agreement across these evaluations can coexist with biases shared by the data splits.* [Original PDF](results/figures/05/3_3_cv_benchmark_comparison.pdf)

</details>

## Biological error analysis

### Transmembrane false positives

An annotated TM start within residues 1–90 identifies a difficult subgroup of negatives. Von Heijne called **37 of 203 (18.23%)** of these proteins positive, compared with **11 of 203 (5.42%)** for the SVM. Among the 1,614 other negatives, the rates were 1.98% and 0.50%, respectively. The SVM reduced the absolute error rate in both groups, while TM-annotated proteins remained disproportionately represented among its false positives. [Group counts and rates](results/tables/05/4_1_fp_tm_analysis.tsv)

![False-positive rates for all negatives, negatives with an N-terminal TM annotation and other negatives](docs/assets/transmembrane-false-positives.png)

*False-positive rates use the number of negatives in each annotation group as the denominator.* [Original PDF](results/figures/05/4_1_fp_tm_rates.pdf)

### Missed signals and taxonomic variation

- **Cleavage-site patterns.** The von Heijne false-negative logo retains a preference for alanine at −1, with less prominent upstream leucine than in the true-positive logo.
- **SVM descriptor distributions.** Missed benchmark positives had a lower median PSWM score than detected positives (4.329 vs. 8.122) and lower median peak hydropathy (3.04 vs. 3.54). The distributions overlap. Scores for training positives provide a fitted reference.
- **Taxonomy.** Among 166 metazoan benchmark positives, von Heijne missed 51 and the SVM missed 19. The benchmark includes 23 fungal positives, 27 green plant positives and five positives in Other, making their rates sensitive to individual errors. [Descriptor summaries](results/tables/05/5_3_svm_feature_summary.tsv) · [Taxonomic counts](results/tables/05/6_1_taxonomic_errors.tsv)

<details>
<summary>Cleavage-site logos for detected and missed positives</summary>

![Von Heijne true-positive cleavage-site logo with strong upstream leucine](docs/assets/von-heijne-detected-cleavage-logo.png)

*Cleavage contexts for positives detected by von Heijne.* [Original PDF](results/figures/05/5_1_vh_tp_cleavage_site_logo.pdf)

![Von Heijne false-negative cleavage-site logo retaining alanine at minus one with a weaker upstream leucine pattern](docs/assets/von-heijne-missed-cleavage-logo.png)

*Cleavage contexts for positives missed by von Heijne.* [Original PDF](results/figures/05/5_1_vh_fn_cleavage_site_logo.pdf)

</details>

<details>
<summary>Descriptor distributions and kingdom-level error rates</summary>

![Distributions of selected SVM sequence descriptors in training positives, benchmark true positives and benchmark false negatives](docs/assets/svm-descriptor-distributions.png)

*Descriptor distributions by outcome. The training group supplies a fitted reference.* [Original PDF](results/figures/05/5_3_svm_selected_feature_distributions.pdf)

![Kingdom-level false-positive and false-negative rates for both final predictors](docs/assets/taxonomic-error-rates.png)

*Errors by kingdom. False-positive rates use negative counts and false-negative rates use positive counts in each group.* [Original PDF](results/figures/05/6_1_taxonomic_error_rates.pdf)

</details>

## Scientific limitations

- **Residual similarity and sampling.** Whole-protein clustering within each class can leave local N-terminal matches and cross-class similarity. Class and taxonomic imbalance, annotation quality and small subgroup sizes limit generalization.
- **Protocol and uncertainty.** The methods share predefined folds but use different fitting and selection procedures. Overlapping training folds make the reported standard errors descriptive. The study reports descriptive comparisons.
- **Descriptor and model choices.** Fixed N-terminal regions can omit relevant sequence context. The SVM grid covers a small set of parameter combinations. Training positives can contribute to their own PSWM features.
- **Benchmark-informed adoption.** The group inspected the historical 31-feature benchmark before adopting the 32-feature configuration. Benchmark samples were excluded from fitting, threshold selection and hyperparameter search. The comparison that informed the choice remains exploratory.

[Detailed scientific limitations](docs/limitations.md) · [Historical 31-feature benchmark](notebooks/experiments/04_svm_31/README.md)

## Repository structure

```text
.
├── data/                 Collected and prepared proteins, plus cleavage alignments
├── docs/                 Stage guides, limitations, reproducibility and assets/
├── manuscript/           Submitted report and supplementary PDF
├── notebooks/            Canonical stages 02a–05, experiments/ and archive/
├── results/              Saved tables, figures, predictions and fitted predictors
├── environment.yml       Observed Conda environment specification
├── requirements.txt      Python dependency list
└── CITATION.cff          Citation metadata
```

## Reproducibility

**Inspect the results.** Open the saved notebooks for code and outputs. The results index links to matrices, predictions, metrics and fitted predictors. [Notebook guide](notebooks/README.md) · [Results index](results/README.md)

**Reconstruct the analysis.** In a separate working copy on Linux, create a Conda environment from the repository root and select its Python interpreter in a Jupyter-compatible editor.

```bash
conda env create --name LB2-reproduction --file environment.yml
conda activate LB2-reproduction
```

Use `notebooks/` as the kernel working directory. To reuse the reported partitions, start with the saved prepared files and run 02c → 03 → 04 → 05. For a full reconstruction, run 02a and 02b first. Stage 02a queries the live database, so its outputs can differ from the saved collection. Notebook runs can replace cached features, trained predictors and result files in that working copy. The environment file records observed dependencies. The reproduction guide documents the scope of environment verification. [Full reproduction guide](docs/reproducibility.md)

## Manuscript, supplement and citation

The group submitted the report and supplement as coursework on **14 December 2026** through the Second Cycle Degree Programme in Bioinformatics, Department of Pharmacy and Biotechnology, University of Bologna. The supplement includes per-fold results, additional figures and descriptor definitions. Cite the course project with the supplied metadata and identify the repository revision you used.

[Submitted manuscript (PDF)](manuscript/LB2_Group10_manuscript.pdf) · [Supplementary material (PDF)](manuscript/LB2_Group10_supplementary.pdf) · [Citation metadata](CITATION.cff)

We thank the teaching staff of Laboratory of Bioinformatics II, especially Castrense Savojardo, for guidance on the experimental protocol.
