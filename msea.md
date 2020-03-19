# MetaboAnalyst: Metabolite-Set Enrichment Analysis

Given an input table of abundance values with two groups (e.g. case vs. control), this module of `metaboanalyst.ca` assess which *metabolite sets* are differentially perturbed between the two groups. Metabolite sets are biologically curated sets of metabolites which are known to be associated with some particular biological condition or disease. KEGG pathways are also considered to be metabolite sets. 

This is largely similar to the pathway enrichment analysis module (docs [here](https://github.com/MetabolomicsAustralia-Bioinformatics/ma-binf-wiki/wiki/Pathway-Enrichment-Analysis)), with a few key differences:

* Only metabolite sets for homo sapiens are available. 
* Choice of enrichment methodology appear to be more restricted, but this should not be a problem. This uses *over-representation analysis*, which is a *class* of methods rather than a specific algorithm in itself. (Read more about it on the [Wikipedia article](https://en.wikipedia.org/wiki/Pathway_analysis#Over-Representation_Analysis_or_Enrichment_Analysis_(ORA))) While I've recommended `globaltest` for pathway analysis, this may be using something more vanilla like the hypergeometric test (vanilla doesn't mean less efficacious). 
