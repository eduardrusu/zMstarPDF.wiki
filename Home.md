# Welcome to the zMstarPDF wiki!

Our goal is to infer Mstar and redshift jointly for all galaxies in our strong lens fields, our calibration (CFHTLS) fields, and the corresponding analog fields in the Millennium Simulation. We can then use these to infer, approximately, the external convergence in our lens fields - but we need to estimate the systematic errors that we have likely incurred by doing this.

* **[Systematic Error Action Plan](https://github.com/eduardrusu/zMstarPDF/wiki/Plan-of-action-for-systematics-checks)**

-----

## Latest news:
 
DATE: Here are some initial histograms of the various weight ratios (HE0435 against the CFHTLens calibration fields), from our quest to understand systematics. These are work in progress and are by no means the final results.

![](https://github.com/eduardrusu/zMstarPDF/blob/32522b5e4098788da4bb16c80a68204049c3be51/Data/HE0435overdensities_orig.png)
Each point in the data is the ratio of the weights (e.g. number of galaxies) in the HE0435 4'x4' field, and a field of the same size from CFHTLens. Masks cover the same regions in both fields, and CFHTLens fields with more than 50% or 75% of their area masked are removed. The best-fit values for z and Mstar from the CFHTLens catalogue are used. 

![](https://github.com/eduardrusu/zMstarPDF/blob/32522b5e4098788da4bb16c80a68204049c3be51/Data/HE0435overdensities_orig_i23.png)
Instead of counting all galaxies down to i=24, only those down to i=23 are counted
![](https://github.com/eduardrusu/zMstarPDF/blob/32522b5e4098788da4bb16c80a68204049c3be51/Data/HE0435overdensities_samp.png)
Instead of choosing just the best-fit values for z and Mstar, an approximation of P(z) and P(Mstar) was taken by assuming a gaussian with width equal to the difference between the best-fit value and the upper/lower 68% interval. 100 samples were drawn from this distribution, each representing a data point

![](https://github.com/eduardrusu/zMstarPDF/blob/32522b5e4098788da4bb16c80a68204049c3be51/Data/HE0435overdensities_samp_i23.png)
Same as above, for i<23

![](https://github.com/eduardrusu/zMstarPDF/blob/32522b5e4098788da4bb16c80a68204049c3be51/Data/HE0435overdensities_samp_noCFHTLENSsamp.png)
Similar to the third plot, but this time P(z) and P(Mstar) were only considered for the HE0435 objects

**WEIGHT RATIOS USING PHOTOZ AND DERIVED STELLAR MASSES**   

We are interested to know what is the effect of using ratios of weighted sums from real observational data, since for most galaxies we have no spectroscopic data. Below are two plots of Mstar computed from photoz versus "true" catalogue Mstar, where the galaxy fluxes are from semianalytical models painted over halos in the Millennium simulation. Either ugriz (to simulate CFHTLENS) or ugriJHK (to simulate real lens fields) are used. 

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/mstarmilleniumGuo_ugriJHK.png)

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/mstarmilleniumGuo_ugriz.png)

These plots show no bias, but they show groups of outliers which have different distribution when different filters are used. When computing weighted ratios we take ratios of weighted sums of galaxies, where in the nominator of the ratios we use ugriJHK data, and in the denominator we use ugriz data. Since a sum is average * number_of_galaxies, this is sensitive to the presence of outliers. The plot above with ugriJHK masses shows outliers with underestimated Mstar. The fraction of outliers is small, but they are offset by two orders of magnitude, so their effect on the sum is significant. Therefore weighted ratios which have ugriJHK-derived Mstar will be systematically underestimated. The effect on weighted ratios incorporating photoz and not Mstar is much smaller, since Mstar has a much larger dynamical range than photoz. 

A solution to this is to use not ratios of weighted sums, but ratios of weighted median * number_of_galaxies, since median is less affected by outliers. The gif below shows that this does indeed fix most of the offset. 

![Weight ratios from the Millennium simulations, computed ratios using photoz and recomputed Mstar, versus ratios from "true" Mstar. The bias is much reduced if instead of summing up galaxies by different weights, we take median * number_of_galaxies](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/Guo24_12.gif)