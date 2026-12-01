# Genetic evidence for selection on spatial memory in a wild songbird

These rmds reproduce the analyses of memory-associated genetic variation in mountain chickadees sampled from 2015 to 2023. They start with called genotypes, discovery GWAS inputs, and sample records.

## Run the Rmds

1. Install R, Python, and Pandoc. The verified environment used R 4.6.0 and Python 3.12.14. RStudio includes Pandoc. See [software_versions.tsv](software_versions.tsv) for package versions.
2. Install the packages below in R. Install the Python packages from a terminal in this folder.

```r
install.packages(c("rmarkdown", "knitr", "readr", "dplyr", "tidyr", "jsonlite",
                   "sandwich", "lme4", "ggplot2", "patchwork", "cowplot", "ragg",
                   "png", "scales"))
```

```sh
python -m pip install -r requirements.txt
```

3. Open the Rmds in RStudio and knit them in order. You can also run this from an R session started in the repository folder.

```r
for (notebook in c("01_genotypes_and_scores.Rmd",
                   "02_pgs_selection_and_winters.Rmd",
                   "03_locus_tests_and_figures.Rmd")) {
  rmarkdown::render(notebook, output_dir = "results", envir = new.env())
}
```

The Rmds use the Python interpreter on your PATH. If you use a virtual environment, activate it before starting R or set the PYTHON environment variable to its interpreter. The drift analysis runs all 35 scenarios with 6,000 replicates each and takes longer than the other analyses. Figures use Arial and export as PNG and PDF.

## What each RMD does

| RMD | Analyses |
|---|---|
| [01 Genotypes and scores](01_genotypes_and_scores.Rmd) | Verify the counted allele, reconcile sample records, infer sex, apply the Z chromosome filters, calculate polygenic scores (PGS), and construct the original 950 matched SNP panels. |
| [02 PGS, selection, and winters](02_pgs_selection_and_winters.Rmd) | Estimate temporal PGS trends and effective selection coefficients, rematch the nestling panels, fit winter and snow depth models, test sensitivity to relatedness and cohort omission, and simulate drift with overlapping generations. |
| [03 Locus tests and figures](03_locus_tests_and_figures.Rmd) | Test individual loci, reproduce the whole-genome kinship permutations and GO results, compare observed and expected offspring scores, and export the figures and supplementary tables. |

##Data

- data/genotypes contains the focal calls and the archived background genotype and depth matrix. The RMDs start at the called-genotype stage. They do not perform DNA sequencing, alignment, variant calling, or the original discovery GWAS.
- data/gwas contains the discovery phenotype and genotypes used to check allele orientation, as well as the published GWAS effects used for PGS (Semenov et al., 2024, doi:10.1016/j.cub.2024.03.058).
- data/matching contains the original match key and sample reference. The RMDs rebuild the original panel set under the final quality filters and also build the more closely matched nestling reference.
- data/metadata and data/environment contain the field-record linkage inputs and the archived April 1 snow-depth series from USDA NRCS stations 539, 540, and 541. The models read the original inch measurements and convert the reporting scale to meters.
- data/relatedness contains the archived lcMLkin pairwise estimates and elevation labels. RMD 03 reruns the [permutation tests and pruning](https://github.com/wcanderson22/CA_MOCH_relatedness) from those estimates. This starts after fitting lcMLkin to the original whole-genome genotype likelihoods.
- data/parentage contains the [published parentage and breeding tables](https://doi.org/10.6084/m9.figshare.25343779.v2).
- data/go contains the archived g:Profiler release e114_eg62_p19_9dc92ac8 counts and identifier mappings for the manuscript query. RMD 03 recalculates the hypergeometric tests and false discovery rates from those counts. The frozen annotations keep the results comparable to the manuscript across database releases.
- data/artwork contains the two supplied panels used for Fig. 1.

[data_manifest.tsv](data_manifest.tsv) records the input files and SHA-256 checksums. The checksums are for provenance. Running the notebooks reads the files directly.

## Verification

The RMDs were run from an empty results directory using the software versions listed above. The run regenerated the eleven figures and the supplementary tables. Thirty result tables matched the archived analysis within numerical tolerance, and the two GO analyses reproduced the archived adjusted p-values term by term. One of the twelve whole-genome kinship permutation p-values differed from the archived workbook by one permutation, with the same estimate and statistical conclusion.

