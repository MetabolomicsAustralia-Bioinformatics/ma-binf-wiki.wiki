# Normalization

This should serve as a first introductory text in normalization, before moving on to the R vignettes that I've written [here](https://github.com/MetabolomicsAustralia-Bioinformatics/my_vignettes).

### Why Normalize

The point of normalization is to preserve biological variability (that is, the "natural" variability of measurement inherent to almost any phenomena being studied; e.g. gene expression levels, ion intensity levels, microarray signal intensity), and to remove all other kinds of unwanted variability (e.g. errors in pipetting, sample collection, lab hardware etc.). The main problem is that it's not easy to pinpoint every last known source of unwanted variability. 

I reckon that normalization is either very easy, or very difficult. That is, the variability introduced by some technical aspect of the experiment procedure was obvious to point out (e.g. sample dry weight), then that could be done quite easily (just divide by the respective sample dry weights). It becomes a little more difficult when causes of variability are not so obvious. 

### Current Normalization Procedure

MA currently does a log2 transform, followed by median-normalization. This is similar to the method introduced in [1]. To re-iterate (from [1]), the advantages of this procedure are:
* A log transform decouples a *multiplicative error term* into an *additive* one (see [1], model 1). This works for microarray data, where variance increases with signal intensity. I have also (anecdotally) observed LC data to have such similar behaviour. 
* Sample-wise median normalization removes variation *between* samples (regardless of whether this variation is unwanted or not), by shifting (subtracting) each value by the median of the respective sample median. This is especially important for microarray data because of an attempt to fit a linear model (See [1], model 1 or 2), but there is no analogous procedure in metabolomics. 

[1] There is no silver bullet – a guide to low-level data transforms and normalisation methods for microarray data. Kreil DP et. al., Brief Bioinform. (2005)