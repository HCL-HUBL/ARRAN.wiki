# The Pipeline

The main entry point of the pipeline is [ARRAN.nf](https://github.com/HCL-HUBL/ARRAN/blob/main/ARRAN.nf), which is composed of three main parts (see flowchart below):
 - **The QC workflow**: dedicated to filter and clean up the input data.
 - **The GWAS / XWAS workflows**: to perform a single variant association tests on the autosomes and chrX respectively.
 - **The RVAT workflow**: to perform gene-aggregated rare variants association tests (on the whole genome).

Each workflow can be turned on or off using a dedicated boolean in the config file.

<details>
    <summary>ARRAN flowchart</summary>
    <img width="960" height="540" alt="arran_flowchart" src="https://github.com/HCL-HUBL/ARRAN/blob/main/images/arran_flowchart.png" />
</details>

# Input files

## Genotypes

To run this pipeline you will need genotyping data in the *plink* format:
 
 - [.bed](https://www.cog-genomics.org/plink/1.9/formats#bed): file representing the genotype calls. Must be accompanied by .bim and .fam formats.

 - [.bim](https://www.cog-genomics.org/plink/1.9/formats#bim): file listing the variants (position and alleles).
  
 - [.fam](https://www.cog-genomics.org/plink/1.9/formats#fam): file with the samples information (ID, family IDs, sex and phenotype).

> [!NOTE]  
> More information about the formats can be found in the Plink documentation: https://www.cog-genomics.org/plink/1.9/formats.

## Covariates:

You will also need a tab-delimited [covariates file](https://www.cog-genomics.org/plink/1.9/input#covar) which **must** have the *FID* and *IID* columns and a header line.

```
FID    IID    AGE    SEXE    MUT1    TABAC
C123   D001   34     1       2       0
C123   D002   67     2       1       0
C321   D003   84     1       1       1
...
```

> [!NOTE]
> All covariates should be coded as numbers.

## Exclusion:

If some samples need to be removed from the entire analysis, you can create a tab-delimited file listing their *FIDs* and *IIDs*. Then assign the path to this file as the value to *qc_remove* in the config file. Keep qc_remove empty: *qc_remove = ""* if you do not wish to filter any individual.

```
FID    IID
C123   D001
C123   D002
```