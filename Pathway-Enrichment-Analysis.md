# Pathway (Enrichment) Analysis

Available in the Pathway Analysis module of `MetaboAnalyst.ca.` The word "enrichment" is in parenthesis because this module execute the class of methods called enrichment analysis methods. 

Pathway enrichment investigates the enrichment of pre-defined "subnetworks" of metabolic pathways, instead of the individual metabolites themselves. The unit of study thus becomes the metabolic (sub)network. In particular, pathway enrichment analysis compares a "treatment" group against a "control" group, and assesses if potentially differentially abundant metabolites indicate if pre-defined pathways are potentially more active in the treatment group. 

There are 2 kinds of pathway enrichment analysis available:

1. **Using just a list of compounds**. This will be glossed over because option 2. is far superior.

2. **From a table of values**. Using a table of (concentration/AUC/intensity...) values, with samples on the row names and compounds on the column names. Samples can be grouped, but this accepts only two experimental groups per run (i.e. only 1 pairwise comparison).

There are two methods of assessing significance of enrichment: `globaltest`, or `global ANCOVA`. The pros and cons of either of each are still being assessed.

There are also two ways of assessing node "importance" via topological (i.e. graph theoretic) methods: relative-between-ness centrality or out-degree centrality. However, topological methods may not be as relevant to metabolomics because the biological importance of a node has no direct relationship to how many other nodes it's connected to (more of my thoughts in appendix section). 

### Output

This returns a table with the columns:

* Pathway name: common pathway name.
* Match status: number of hits/ number of compounds in that pathway
* p, -log(p), Holm p, FDR: various incarnations of the p-value, of which FDR is of primary interest.
* Impact: A topological measure of "pathway impact", depending on the algorithm selected. As mentioned, I don't wouldn't pay too much attention to this, because the impact of a pathway should be the result of an actual biological analysis, not from a graph-theoretic computation.

### References

1. [A global test for groups of genes: testing association with a clinical outcome](https://www.ncbi.nlm.nih.gov/pubmed/14693814), Goeman JJ et. al. *(Bioinformatics 2004)*. 

### Appendix

* Why don't I pay that much attention to "pathway impact"?