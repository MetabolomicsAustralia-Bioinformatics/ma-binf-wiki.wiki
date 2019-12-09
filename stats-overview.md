# Overview of Statistics for "Semi-targeted" Analysis

**No amount of statistical sophistication can wrestle a generalizable result out of a sample size of 5.**

The rough procedure is:

0. Normalize the data
1. Do some reliability checks (*standard error of the mean* or *coefficient of variation*)
2. Do differential abundance (i.e. t-tests) for each metabolite
3. Do false-discovery rate correction, canonically with Benjamini-Hochberg.

## Some Comments on Statistics

* **Just take a basic stats course on Coursera.** - It's not that hard (this stuff is regularly taught to teenagers!), and overall just makes life easier than if one were to slog on with having only half-baked understanding of statistics for years on end. 
* **DS vs. Statistics** - There's lots of different opinions which I won't go into here, but one of the key differences: generally speaking, statisticians deliberately design a controlled experiment, then test hypotheses based on their experiment. Data scientists are simply given a whole lot of data, that were probably not initially harvested for any particular reason, and so is just a lot of data about the state of the world *as is*. 