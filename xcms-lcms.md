# XCMS for LCMS

* `xcms` provides 2 main algorithms for peak picking: 
 1. `MatchedFilter` for profile or centroid low resolution MS data
 2. `centwave` for centroid high resolution MS data
* `centwave` aims to detect regions of interest with less than a defined deviation of m/z in consecutive scans.
* Deviation must be lower than the value of the parameter `ppm`.
* The value has to be set according the mass spec machine accuracy.
* Set `peakwidth (min, max)`: c(20, 50) for HPLC, c(5, 12) for UPLC. The main purpose of `peakwidth` is to roughly estimate the peak width range; it is *not* a threshold. Wavelets used for peak detection are calculated from this parameter. Do not choose minimum peak width to be "too small"; this will not increase sensitivity, but cause peaks to be split. 
* `ppm` - related to m/z. Fluctuation of m/z values from scan to scan. Depends on mass spec accuracy.
* `peakwidth` - related to RT. Range of chromatographic peak widths (in seconds)
* `mzdiff` - related to m/z and RT. Minimum difference of mz for peaks with overlapping retention time (coeluting peak). Must be negative to allow overlap. e.g. -0.001 or 0.05.
* `Prefilter c(k,I)` - related to intensity. A peak must be present in k scans with an intensity greater than I.
* `snthresh` - related to intensity. Ratio signal/noise threshold.
* `noise` - related to intensity. Each centroid must be greater than this value.

