# Pathway (Enrichment) Analysis

## Intro

Available in the Pathway Analysis module of `MetaboAnalyst.ca.` The word "enrichment" is in parenthesis because this module execute the class of methods called enrichment analysis methods. 

Pathway enrichment investigates the enrichment of pre-defined "subnetworks" of metabolic pathways, instead of the individual metabolites themselves (examples of subnetworks: Glycolysis, TCA cycle, pentose phosphate pathway, etc). The unit of study is thus the metabolic subnetwork, rather than the individual metabolites themselves. 
 * This is advantageous because a pathway could be enriched from the cumulative effect of many barely significant increases of metabolite fold change that would otherwise individually go undetected (e.g. by multiple t-tests). For instance, I could eat a slightly bad diet, I don't go to the gym, or I consume more than the recommended alcohol intake. Each of these in themselves isn't too bad (in moderation, and in the short term), but if I have a bad diet *and* I don't go to the gym *and* I drink too much, I'll be at high risk of obesity. 
 * Pathway enrichment analysis (specifically, the `global test` method; more details below) compares a "treatment" group against a "control" group, and assesses if potentially differentially abundant metabolites indicate if pre-defined pathways are potentially "different" in the treatment group. 
 * Note that when using the `globaltest` method, we are unable to assess the *direction* of this perturbation (nor would this necessarily make biological sense); for example, we can only say that "the TCA cycle is behaving differently in the treatment group compared to the control group", but we can't say whether it was more or less active. 

There are 2 kinds of pathway enrichment analysis available:

1. **Using just a list of compounds**. This will be glossed over because option 2. is far superior.

2. **From a table of values**. Using a table of (concentration/AUC/intensity...) values, with samples on the row names and compounds on the column names. Samples can be grouped, but this accepts only two experimental groups per run (i.e. only 1 pairwise comparison).

There are two methods of assessing significance of enrichment: `globaltest`, or `global ANCOVA`. The pros and cons of either of each are still being assessed, but it's ultimately difficult to tell without a dedicated case-vs-control experiment with known inputs and known outputs.

There are also two ways of assessing node "importance" via topological (i.e. graph theoretic) methods: relative-between-ness centrality or out-degree centrality. However, topological methods may not be as relevant to metabolomics because the biological importance of a node has no direct relationship to how many other nodes it's connected to (more of my thoughts in appendix section). 

## How-To

1. **Start** - from the homepage, select "Pathway Analysis" (roughly 2 o'clock on the wheel)
2. **Data upload** - You'll be presented with two choices: *"a one-column compound list"* and "*a concentration table*". Select the latter. For the options:
 * **Group label**: Select "Discrete (Classification)"
 * **ID Type**: Compound name
 * **Data format**: Samples in rows. 
 * **Data File**: choose your file, and upload your data. 
You'll then be presented with the KEGG/HMDB/etc. ID, submit data. 
3. **Data Integrity Check** - Verify that MetaboAnalyst.ca successfully read the number of samples and metabolites that you uploaded, and that two groups were detected. Click `Skip` to ignore missing value estimation. This is actually slightly misleading; selecting `skip` will impute missing values with the smallest non-zero missing value in your uploaded data.
4. **Normalization** - As usual, select "normalization by median" and "log transformation" (against this bioinformatician's judgement). Click **Normalize** to carry out the normalization, then **Proceed** to view the result.
5. **Specify pathway analysis algorithms**
 * Pathway Enrichment Analysis - Select `Global Test`
 * Pathway Topology Analysis - Select `Relative-betweenness Centrality`
 * Select a pathway library - choose your organism, and the database to query against (KEGG or SMPDB). KEGG is more well-curated for the moment.
 * Specify a reference metabolome: keep the default selection: "Use all compounds in the selected pathways"
 * Click **Submit** to proceed.
6. **Output** - See below. Click "Submit" again to get to a download screen, where you can download all the results of analysis. 

## Output

This returns a table with the columns:

| Column name             | Description                                                                                                                                                                                                                                                                   |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pathway name            | common pathway name. Annoyingly, this does not always correspond to KEGG pathway names, e.g. "Glycolysis or Gluconeogenesis" in MetaboAnalyst is "Glycolysis / Gluconeogenesis" (or map00010) in KEGG.                                                                        |
| Match status            | number of hits/ number of compounds in that pathway                                                                                                                                                                                                                           |
| p, -log(p), Holm p, FDR | various incarnations of the p-value, of which FDR is of primary interest.                                                                                                                                                                                                     |
| Impact                  | A topological measure of "pathway impact", depending on the algorithm selected. As mentioned, I don't wouldn't pay too much attention to this, because the impact of a pathway should be the result of an actual biological analysis, not from a graph-theoretic computation. |

## How It Works (Roughly)

The heart of `globaltest` is a variant of linear regression (generalized linear model with a link function, for the interested), where all the metabolites and their coefficients are the independent variables, and the dependent variable are pre-defined functional processes (e.g. glycolysis). The aim is then to assess if the coefficients of regression are significantly different from zero. (More accurately, the the method assumes that all coefficients are identically distributed with a mean 0 and common variance *v*. The null hypothesis is to assess if *v* is nonzero). 

## Appendix

* **Visually check your data after uploading**. In the steps immediately after upload, you'll get to preview what metabolites you've uploaded to see which ones have been successfully converted into KEGG/HMDB/SMPDB IDs. MetaboAnalyst.ca sometimes does this thing where, even after uploading *your* data, it will process *its own* example data. (For web devs: my best guess is that they haven't explicitly dealt with sync/async requests.) 
* The code on the sidebar doesn't always work at the moment. That is, if you were to install `MetaboAnalystR v2.0.0` locally and try to run the script in `R Studio` or something, it won't run. At the time of this writing, there have been ~100 commits to `v2.0.0`, but no new release yet, so the current web version has probably changed enough to essentially cause `v2.0.0` to be deprecated. 
* **Why don't I pay that much attention to "pathway impact"?** - "pathways" were rather a mathematical over-abstraction of "things connected to other things". Unfortunately, the biological meaning of each node (actually, each compound) is lost in this abstraction into a mathematical network. See [here](https://liorpachter.wordpress.com/2014/02/10/the-network-nonsense-of-albert-laszlo-barabasi/) for a scathing analysis on the (mis)use of graph theory in general. 

### References

1. [A global test for groups of genes: testing association with a clinical outcome](https://www.ncbi.nlm.nih.gov/pubmed/14693814), Goeman JJ et. al. *(Bioinformatics 2004)*. 
2. [TopoGSA: network topological gene set analysis](https://academic.oup.com/bioinformatics/article/26/9/1271/201632), Enrico Glaab et. al., *Bioinformatics, Vol. 26, Issue 9, 1 May 2010*