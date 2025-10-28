# Preprocessing:

First, ARRAN preprocesses the input plink files to:

1. Replace missing variant ids "." with unique ids in the following format: "chr_pos_alt_ref". This is to avoid errors relating to "duplicated ids" in subsequent steps.

2. Split the PAR regions of chrX and Y into a separate chromosome (see option [--split-x](https://www.cog-genomics.org/plink/1.9/data#split_x) from plink). The PAR regions will be treated as autosomes in the association tests.

# Basic QC:

Then ARRAN performs standard GWAS quality control:

 - Remove individuals with >5% missing genotypes (the threshold can be changed with [qc_mind](https://github.com/HCL-HUBL/ARRAN/wiki/3.-The-Config#qc-options))

 - Remove variants with >5% missing genotypes (the threshold can be changed with [qc_geno](https://github.com/HCL-HUBL/ARRAN/wiki/3.-The-Config#qc-options))

 - Remove individuals listed in the file designed by [qc_remove](https://github.com/HCL-HUBL/ARRAN/wiki/3.-The-Config#qc-options)

 - Remove individuals with [extreme heterozygosity](https://github.com/HCL-HUBL/ARRAN/wiki/4.-Step%E2%80%90by%E2%80%90step-tutorial#extreme-heterozygosity)

 - Produce the eigenvectors and eigenvalues of the [genomic PCA](https://github.com/HCL-HUBL/ARRAN/wiki/4.-Step%E2%80%90by%E2%80%90step-tutorial#principal-component-analysis)

# Extreme heterozygosity:

Individuals with extreme heterozygosity levels are usually removed from GWAS analyses, to avoid biases due to consanguinity (low het. levels) and library preparation (high het. levels.). In ARRAN, samples outside 3 standard deviations for the cohort's mean can be removed from the analysis, depending on the value set for [qc_hetfilter](https://github.com/HCL-HUBL/ARRAN/wiki/3.-The-Config#qc-options):

```
    - 'none': do not apply the heterozygosity filter
    - 'low':  remove individuals with a "low" heterozygosity (with a F coefficient > 3 SDs from the cohort's mean)
    - 'high': remove individuals with a "high" heterozygosity (with a F coefficient < 3 SDs from the cohort's mean)
    - 'both': applies both of the above
```
    
> [!NOTE]
> The F coefficient is inversely correlated with heterozygosity (so a 'low' heterozygosity corresponds to a large F value).

> [!WARNING] 
> If you have admixed samples in your cohort, they will have a very low F coefficient and you should consider wether or not to remove them from the analysis, as the high heterozygosity is then expected and is not reflective of the quality of the library.

The distribution of the F coefficients in the cohort is plotted by ARRAN as part of the pipeline (see example below). The F coefficient reports the observed and expected autosomal homozygous genotype counts for each sample. A low F value corresponds to a high heterozygosity and a high F value corresponds to a low heterozygosity and are plotted in red and blue respectively. 

<img width="720" height="720" alt="Heterozygosity plot representing the distribution of the F coeff in a cohort." src="https://github.com/HCL-HUBL/ARRAN/blob/main/images/heterozygosity_plot.png"/>

# Principal Component Analysis:

ARRAN uses the [--pca](https://www.cog-genomics.org/plink/1.9/strat#pca) argument from plink to compute a Principal Component Analysis (PCA). This serves two purposes:

 - To generate a visual representation to find patterns in the genetic relationship between individuals in your cohort.

 - The creation of Principal Components (PCs) that can be added to the model to account for population structure. To add these PCs to the model you can add "PC1,PC2" (up to 20) to the value of [saige_covar](https://github.com/HCL-HUBL/ARRAN/wiki/3.-The-Config#gwasxwas-options) in the config file.

<img width="720" height="720" alt="Example PCA plot" src="https://github.com/HCL-HUBL/ARRAN/blob/main/images/pca_plot.png"/>

In the example above, we can see that there are two groups with an imbalance in disease rate between them. This suggests the need to either stratify the analysis per group, or to add the population (or PCs) as covariates.

> [!NOTE]
> By default ARRAN generates a PCA plot with only PC1 and PC2 and colours the samples only with the phenotypes and sex. You can obtain the PCs from the *.eigenvec* file in the *QC/* folder to generated your own customised plots.
