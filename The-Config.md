The tables below describe all the parameters available in the config file, with their default values.

### General options:

| Name | Description | Type | Default |
| ----------- | ----------- | ----------- | ----------- |
| plink\_fileset | Path to the plink fileset (.bim, .bed, .fam) | Character | "" |
| covar\_file | Path to file listing the covariates to be included in the model | Character | "" |
| out\_basename | Basename of the output files | Character | "hcl_gwas" |
| outdir | Path to the output folder | Character | ${launchDir} |
| genome\_build | The genome build (must be "hg19" or "hg38") | Character | "hg19" |
| trait\_type | The type of the trait under study ("binary" or "quantitative") | Character | "binary" |

> [!NOTE]
> The genome build will be used to delimitate the PAR regions on chrX and to associate variants to genes in the RVAT analysis.

### QC options

| Name | Description | Type | Default |
| ----------- | ----------- | ----------- | ----------- |
| qc\_mind | Individuals with missing genotypes > *qc\_mind* will be removed | Numeric | 0.05 |
| qc\_geno | Variants with missing genotypes > *qc\_geno* will be removed | Numeric | 0.05 |
| qc\_remove | Path to the file containing the FIDs and IIDs of samples to remove (use the default value "" to retain all samples) | Character | "" |
| qc\_hetfilter | Indicates which filter to apply to individuals with extreme heterozygosity ("none", "both", "high" or "low"). eg: the "low" threshold will remove samples with a heterozygosity coefficient <3 SDs from the mean | Character | "both" |
| qc\_hwe | pvalue threshold for the Hardy Weinberg Equilibrium exact test. Variants with a p-value < 'qc\_hwe' are written to a file for further inspection | Numeric | 5e-6 |

> [!NOTE]
> The heterozygosity filters are explained in more details in the step-by-step page of the wiki