
<!-- ########################################################################################################## -->
## Data
<!-- ########################################################################################################## -->

### Required Elements
<!-- ########################################################################################################## -->
To carry out a GWAS using *treeWAS*, the following data is **required**:

> **A genetic dataset**
>   : A `matrix` containing binary genetic data (whether this encodes SNPs, gene presence/absence, etc. is up to you). Individuals should be in the rows, and genetic variables in the columns. Both rows and columns must be appropriately labelled. 
  
> **A phenotypic variable**
>   : A `vector`  or `factor` containing either a binary or continuous variable encoding the phenotype for each individual. Each element should have a name that corresponds to the row labels of the genetic data matrix (order does not matter). 


### Optional Elements
<!-- ########################################################################################################## -->
The following **optional** elements can also be provided by the user or, alternatively, these can be generated automatically by the `treeWAS` function:

> **A phylogenetic tree**
>   : An object of class `phylo` (from the *ape* package), containing a phylogenetic tree. Tip labels are required and must correspond to both the row labels of the genetic data matrix and the names of the phenotypic variable. Any additional individuals, including the outgroup if not under analysis, should be removed prior to running *treeWAS*. The tree can be either rooted or unrooted.
  
> **An ancestral state reconstruction of the genotype**
>   : A `matrix` containing a reconstruction of the ancestral states of all loci in the genetic dataset, at all internal nodes. This should include the original states at the terminal nodes and have the same number of columns as the input genetic data matrix. The number of rows should be equal to the total number of nodes in the tree, including the terminal nodes (in rows 1:N). It must have been reconstructed with either parsimony or ML (see `?treeWAS`), and you must provide the tree, for consistency with the ancestral state reconstruction of the simulated genetic dataset that will be performed within *treeWAS*.
  
<!-- NOTE TO SELF: ADD CHECK FOR (ORDER OF) ROW LABELS TO ENSURE CONSISTENCY BTW INPUTTED SNPS.RECONSTRUCTION AND SNPS + PHEN.RECONSTRUCTION, PHEN -->

> **An ancestral state reconstruction of the phenotype**
>   : A `vector`  or `factor` containing a reconstruction of the ancestral states of the phenotypic variable at all nodes in the tree, including the original states at the terminal nodes (at positions 1:N). 

***

### Example Data
<!-- ########################################################################################################## -->
We will use the data stored within *treeWAS* as an example throughout this section of the vignette. We load the data using the `data` function and examine its structure below:

```{r, highlight=TRUE}
## Load example data:
data(snps)
data(phen)
data(tree)

## Examine data:
## genetic data
str(snps)

## phenotype
str(phen)
table(phen)

## tree
str(tree)
```

```{r, eval=FALSE}
## Load colours:
data(phen.plot.col)

## Plot tree showing phenotype:
plot.phen(tree, phen.nodes=phen.plot.col$all.nodes)
```

[Tree showing Phenotype](pkg/vignettes/figs/tree_phen_eg.png)



## Data Cleaning
<!-- ########################################################################################################## -->

Before running the `treeWAS` function, please ensure that your data is in the appropriate format.


### Continuous phenotypes:
<!-- ########################################################################################################## -->

If you are working with a continuous phenotype, it is important to first examine the distribution of the phenotype. 

```{r, eval=FALSE}
## Load continuous phenotype:
data(phen.cont)
## Examine phen distribution:
hist(phen.cont)
```


[Skewed continuous phenotype distribution](pkg/vignettes/figs/plot_hist_phen.png)

```{r fig.width=3, fig.height=4, fig.align = "left", echo=FALSE}
library(png)
library(grid)
img <- readPNG("pkg/vignettes/figs/plot_hist_phen.png")
grid.raster(img)
```


A skewed phenotypic distribution, like this one, can have a negative impact on the performance of *treeWAS* 
(causing left-skewed null distributions and false positives). 
It may be more appropriate to first transform the phenotype by rank, 
and analyse the relative values (ranks) rather than the original values. 

Identify the ranks of your phenotypic values and examine the distribution of the phenotypic ranks. 

```{r, eval=FALSE}
## Get ranks of phen:
phen.cont.rank <- rank(phen.cont, ties.method = "average")

## Examine distribution of phen ranks:
hist(phen.cont.rank)
```

