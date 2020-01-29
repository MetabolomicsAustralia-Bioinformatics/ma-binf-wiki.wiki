# mixOmics

[`mixOmics`](http://mixomics.org) is a suite of tools/pipelines/methods to deal with different situations, generally along the theme of correlating RNA-seq counts data and mass spec abundance data. 

* Normalization is entirely out of scope of this package, so the inputs assume normalized data.
* Of the entire suite, `rCCA` is the most useful. 
* Access to their full tutorial [here](https://www.bioconductor.org/packages/release/bioc/vignettes/mixOmics/inst/doc/vignette.html). It's long, but one of the most polished tutorials I've seen. 

Summary tables about the various methods, reproduced from the tutorial:

### 1. Single 'Omics

(Ommitted for brevity, because these contain methods like PCA which are already available in either base-R, or MetaboAnalyst)

### 2. N-integration

N-integration refers to the joint analysis of multiple omics datasets, each with *N* samples, and however many features (that is, different omics measurements were taken from the same samples). 

| Framework Type         | Function Name                                       |
|------------------------|-----------------------------------------------------|
| unsupervised (2 omics) | rcca, pls, spls                                     |
| unsupervised           | wrapper.rgcca, wrapper.sgcca, block.pls, block.spls |
| supervised (DIABLO)    | block.plsda, block.splsda                           |

### 3. P-Integration (`MINT`)

| Framework Type | Function Name           |
|----------------|-------------------------|
| unsupervised   | mint.pls, mint.spls     |
| supervised     | mint.plsda, mint.splsda |

regression analysis for fumarate dehydratase

# rCCA

*Canonical correlation* by itself is the maximal correlation between all possible linear combinations of two vectors, **X** and **Y**. This is opposed to straight-up linear (Pearson) correlation. The output is a series of correlation values, which is the length of the minimum of **length(X)** and **length(Y)**.

[In progress]

A vignette of rCCA is available [here](http://mixomics.org/rcca-nutrimouse/). 

### Usage Tips

* 
