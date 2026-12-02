# Paired Differential Gene Expression in Colorectal Cancer

**Author:** Awo Abdillahi

## Overview
This project investigates gene expression differences between primary colorectal tumors and matched normal tissue using public RNA-seq expression measurements. The hypothesis is that tumor tissue exhibits altered expression relative to matched normal tissue.

## Dataset
- NCBI GEO: [GSE50760](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE50760).
- 54 supplied FPKM files; analysis uses 36 samples from 18 matched patients, excluding metastatic samples.
- The notebook maps filename suffixes to tissue conditions; verify these assignments against GEO sample metadata before final submission.

## Methods
1. Inspect expression files and construct patient/tissue metadata.
2. Exclude ambiguous date-like gene identifiers (28 entries per sample, including duplicate entries); retain 23,477 of 23,505 entries.
3. Filter genes with FPKM >= 1 in at least 18 samples, retaining 12,803 genes; transform using log2(FPKM + 1).
4. Examine expression distributions and PCA.
5. Fit gene-wise limma models with `~ Patient + Condition`, normal tissue as reference, and empirical Bayes moderation (`trend=TRUE`). Apply Benjamini–Hochberg correction across all tested genes.
6. Define statistical significance as adjusted p-value < 0.05. Prioritize large effects using absolute transformed expression difference >= 1 in addition to significance.
7. Visualize results with a volcano plot and a row-standardized heatmap of 15 genes per direction. Calculate directional consistency across matched pairs and annotate the 30 genes using MyGene.info.

## Results
| Metric | Result |
|---|---:|
| Genes tested | 12,803 |
| Significant genes | 6,148 (48.02%) |
| Significant, large positive effect | 255 |
| Significant, large negative effect | 525 |
| Significant, smaller effect | 5,368 |
| Not significant | 6,655 |
| Selected genes consistent in all 18 pairs | 8 of 30 |
| Functional annotations resolved | 29 of 30 |

BEST4 and CA7 decreased in all 18 pairs; S100A11 increased in all 18. OTOP2, ETV4, TEAD4 and CLDN1 are additional representative candidates. FAM92A1 was annotated as CIBAR1; LOC541471 remained unresolved.

<img width="989" height="690" alt="download-1" src="https://github.com/user-attachments/assets/997ba069-4338-4a42-adf7-73b34083d8a3" />


<img width="1370" height="889" alt="download" src="https://github.com/user-attachments/assets/a6efa561-0388-46aa-a5be-c64db02dafc9" />


## Reproduction
Use Google Colab with Python, R and internet access for GEO downloads, Bioconductor and MyGene.info. Python dependencies include pandas, numpy, scipy, scikit-learn, matplotlib, seaborn, rpy2 and mygene. Install limma through BiocManager and enable `%load_ext rpy2.ipython`. Recorded versions: R 4.6.1, limma 4.0.0, Bioconductor 3.24, MyGene 3.2.2. Record remaining package versions from the final notebook rather than assuming them.

Add the latest completed notebook to the repository root. Run its cells sequentially from a fresh runtime; remove the obsolete initial matrix-construction cell that stops on duplicate identifiers if it is still present. The notebook generates outputs in its working directory; place exported CSVs in `results/` and PNGs in `figures/`. The final notebook and a clean end-to-end execution have not been verified in this documentation package.

## Repository contents
- `results/`: complete differential expression results, significant and large-effect subsets, paired consistency, functional annotations and representative gene table.
- `figures/`: volcano plot and top-30 heatmap.
- `ai_usage.md`: AI assistance and verification disclosure.
- Add the latest notebook, PCA figure and final report when ready.

## Limitations
This exploratory analysis uses transformed FPKM, not raw counts. The limma `logFC` column represents a difference on the log2(FPKM + 1) scale, not an exact raw-count fold change. Bulk tissue composition may contribute to observed differences. Selected-gene heatmaps and consistency calculations are descriptive and not independent validation. Functional annotations do not establish causality or pathway activation. Independent cohorts and raw-count analysis would strengthen the findings.

## Resources
- [GEO GSE50760](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE50760)
- [limma](https://bioconductor.org/packages/limma/)
- [MyGene.info](https://mygene.info/)
- [NCBI Gene: CIBAR1](https://www.ncbi.nlm.nih.gov/gene/137392)
- [Ziemann et al. (2016), Gene name errors are widespread in the scientific literature](https://doi.org/10.1186/s13059-016-1044-7)
