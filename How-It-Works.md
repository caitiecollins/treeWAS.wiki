---
output: 
  html_document: 
    keep_md: yes
---


<!-- ########################################################################################################## -->
## The *treeWAS* Approach
<!-- ########################################################################################################## -->

The approach adopted within *treeWAS* is described fully in our paper, 
available on [bioRXiv](http://www.biorxiv.org/content/early/2017/05/22/140798).
Briefly, it uses data simulation to identify a null distribution of association score statistics.
This allows *treeWAS* to disentangle genuine associations, with statistical significance and evolutionary support,
from a noisy background of chance associations.

A central aim of *treeWAS* is to control for the confounding effects of population stratification; 
that is, the overlap between the clonal population structure and the phenotypic distribution which gives rise to spurious associations. 
This is accomplished through the identification of a null distribution of association score statistics derived from simulated data. 
Data is simulated in such a way as to maintain both the population stratification and genetic composition of the dataset under analysis, 
but without recreating the "true" associations beyond those expected to arise from these cofounding factors. 
The null dataset is simulated using the phylogenetic tree of the real dataset, 
as well as the original homoplasy distribution including the number of substitutions per site due to both mutation and recombination. 

Association score statistics are calculated for both the real and the simulated datasets. 
The null distribution is drawn from the association scores of the simulated dataset. 
At the upper tail of this null distribution, 
a threshold of significance is drawn at the quantile corresponding to:
1 - (a base p-value corrected for multiple testing). 
Any loci in the real dataset that have association score values lying 
above this threshold are deemed to be significantly associated to the phenotype. 



<!-- ########################################################################################################## -->
### Tests of Association
<!-- ########################################################################################################## -->

By default, three measures of association are used to identify significant loci within *treeWAS*.

<!-- [Equation Notation](pkg/vignettes/figs/Eqn_Legend_genotype.png) -->

*Equations below use the following notation:*

* G = Genotypic state...
* P = Phenotypic state...
* a = ... at ancestral nodes
* d = ... at descendant nodes
* Nterm = Number of terminal nodes 

<!-- * Nbranch = Number of branches -->

***
> **Terminal**:
>
> The `terminal` test solves the following equation, for each genetic locus, at the terminal nodes of the tree only:
>
> *Terminal = | 1/Nterm((Pd x Gd) - (1 - Pd)Gd - Pd(1 - Gd) + (1 - Pd)(1 - Gd)) |*
>
> The `terminal` test is a sample-wide test of association that seeks to identify broad patterns of correlation between genetic loci and the phenotype, without relying on inferences drawn from reconstructions of the ancestral states.

***
> **Simultaneous**:
>
> The `simultaneous` test solves the following equation, for each genetic locus, across each branch in the tree.
> 
> *Simultaneous = | ((Pa - Pd)(Ga - Gd)) |*
>
>  This allows for the identification of simultaneous substitutions in both the genetic locus and phenotypic variable on the same branch of the phylogenetic tree (or parallel change in non-binary data). Simultaneous substitutions are an indicator of a deterministic relationship between genotype and phenotype. Moreover, because this score is not negatively impacted by the lack of association on other branches, it may be able to detect associations occurring through complementary pathways (i.e., in some clades but not others).

***
> **Subsequent**:
>
> The `subsequent` test solves the following equation, for each genetic locus, across each branch in the tree:
>
> *Subsequent = | 4/3(Pa x Ga) + 2/3(Pa x Gd) + 2/3(Pd x Ga) + 4/3(Pd x Gd) - Pa - Pd - Ga - Gd + 1 |*
>
> Calculating this metric across all branches of the tree allows us to measure in what proportion of tree branches we expect the genotype and phenotype to be in the same state. By drawing on inferences from the ancestral state reconstructions as well as the terminal states, this score may allows us to identify broad, if imperfect, patterns of association.


<!-- >   : $Subsequent = | 4/3(Pa*Ga) + 2/3(Pa*Gd) + 2/3(Pd*Ga) + 4/3(Pd*Gd) - Pa - Pd - Ga - Gd + 1 |$ -->

<!-- > *Subsequent = | (((4/3) x (Pa x Ga)) + ((2/3) x (Pa x Gd)) + ((2/3) x (Pd x Ga)) + ((4/3) x (Pd x Gd)) - Pa - Pd - Ga - Gd + 1) |* -->

***

