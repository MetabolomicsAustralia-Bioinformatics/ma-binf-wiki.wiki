# Overview of Statistics for "Semi-targeted" Analysis

**No amount of statistical sophistication can wrestle a generalizable result out of a sample size of 5.**

The rough procedure is:

0. Normalize the data
1. Do some reliability checks (*standard error of the mean* or *coefficient of variation*)
2. Do differential abundance (i.e. t-tests) for each metabolite
3. Do false-discovery rate correction, canonically with Benjamini-Hochberg.