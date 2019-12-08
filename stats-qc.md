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