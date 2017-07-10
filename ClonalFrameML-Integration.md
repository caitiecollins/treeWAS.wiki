

<!-- ########################################################################################################## -->
## Integration with ClonalFrameML
<!-- ########################################################################################################## -->

The *treeWAS* R package has also been designed to work with the output of [ClonalFrameML](https://github.com/xavierdidelot/ClonalFrameML). By using the simple `read.CFML` function, you can convert the output of ClonalFrameML into a form suitable for input into `treeWAS`.


### The Data
<!-- ########################################################################################################## -->
<!-- For purposes of illustration, the output of the example from the [ClonalFrameML wiki](https://github.com/xavierdidelot/ClonalFrameML/wiki) has been stored within *treeWAS*. -->

For practice using ClonalFrameML, [download](http://www.danielwilson.me.uk/files/cfml.tgz) the ClonalFrameML example data and follow the steps on the wiki to arrive at the `example.output` dataset. To run the example below, replace the prefix with the path to the `example.output` dataset on your computer or to another set of output from ClonalFrameML containing:

1. "prefix.labelled_tree.newick"
1. "prefix.ML_sequence.fasta"
1. "prefix.position_cross_reference.txt"

<!-- Otherwise, you can load the example output using the `data` function here, and save it to a location on your computer if you want to run the example below: 

```{r, eval=FALSE}
data(example.output)
```
-->

### Convert the Data
<!-- ########################################################################################################## -->
To convert the data, use the `read.CFML` function:
```{r, eval=FALSE}
prefix <- "./example.output"
dat <- read.CFML(prefix=prefix)
```


Isolate the elements of the output of `read.CFML`:
```{r, eval=FALSE}
## Required input into treeWAS:
snps <- dat$snps

## Recommended input into treeWAS:
tree <- dat$tree

## Optional input into treeWAS:
n.subs <- dat$n.subs
snps.rec <- dat$snps.rec
```

### More Data Processing
<!-- ########################################################################################################## -->
Convert the `DNAbin` object containing the genetic dataset into a binary `snps` matrix,
and expand the unique columns back into the entire dataset:
```{r, eval=FALSE}
## Convert DNAbin object:
snps.rec <- DNAbin2genind(seqs, polyThres=0)
snps.rec <- snps.rec@tab 

## Get binary loci:
snps.rec.bin <- get.binary.snps(snps.rec)
str(snps.rec.bin) 

## Expand snps with index:
snps.rec <- snps.bin
snps.rec <- snps.rec[,index]
```

Note that the sequences returned by ClonalFrameML contain the reconstructed states at internal nodes. To get the loci for only the terminal nodes, as is required to be input into `treeWAS`, just keep the first N rows:
```{r, eval=FALSE}
N <- nrow(snps.rec)-tree$Nnode
toKeep <- 1:N
snps <- snps.rec[toKeep, ]
```

### Input & Arguments
<!-- ########################################################################################################## -->
You can now run `treeWAS` using this `snps` matrix, and the `tree` returned from `read.CFML`. 

Instead of supplying `snps.rec` to the argument `snps.reconstruction`, it may be worth (re-)creating the ancestral state reconstruction within `treeWAS`. This is recommended, provided the dataset you are working with is not very large, in case any inconsistencies exist between the reconstruction performed by ClonalFrameML and that run within `treeWAS` (which will also be applied to the simulated null dataset). 

The `dist` object can be provided in the `n.subs` argument, though you may also leave this `NULL` and have `treeWAS` recreate `n.subs` internally, again in case there is any discrepancy between the internal and external methods or reconstruction.

All you would need to run `treeWAS` with this example dataset is a phenotype. We can make a toy phenotype for this purpose, although no significant findings should result:
```{r, eval=FALSE}
set.seed(1)
phen <- sample(c(0,1), nrow(snps), replace=TRUE)
phen <- as.factor(phen)
names(phen) <- rownames(snps)

## Exmine toy phenotype
str(phen)
table(phen)
```

### Running treeWAS
<!-- ########################################################################################################## -->
You can now run `treeWAS` using the converted ClonalFrameML output:
```{r, eval=FALSE}

## Example not run... 
out <- treeWAS(snps = snps,
                phen = phen,
                tree = tree,
                n.subs = NULL,
                n.snps.sim = ncol(snps)*10,
                chunk.size = ncol(snps),
                test = c("terminal", "simultaneous", "subsequent"),
                snps.reconstruction = "parsimony",
                snps.sim.reconstruction = "parsimony",
                phen.reconstruction = "parsimony",
                na.rm = TRUE,
                p.value = 0.01,
                p.value.correct = "bonf",
                p.value.by = "count",
                dist.dna.model = "JC69",
                plot.tree = FALSE,
                plot.manhattan = TRUE,
                plot.null.dist = TRUE,
                plot.dist = FALSE,
                snps.assoc = NULL, 
                filename.plot = NULL,
                seed = 1)

```

***