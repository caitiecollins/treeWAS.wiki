
<!-- ########################################################################################################## -->
# Introduction
<!-- ########################################################################################################## -->

The *treeWAS* R package allows users to apply our phylogenetic tree-based appraoch to Genome-Wide Association Studies (GWAS) to microbial genetic and phenotypic data. In short, *treeWAS* aims to identify genetic variables that are statistically associated with a phenotypic trait, while correcting for the confounding effects of population structure and recombination. *treeWAS* is applicable to both bacterial and viral genetic data and to both binary and continuous phenotypes. 


***

<!-- ########################################################################################################## -->
# Installation
<!-- ########################################################################################################## -->

*treeWAS* is currently hosted on GitHub at <https://github.com/caitiecollins/treeWAS>.  
<!-- ([https://github.com/caitiecollins/treeWAS](https://github.com/caitiecollins/treeWAS)).-->

The most up-to-date version of *treeWAS* can be easily installed directly within R, using the `devtools` package: 


```{r, eval=FALSE, highlight=TRUE}
## install devtools, if necessary:
install.packages("devtools", dep=TRUE)
library(devtools)

## install treeWAS from github:
install_github("caitiecollins/treeWAS/pkg", build_vignettes = TRUE)
library(treeWAS)
```

To open the vignette from within R (recommended if any formatted elements are not rendering properly where you are currently reading this), 
run `browseVignettes` and click on the `HTML` hyperlink:


```{r, eval=FALSE}
browseVignettes("treeWAS")
```

***




<!-- ######################################################################################################### -->
## Bugs & Features
<!-- ########################################################################################################## -->

### Report a Bug
<!-- ########################################################################################################## -->
The *treeWAS* R package is still in its early days. As such, you may encounter an error before we do. If you believe you have identified a bug, or you are unable to overcome an error after consulting the documentation, we encourage you to visit our [Issues Page](https://github.com/caitiecollins/treeWAS/issues). If your issue has not been documented by another user, please [Post A New Issue](https://github.com/caitiecollins/treeWAS/issues/new). 


### Request a Feature 
<!-- ########################################################################################################## -->
There may be a feature absent from *treeWAS* that you wish could be performed by the R package. We welcome your suggestions and invite you to [Place a Feature Request](https://github.com/caitiecollins/treeWAS/issues/new) on our [Issues Page](https://github.com/caitiecollins/treeWAS/issues). 

We are working towards a number of features in the near future, for example, allowing *treeWAS* to handle non-binary categorical phenotypes. 

