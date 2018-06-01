# single cell RNAseq

## Shared installation in O2

There is a Rlib shared installation in O2 with seurat and zinbvawe and tidyverse packages.

To use it, load:

```
module load module load gcc/6.2.0 R/3.4.1 gsl
```

Add this to `~/.Renviron`

```
R_LIBS_USER=/n/data1/cores/bcbio/R/library/3.4-bioc-release/library
R_MAX_NUM_DLLS=150
```

Then just type `R` or use `Rscript`.

## Docker container with bcbioSingleCell

There is a docker container with last version of R and Seurat installed and kind of updated bcbioSingleCell package.

Here you'll find explanation how to use it and how to install/update packages when you have it running in your local computer: https://hub.docker.com/r/lpantano/bcbiosinglecell/
