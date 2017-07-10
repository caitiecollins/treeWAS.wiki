
<!-- ########################################################################################################## -->
# Plots
<!-- ########################################################################################################## -->
If `plot.null.dist` is set to `TRUE`, the null distributions and findings will be plotted for each association score. If `plot.dist` is `TRUE`, a distribution of the values will be plotted for each association score. And if `plot.manhattan` is set to `TRUE`, a manhattan plot will show the values for each each association score, with a threshold delineating the significant findings from the insignificant. 

By default, `plot.null.dist` is set to `TRUE`. 

[Null distribution ("Terminal" test)](pkg/vignettes/figs/plot_hist_terminal.png) 

[Null distribution ("Simultaneous" test)](pkg/vignettes/figs/plot_hist_simultaneous.png)

[Null distribution ("Subsequent" test)](pkg/vignettes/figs/plot_hist_subsequent.png)



By default, `plot.manhattan` is also set to `TRUE`.

[Manhattan plot ("Terminal" test)](pkg/vignettes/figs/plot_manhattan_terminal.png)

[Manhattan plot ("Simultaneous" test)](pkg/vignettes/figs/plot_manhattan_simultaneous.png)

[Manhattan plot ("Subsequent" test)](pkg/vignettes/figs/plot_manhattan_subsequent.png)


# Output Returned
<!-- ########################################################################################################## -->
The `treeWAS` function returns a list containing one element comprising the complete pooled set of findings, as well as one element for each of the association scores applied (by default, three). 

Each list element contains the following:

* `corr.dat`: The association score values associated with the loci in the real genetic dataset.
* `corr.sim`: The association score values associated with the loci in the simulated null dataset.
* `p.vals`: The p-values associated with the loci in the real genetic dataset for this association score.
* `sig.thresh`: The threshold of significance. 
* `sig.snps`: A data frame describing the genetic loci identified as significant.
* `min.p.value`: The minimum p-value. P-values listed as zero can only truly be defined as below this value.

## Printing Output
<!-- ########################################################################################################## -->
Because `treeWAS` returns a large volume of data, it is recommended that the `print.treeWAS` function is used to examine the set of results identified. 
Note that `print.treeWAS` is just the `print` function for an object of class `treeWAS`:

```{r, eval=TRUE, echo=FALSE, include=FALSE}
## Example output:
data(treeWAS.out)
out <- treeWAS.out
class(out) # treeWAS
```

```{r, eval=TRUE}
print(out, sort.by.p=FALSE)

```


***