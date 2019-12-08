# Statistical Quality Checks

This entails checking the measurement of each metabolite. The ideal case is for within-group variance to be zero, e.g.:

| Sample | Group     | my_metabolite |
|--------|-----------|---------------|
| s1     | treatment | 30,000        |
| s2     | treatment | 30,000        |
| s3     | treatment | 30,000        |
| s4     | control   | 50,000        |
| s5     | control   | 50,000        |
| s6     | control   | 50,000        |

If within-group variation is too high, subsequent differential-abundance tests can (and should) fail.

## Standard Error of the Mean (SEM)

This is an estimate of the difference between a sample mean, and the true population mean, which we'd ideally like to be as small as possible. Given by:

<img src="https://latex.codecogs.com/gif.latex?SEM=\frac{s}{\sqrt{n}}" title="SEM=\frac{s}{\sqrt{n}}" />

Where *s* is the sample standard deviation, and *n* is the sample size. Notice that there are two ways to make SEM as small as possible:
* a very small standard deviation, or
* a very large sample size

SEM is sometimes known as just "standard error", but I avoid using that because "standard error" means something else entirely in the context of linear regression. 

## Coefficient of Variation (CoV, or CV)

This is a confusing one. CoV is actually the most useful when comparing different measurements that have different units of measurements. For instance, say we have the following descriptive statistics of a group of individuals:

### Potential pitfalls

Admittedly, none of which are applicable to metabolomics data.