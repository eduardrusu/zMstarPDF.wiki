# Welcome to the zMstarPDF wiki!

Our goal is to infer Mstar and redshift jointly for all galaxies in our strong lens fields, our calibration (CFHTLS) fields, and the corresponding analog fields in the Millennium Simulation. We can then use these to infer, approximately, the external convergence in our lens fields - but we need to estimate the systematic errors that we have likely incurred by doing this.

* **[Systematic Error Action Plan](https://github.com/eduardrusu/zMstarPDF/wiki/Plan-of-action-for-systematics-checks)**

-----

## Latest news:

**WEIGHT RATIOS USING PHOTOZ AND DERIVED STELLAR MASSES**   

Here are the results of the complete analysis using the Millennium Simulation to infer realistic error bars on weighted count ratios.

We used two of the semi-analytical galaxy models included in the simulation, which paint galaxies with realistic colors onto the simulated halos: Guo and SA. We attached realistic magnitude-dependent error bars to the galaxy fluxes, and computed photo-z with BPZ from either ugriz or ugriJHK fluxes (to match our lens field data and CFHTLENS, respectively). 

The catalogue z vs. photo-z plots for Guo and SA, respectively, are shown below. The SA galaxies show less scatter and bias than Guo. 
![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_5.gif)
![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_6.gif)

Below are the catalogue vs. derived stellar masses for Guo and SA, respectively. The stellar masses were derived with Lephare, where the redshift was fixed at the BPZ-derived value. Again, the SA results are better overall. 

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_4.gif)
![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_7.gif)

When computing weighted ratios we take ratios of weighted sums of galaxies, where in the nominator of the ratios we use ugriJHK data, and in the denominator we use ugriz data. Also, for the nominator we used a similar fraction of "specz" data to the one we have in the real lens field. We computed not only weighted sums, but also weighted medians * galaxy counts, which should be less affected by outliers. We explored limiting magnitudes of i=23,23.5 and 24, and galaxies over radii of 45, 60, 90 and 120 arcsec.

The two plots below show true vs. derived weighted ratios for Guo and SA, respectively, for both weighted sums and weighted medians * galaxy counts.

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_11.gif)
![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_12.gif)
 
Ratios incorporating Mstar^2 and Mstar^3 show large scatter and are systematically underestimated. This systematic offset is a result of using a different set of filters in the nominator and denominator, and would disappear if near-IR filters were used throughout. As seen, the offset is fixed for SA by the use of weighted medians * galaxy counts, while for Guo it becomes a constant offset in the opposite direction. However, if we decide to use only Mstar to first power, weighted medians * galaxy counts has a larger scatter, and it is better to use weighted sums, since the offset is small enough to be neglected.  

As shown in the plot below, the offset is larger for a deeper magnitude limit.

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_9.gif))

Also, as shown below, the scatter is larger for smaller aperture radii.

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/perseus_8.gif)

In the ratio plots above we have sampled from the P(z) and P(M|z) of each galaxy 20 times, but it appears that if we only take the best-fit redshift and its associated median Mstar, the scatter is slightly smaller. For this latter case, the rms on the Mstar-weighted count ratio is below:

Overall, below are the 

maglim/radius   23    23.5  24
      45        0.13  0.12  0.11      
      60        0.11  0.10  0.09
      90        0.09  0.08  0.08 
      120       0.08  0.07  0.06




These plots show no bias, but they show groups of outliers which have different distribution when different filters are used. When computing weighted ratios we take ratios of weighted sums of galaxies, where in the nominator of the ratios we use ugriJHK data, and in the denominator we use ugriz data. Since a sum is average * number_of_galaxies, this is sensitive to the presence of outliers. The plot above with ugriJHK masses shows outliers with underestimated Mstar. The fraction of outliers is small, but they are offset by two orders of magnitude, so their effect on the sum is significant. Therefore weighted ratios which have ugriJHK-derived Mstar will be systematically underestimated. The effect on weighted ratios incorporating photoz and not Mstar is much smaller, since Mstar has a much larger dynamical range than photoz. 

A solution to this is to use not ratios of weighted sums, but ratios of weighted median * number_of_galaxies, since median is less affected by outliers. The gif below shows that this does indeed fix most of the offset. 

![Weight ratios from the Millennium simulations, computed ratios using photoz and recomputed Mstar, versus ratios from "true" Mstar. The bias is much reduced if instead of summing up galaxies by different weights, we take median * number_of_galaxies](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/Guo24_12.gif)

 -----------------------
Here are some initial histograms of the various weight ratios (HE0435 against the CFHTLens calibration fields), from our quest to understand systematics. These are work in progress and are by no means the final results.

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