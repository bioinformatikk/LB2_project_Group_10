# 02c · Sequence and taxonomic profiles

[Previous · Preparation](../02b_data_preparation/README.md) · [Analysis notebook](../../notebooks/02c_data_analysis.ipynb) · [Next · von Heijne](../03_von_heijne/README.md)

The notebook reads the [prepared sequences and metadata](../../data/prepared/) and describes the training and benchmarking splits separately. The plots address three questions about the data behind the models.

## How long are the proteins and their signals?

Positive proteins tend to be shorter than negatives, with substantial overlap. Annotated signal peptide lengths cluster around 22 residues in both splits and have a long right tail. The notebook uses the one-based SP end as its length.

| Distribution | Full range | Restricted display |
|---|---|---|
| Protein length | [Histogram](../../results/figures/02c/1_1_1_protein_length_histogram_full.pdf) | [Histogram](../../results/figures/02c/1_1_2_protein_length_histogram_p99.pdf) · [Box plot](../../results/figures/02c/1_1_3_protein_length_boxplot_p99.pdf) · [Violin plot](../../results/figures/02c/1_1_4_protein_length_violin_p99.pdf) |
| SP length | [Histogram](../../results/figures/02c/1_2_1_sp_length_histogram_full.pdf) | [Histogram](../../results/figures/02c/1_2_2_sp_length_histogram_p99.pdf) · [Box plot](../../results/figures/02c/1_2_3_sp_length_boxplot_p99.pdf) · [Violin plot](../../results/figures/02c/1_2_4_sp_length_violin_p99.pdf) |

The restricted views apply training 99th percentiles to both splits (2,558.4 residues for protein length and 47 for SP length). **These cutoffs affect the plots only.** All representatives remain available for modelling.

## Which sequence patterns are visible?

- [SP composition against Swiss-Prot](../../results/figures/02c/2_3_sp_amino_acid_composition.pdf) pools residues through each annotated SP end in positives. Leucine and alanine are more abundant than in the normalized Swiss-Prot background. Several charged residues occur less frequently.
- [N-terminal composition by class](../../results/figures/02c/5_3_nterminal_amino_acid_composition.pdf) uses only training sequences. It pools up to 70 residues per protein, including mature residues in many positives. Short sequences contribute their available residues. Positives show higher leucine and alanine fractions. Both composition analyses use canonical residues in their denominators. These pooled percentages differ from the per-protein, training-dependent features in [04](../04_svm/README.md).
- [Training logo](../../results/figures/02c/4_3_training_cleavage_site_logo.pdf) and [benchmark logo](../../results/figures/02c/4_3_benchmarking_cleavage_site_logo.pdf) align the last 13 SP residues and first two mature residues. Alanine is prominent at −1, alanine and valine at −3, and leucine further upstream. This pattern motivates a position-specific model. WebLogo stack heights describe conservation against a uniform background. The shared 0–2 bit display can clip higher stacks.

## How comparable are the taxa?

Metazoa account for 80.2% of training positives and 53.0% of training negatives. The corresponding benchmark proportions are 75.1% and 51.0%. Different taxonomic composition can contribute to class differences. The species plots use the union of the five most frequent training species in each class and pool the rest.

- Kingdom composition by split and class, shown as [bars](../../results/figures/02c/3_1_1_kingdom_barplots.pdf) and [proportions](../../results/figures/02c/3_1_2_kingdom_pie_charts.pdf).
- Species representation, shown as [bars](../../results/figures/02c/3_2_1_species_barplots.pdf) and [proportions](../../results/figures/02c/3_2_2_species_pie_charts.pdf).

## Reproduction and interpretation

Running 02c from `notebooks/` writes [16 PDFs](../../results/figures/02c/) and the [training](../../data/analysis/training_cleavage_sites.fasta) and [benchmark](../../data/analysis/benchmarking_cleavage_sites.fasta) alignments. WebLogo produces EPS and Ghostscript renders the figures. See [software requirements](../reproducibility.md). The modelling notebooks construct their own contexts from fitting positives. They do not train on these descriptive alignments.

**Reference.** Crooks et al. (2004). *WebLogo: a sequence logo generator.* Genome Research 14, 1188–1190.