[Uniform phenotypic rank distribution](pkg/vignettes/figs/plot_hist_phen_rank.png)
<!-- 
```{r fig.width=3, fig.height=4, fig.align = "left", echo=FALSE}
library(png)
library(grid)
img <- readPNG("figs/plot_hist_phen_rank.png")
grid.raster(img)
```
-->

The phenotypic ranks are likely to have a more uniform distribution than the original values. 
Greater uniformity in this distribution will improve the performance of *treeWAS*. 
Consider replacing the phenotype with the ranks thereof.

```{r, eval=FALSE}
## Store original phen: 
phen.cont.ori <- phen.cont

## Replace phen with ranks of phen:
phen.cont <- phen.cont.rank
```

If you choose not to transform the phenotype by rank, 
you may want to consider removing outliers if any are present, 
as these may similarly distort the analysis of continuous phenotypes. 



### Labels:
<!-- ########################################################################################################## -->
The genetic data matrix, phenotype, and phylogenetic tree (terminal nodes) 
should all be labelled with corresponding sets of names for the individuals.
 
Any individual that is not present in one or more of the genetic data matrix, 
the phenotypic variable, and/or the phylogenetic tree must be removed. 


```{r}
## Check that labels are present:
is.null(tree$tip.label)
is.null(rownames(snps))
is.null(names(phen))

## Cross-check labels with each other:
all(tree$tip.label %in% rownames(snps))
all(rownames(snps) %in% tree$tip.label)
all(tree$tip.label %in% names(phen))
all(names(phen) %in% tree$tip.label)
all(names(phen) %in% rownames(snps))
all(rownames(snps) %in% names(phen))
```

The above checks are run within `treeWAS`, but it may be worthwhile to confirm for yourself that all labels are present and look correct.

### Biallelic loci:
<!-- ########################################################################################################## -->
If, in the genetic data matrix, redundant columns are present for binary loci
(ie. Denoting the state of the second allele as the inverse of the previous colummn), these should be removed.
For loci with more than two alleles, all columns should be retained. 

The removal of redundant binary columns can be done by hand; but, the function `get.binary.snps` may also be used. 
This function requires column names to have a two-character suffix and unique locus identifiers. 
The function expects the suffixes ".a", ".c", ".g", ".t" (e.g., "Locus_123243.a", "Locus_123243.g"), 
though alternative two-character suffixes can be used (e.g., "Locus_123243_1", "Locus_123243_2") 
by setting the argument `force = TRUE`. 

Please also be careful not to accidentally remove any purposeful duplications with repeated names;
for example, if you have deliberately duplicated columns without subsequently generating unique column names
(e.g., by expanding unique columns according to an index returned by ClonalFrameML).


Before running the `get.binary.snps` function, you can check the suffixes of the genetic data matrix's column names using another small function in *treeWAS*, `keepLastN`, which allows you to keep the last N characters of a variable or vector:

```{r}
suffixes <- keepLastN(colnames(snps), n = 2)
suffixes <- unique(suffixes)

if(all(suffixes %in% c(".a", ".c", ".g", ".t"))){
  ## SNPs:
  snps <- get.binary.snps(snps)
  
  ## ... Optional step (for snps.reconstruction, if present)
  ## (Example only, if needed for user data)
  if(is.matrix(snps.reconstruction)){
    snps.reconstruction <- snps.reconstruction[, which(colnames(snps.reconstruction) %in% colnames(snps))]
  }
}
```


### Missing data:
<!-- ########################################################################################################## -->
Missing data is permitted (denoted by `NA` values only) in the genetic data matrix. 
Any column that is entirely missing will be automatically removed within `treeWAS`. 
Any column composed of 50% or more NAs will also be removed; however, 
if for some reason you do not wish this to be the case, set the argument `na.rm` to `FALSE`.


<!-- NOTE TO SELF: YOU MAY WANT TO SUGGEST THAT NON-POLYMORHPIC LOCI (ie WHOLE GENOMES) BE PROVIDED IF THE USER WANTS TO BUILD A TREE WITHIN TREEWAS. IF SO--NEED TO ADD MORE CHECKS TO REMOVE THESE LOCI AFTER THE TREE IS BUILT (AND ALSO ENSURE THAT THE SNPS.RECONSTRUCTION HAS THE APPROPRIATE COLUMNS TO MATCH N.POLYMORPHIC SITES.) -->
