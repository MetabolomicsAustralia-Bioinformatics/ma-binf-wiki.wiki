# Differential Abundance of Metabolites between Groups

> All happy families are alike; each unhappy family is unhappy in its own way. - [The Anna Karenina principle](https://en.wikipedia.org/wiki/Anna_Karenina_principle)

This page covers two canonical statistical tests for assessing statistical significance of differential abundance between two sets of measurements (group1 vs. group 2), for a particular metabolite. 

## t-tests

The Anna Karenina principle, applied in this context, means that the t-test needs a lot of conditions to be met before the null hypothesis can be rejected (i.e the data supports the hypothesis that there *is* a difference between group means): the sample sizes have to be large enough, sample variances have to be small enough, sample means have to be different enough...and so on. Only if all these conditions are met will the t-test "pass". 

The setup of the two-tailed t-test:

> H<sub>0</sub>: &mu;<sub>1</sub> - &mu;<sub>2</sub> = 0. i.e. there is no difference between group means.

> H<sub>A</sub>: &mu;<sub>1</sub> - &mu;<sub>2</sub> &ne; 0. i.e. there is a difference between group means.

Properties and assumptions:

* **The data need not be drawn from a normal distribution** - This is never actually explicitly stated in the Student 1905 paper (only that the normal distribution is one such example distribution which satisfies certain mathematical assumptions in the construction of the t-test - see Student 1905, sections 2 to 4.). Moreover, in the paper itself, example datasets did not make any claims about the distribution of the data.
* **Works for small sample sizes** - Again, in the original paper, the author used sample sizes as small as 4. [Here](https://stats.stackexchange.com/questions/37993/is-there-a-minimum-sample-size-required-for-the-t-test-to-be-valid) is a fairly well-reasoned (and well-cited) discussion on minimum sample sizes and power on stats stackexchange. 

## Mann–Whitney U test

This is a statistical test that assess the *ranks* of each data point between groups, rather than the *magnitude* of the data points themselves.

### Properties

* Likely to be unreliable (i.e. underpowered) for small sample sizes. Note that power calculations (the probability of wrongly failing to reject the null, i.e. false positive) may not even readily available for non-parametric tests). To be safe, n >= 20 is advisable - of course, the more the merrier.
* I'm uncertain as to how this will tend to perform under conditions where two groups would be clearly separated, but for a single outlier (this is a surprisingly common occurrence). Say we have the following abundance measurements of two study groups (case vs. control), with 5 samples each, for some metabolite X:

| Group   | MetaboliteX    |
|---------|----------------|
| case    | 1,2,3,4,16     |
| control | 10,11,12,13,14 |

Note that the case group has a single outlier value of 16. This could be a real measurement, or a technical error; we'll never know. Interestingly:

* **Mann Whitney U test** - U-value for this dataset is 5. The critical value of U at p < .05 is 2. This result is *not significant* at p < 0.05. 
* **2-tailed t-test** - p = 0.0433. This result is *significant* at p < 0.05. 

The best way to resolve this is to screen the metabolites which are on the edge (say, with p-values that are near the selected threshold of significance), and then make decisions on how conservative the analyst chooses to be. 

## Correction for Multiple Comparisons

When testing multiple hypotheses at once (on the order of at least a few hundred), even when each hypothesis is tested at a stringent p-value, we may still expect a handful of false positives. For instance, for 1000 hypotheses, each tested at alpha = 0.05, we could expect 20 false positives. In order to correct for this, we'd require some kind of procedure that accounts for *the increased number of hypotheses being tested*. 