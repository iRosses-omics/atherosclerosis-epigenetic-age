# Is atherosclerotic artery tissue epigenetically older?

A small independent pilot on public DNA methylation data from human artery tissue.

## Question

1. Does atherosclerotic tissue have a higher epigenetic age than healthy tissue from the same donor?
2. Does DNA methylation at the genes of microRNAs that regulate vascular and macrophage biology in
   atherosclerosis (miR-155, miR-146a, miR-147, miR-342, let-7b, miR-21) differ between the two tissues?

## Data

- GEO [GSE46394](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE46394): Illumina
  HumanMethylation450, 34 atherosclerotic and 15 healthy arterial samples, donor age 45–88 years
- 15 donors gave both healthy and atherosclerotic tissue (matched by the donor number in the sample title)
- CpG annotation: GPL13534

## Methods

- Epigenetic age with published clocks via [biolearn](https://github.com/bio-learn/biolearn). The
  **Horvath multi-tissue clock** is the main clock, because it was built across tissues. Hannum and
  PhenoAge were trained on blood and are shown only as a secondary check.
- Paired Wilcoxon signed-rank test in the 15 donors with both tissues
- Linear regression on all 49 samples: DNAm age ~ tissue status + chronological age
- Mean beta value of all annotated CpGs per microRNA gene, paired Wilcoxon test (15 donors),
  Benjamini–Hochberg FDR. miR-342 lies in an intron of *EVL*, so EVL CpGs are used for it.

## Results

**Epigenetic age.** In 13 of the 15 donors, the atherosclerotic sample had a higher Horvath DNAm age
than the healthy sample from the same person (median difference 4.1 years, paired Wilcoxon p = 0.001). Across all 49 samples, after adjusting for
chronological age, atherosclerotic tissue was **5.6 years older** by the Horvath clock
(95% CI 3.1–8.1, p = 5 × 10⁻⁵). The two groups had similar chronological age (mean 66.8 vs 65.5 years).

| Clock | Plaque effect, adjusted for age (years) | 95% CI | p |
|---|---|---|---|
| Horvath (multi-tissue) | 5.6 | 3.1 – 8.1 | 5.3 × 10⁻⁵ |
| Hannum (blood) | 21.1 | 13.3 – 28.8 | 2.0 × 10⁻⁶ |
| PhenoAge (blood) | 25.2 | 17.8 – 32.7 | 1.7 × 10⁻⁸ |

The much larger shifts from the two blood clocks are not interpreted: they were not built for artery
tissue and are likely driven by the immune cells in plaque.

![Horvath paired](figures/horvath_paired.png)
![Horvath vs age](figures/horvath_vs_age.png)

**microRNA genes** (paired, 15 donors; Δβ = atherosclerotic − healthy):

| Gene | CpGs | Median Δβ | p | FDR |
|---|---|---|---|---|
| let-7b | 12 | +0.031 | 6.1 × 10⁻⁵ | 0.0004 |
| miR-342 (*EVL*) | 21 | −0.008 | 0.0015 | 0.005 |
| miR-21 | 7 | +0.058 | 0.008 | 0.017 |
| miR-155 | 11 | +0.013 | 0.064 | 0.088 |
| miR-146a | 1 | +0.026 | 0.073 | 0.088 |
| miR-147 | 2 | −0.003 | 0.42 | 0.42 |

The *let-7b* and *miR-21* genes were more methylated in atherosclerotic tissue, and the *EVL*/miR-342
region less methylated. The differences are small in absolute terms.

![microRNA genes](figures/microRNA_gene_methylation.png)

## Limitations

- Small study: 15 donor pairs and 49 samples in total.
- Bulk tissue: plaques contain more immune cells than healthy artery wall, so differences can reflect
  cell composition rather than ageing or regulation within the same cells. A cell-type adjustment is
  the next step.
- Methylation of a microRNA gene is not the same as mature microRNA expression. Testing whether these
  methylation changes go with lower or higher miRNA levels would need small RNA-seq or qPCR data from
  the same tissue.
- One public cohort; the results need a second data set.

## How to run

Open `atherosclerosis_epigenetic_age.ipynb` in Google Colab and run all cells. Data are downloaded
from GEO automatically. Outputs go to `figures/` and `results/`.
