# NHBE SARS-CoV-2 RNA-Seq Analysis

This repository contains a complete differential expression workflow comparing 
SARS-CoV-2–infected and mock-infected Normal Human Bronchial Epithelial (NHBE) cells.

## Methods Used
- DESeq2
- edgeR
- limma-voom
- clusterProfiler (KEGG & GO enrichment)

## Repository Structure

nhbe_sars_cov2_rnaseq/
├── data/ # Raw count matrix (GSE147507)
├── notebooks/ # Analysis notebook (.ipynb for R in Jupyter)
├── results/ # All output plots and DE tables
│ ├── MA_plots/
│ ├── PCA_plots/
│ ├── enrichment_plots/
│ ├── differential_expression/
└── requirements.txt # R packages used


## Summary of Findings
- All three differential expression pipelines identified a strong immune response signature.
- 84 genes were consistently significant across DESeq2, edgeR, and limma-voom.
- Pathways enriched include cytokine signaling, interferon responses, IL-17 signaling, and NF-κB activation.
- PCA and MDS plots show clear separation between Mock and SARS-CoV-2 samples.
- Results are robust and consistent across three independent DE methods.
