*written by [Don Teng](https://github.com/Don86), last updated 1 Nov 2019.*

# Pathway Analysis

*"Statistics is just a formalized treatment of common sense."* - Michael Leeming, quoting someone else.

### Useful Tools

Click through for detailed descriptions and tutorials.

* **[iPath3](https://github.com/MetabolomicsAustralia-Bioinformatics/ma-binf-wiki/wiki/ipath)** - for an overall view of your metabolites of interest on a global metabolic map. 
* **[MetaboAnalyst: pathway enrichment analysis](https://github.com/MetabolomicsAustralia-Bioinformatics/ma-binf-wiki/wiki/Pathway-Enrichment-Analysis)** - for a list of enriched pathways for a treatment group, relative to a control group, given an input list of potentially differentially abundant metabolites. 
* [Pathview](https://pathview.uncc.edu) - **multi-omics tool**. Web app which maps genomic or metabolomic data onto a KEGG subnetwork.

### Extra Tools

These are just here for the record. These are more advanced, but aren't actually necessarily better for various reasons. 

* [Reactome](https://reactome.org) - web app that does some exploratory visualization. Has a fairly major drawback that it only accepts, at most, a table of AUC values, *without* group information (i.e. no between-group comparisons are possible). 
* [Biocyc ptools](http://bioinformatics.ai.sri.com/ptools/) -  Requires applying for a free academic license using Melbourne Uni credentials. Still figuring this one out.

# `xcms` Parameter Selection

* [LCMS](https://github.com/MetabolomicsAustralia-Bioinformatics/ma-binf-wiki/wiki/xcms-lcms) - from W4M notes.

# Normalization

At the moment, MA does a log-transformation, and sample-wise median-normalization of the data. I don't know why a log-transform is done. 

There's a [Swedish web tool](http://quantitativeproteomics.org/normalyzerde) that does normalization and comparison of results; I haven't tried it out yet. A web tool named `NOREVA`/`Metapre`, based on [2], is also purported somewhere out there, but I never did find it (links within the publication lead to server-errored web pages). 

It looks like `vsn` is a good contender out of all contemporary methods, being ranked as the best most of the time according to [1] and [2]. It's classed as a method that "adjust(s) biases among various metabolites to reduce heteroscedasticity"[2] (as opposed to a method that removes unwanted between-sample variation). Notably, for microarray data, feature sample mean and feature sample variances are known to be positively correlated, which is not ideal given that a t-test requires mean and variance to be independent; a variance-stabilizing transform which makes mean and sample un-correlated does help (see the `meanSdPlot()` function in the `vsn` package). 

* [1] [A systematic evaluation of normalization methods in quantitative label-free proteomics, Välikangas T et. al., Brief Bioinform. 2018](https://www.ncbi.nlm.nih.gov/pubmed/27694351)
* [2] [Performance Evaluation and Online Realization of Data-driven Normalization Methods Used in LC/MS based Untargeted Metabolomics Analysis, Bo Li et. al., Sci Rep 2016.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5153651/#b46)