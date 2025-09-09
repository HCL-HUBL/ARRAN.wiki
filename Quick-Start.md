# Installation 

Just clone the git repository:

```shell
git clone git@github.com:HCL-HUBL/ARRAN.git
```

This will create an *ARRAN/* folder 

# Dependencies

The following tools need to be installed on your machine: 

 - [plink v1.9](https://www.cog-genomics.org/plink/1.9/)

 - [R](https://cran.r-project.org/) (and the packages: *optparse*, *qqman* and *ggplot2*)

 - [SAIGE](https://saigegit.github.io/SAIGE-doc/)

 - [XWAS](https://github.com/KeinanLab/xwas-3.0)

All dependencies are available inside a Apptainer (or Singularity) image, that can be build from the recipe provided within this repository [HCL-GWAS.def](https://github.com/HCL-HUBL/ARRAN/blob/main/HCL-GWAS.def) :

```shell
cd /path/to/ARRAN/

# Using singularity:
singularity build HCL-GWAS.sif HCL-GWAS.def

# Using apptainer:
apptainer build HCL-GWAS.sif HCL-GWAS.def
```

> [!NOTE]  
> The scripts were developed and tested on Linux (Debian release 11) using nextflow v22.04.5 and R v4.4.1

# Test Dataset 

A test dataset is available in "./test_dataset/" and can be run with:

```shell
cd /path/to/ARRAN/

apptainer build HCL-GWAS_20250224-152241.simg HCL-GWAS.def

cd ./test_dataset/

nextflow run ../ARRAN.nf -c arran_test.conf
```

# Quick Start

The pipeline can be launched from *ARRAN.nf* as above. You will need to change values in the config file [arran_default.conf](https://github.com/HCL-HUBL/ARRAN/blob/main/confs/arran_default.conf) to adjust the QC and associations steps to fit your own project.

The mandatory options to change are:
 - *plink_fileset*: the path to the input genotype files
 - *covar_file*: the path location to the covariates file
 - *genome_build*: must be either "hg19" or "hg38"
 - *trait_type*: must be either "binary" or "quantitative"

```shell
cd /path/to/ARRAN/

apptainer build HCL-GWAS_20250224-152241.simg HCL-GWAS.def # if you want to use singularity

cp confs/arran_default.conf confs/myproject_arran.conf 
# modify confs/myproject_arran.conf to your convenience

nextflow run ARRAN.nf -c confs/myproject_arran.conf
```

> [!important]
> The default options might not be suitable for your project, refer to the config page of this wiki to get detailed information about all the available options in ARRAN.nf.