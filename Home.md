# Introduction

ARRAN (Automatic and Reproducible Rare variants and gwas Analyses in Nextflow) is a Nextflow pipeline designed to perform Genome Wide Association Studies (GWAS) and Rare Variants Association Tests (RVAT). This wiki contains step-by-step instructions to configure, run the pipeline and interpret the output.

This pipeline uses [plink](https://www.cog-genomics.org/plink/1.9/) to perform the QC steps and [SAIGE](https://saigegit.github.io/SAIGE-doc/)/[XWAS](https://github.com/KeinanLab/xwas-3.0) to perform the association tests. It includes:
 - GWAS and RVAT for Binary or Continuous traits
 - Specific steps for the analysis of chrX
 - Generation of logs and plots at key steps of the pipeline (QC, PCA, Manhattan, QQplot...)
 - Creation of summary statistics (https://www.ebi.ac.uk/gwas/docs/summary-statistics-format)