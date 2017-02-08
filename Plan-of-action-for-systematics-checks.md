**Here we list the additional checks/updates we want to implement, following _Rusu et al. 2017_:**

* 5. Some of our galaxies have specz, which we will use when computing the histograms. When we look for similar lines of sight in the simulation, we should select the same fraction of objects with specz, and use their "true" _z_ instead of photo-z. RESULT/DECISION: We incorporated this in the code.

* 1. The 5-sigma detection limit for HE0435 (_Rusu et al. 2017_) was i=24.5, and it is the same for CFHTLenS. For WFI2033 the limit is 23.1. As a result, we need to adopt a shallower limiting magnitude for the WFI2033 study. I adopted i=23 (instead of i=23 & i=24 for HE0435). In addition, to check what effect the shallow data has on the galaxy detections, I performed detections in the _i_ as well as the _i+r_ bands.

* 2. The stellar masses for the WFI2033 field galaxies are very different whether or not I include the IRAC photometry. This is likely due to some bug, and I need to fix it

* 3. It is unclear to me how Scamp computes relative scalings in the FLXSCALE parameter when it produces photometry solutions on a set of individual exposures. Therefore it is hard to say how precise the final zero point of the coadded image is. This is not a problem for WFI2033, where the zero-points of each individual exposure have been calibrated by DES and I was able to compare the results, but it might be a problem for the other lenses, where we have SuprimeCam data. For the SuprimeCam data, Chris also suggested that I explore how the zero points depend on the color of the galaxies.

* 4. For HE0435 we used the Sextractor-reported photometry uncertainties. I realized that this underestimates the true uncertainties, by not accounting for pixel correlations in the convolved bands. To solve this, I adopted the procedure described in _Quadri et al 2007 (AJ, 134, 1103)_. As shown in the figure below, the uncertainties are increased.

![](https://github.com/eduardrusu/zMstarPDF/blob/master/Data/r.png)

* 5. This time I am using upper limits on the fluxes of objects which have reported magnitudes below the detection limits, when estimating photoz and Mstar. 

* 6. This time in the Millennium Simulation synthetic photometry I am also including the uncertainties in the zero-points of the real data
 
* 7. For the HE0435 study, in the Millennium Simulation synthetic photometry, I used equal error bars for galaxies within a given magnitude range in a given filter. Now, I am using a distribution rather than a fixed number.

* 8. As Tom Suggested, I will not be using a constant 1/r = 1/10" weight any longer for the galaxies within 10 arcsec of the lens 

* 9. For the HE0435 study I only considered the Mstar error bars reported by LePhare. These do not include systematics such as due to the choice of models and dust extinction law etc., so that the Mstar for any galaxy is not known to better than ~0.3 dex. Should I artificially boost the error bar to this value for each galaxy?

**Below we outline our plan of action which we implemented for _Rusu et al. 2017_, given the following sources of systematics that we have identified or want to explore:**

* **1. Photo-z estimation in the lens fields**: We want to use various photo-z codes (BPZ, EAZY, LEPHARE, STELLARPOPS) to estimate P(z) for the 4 lens fields, in order to test for systematics, since our data is not as well calibrated as CFHTLENS. RESULT/DECISION: In _Rusu et al. 2017_ we used 2 codes, BPZ and EAZY, and employed the best-fit photo-z value as well as 10 different samples extracted from the P(z) of each galaxy. We accounted for the resulting scatter when estimating the field under/over-density.

* **2. Photo-z template/filter mismatch between lens and normalisation fields**: The CFHTLenS data was very carefully calibrated, and the SED templates were carefully chosen, so it may not be fruitful to use multiple codes/templates in order to re-estimate P(z) on the CFHTLENS catalogue. This would save a lot of time. Even if, for example, a certain choice of templates biases P(z) in a certain way, the biases would likely be different for the lens fields and CFHTLenS, which have different numbers of filters, with differently calibrated photometry. So using the same templates for both catalogues would not remove the bias. *How do we quantify this systematic?* RESULT/DECISION: In _Rusu et al. 2017_ we used the galaxies with available spectroscopy in order to calibrate the photometry, and employed the template set which produces the best results (least scatter/bias). For the Millennium Simulation, we took into account what was done differently to CFHTLenS and the lens field galaxies.

* **3. Approximating the joint PDF for Mstar and z**: CFHTLenS currently provides P(z) from BPZ, and Mstar=Mstar(z_BEST_BPZ) from Lephare. We need to a) convert this into an approximate P(z,Mstar) and b) do the same thing in our lens fields (and the calibration simulated fields). 

*Possible strategy 1: above a certain P(z) threshold, hold _z_ fix and use Lephare to compute Mstar=Mstar(z) for each value of z. Lephare outputs Mstar_med, Mstar_inf, Mstar_sup, which we record. It would take about a couple of weeks to do this on the whole CFHTLenS catalogue.*

*Possible strategy 2: assume that Pr(Mstar|z) is the same for all values of z, except for a simple D-squared scaling in the central Mstar value. This would take no extra Lephare calculation.
When we compute the weight ratios, we randomly select N points from P(z). For each of these, we select one Mstar value from P(Mstar=Mstar(z)), which we assume to be centered around Mstar=Mstar(z), with a Gaussian of sigma=Mstar_med-Mstar_inf(or _sup) on each side. This gives P(Mstar|z)P(z), and is computationally fast.*

The same approach can be used to estimate photo-z and stellar mass from the Millennium simulation, on a subsample chosen to be as large as CFHTLENS. *How do we quantify the systematic from using this approximation?*

RESULT/DECISION: In _Rusu et al. 2017_ for each galaxy in the field of the lens we sampled 10 values from P(z,Mstar). We only used the best-fit _z_ and Mstar values from CFHTLenS (we in fact recomputed Mstar by using the Millennium Simulation cosmology), since there are very many CFHTLenS fields, so that it does not matter statistically whether or not we sample from the P(z,Mstar) of each CFHTLenS galaxy.

* **4. Inconsistent use of templates in separate z and Mstar inferences**: In the above scheme we effectively use different code/templates when measuring z then we use for measuring Mstar. The complicated dependence on metallicity, extinction etc., which are considered independently if z and Mstar are not determined at the same time, means that we may get a modified P(z,Mstar) by doing so. The only solution would be to use STELLARPOPS, which we are unable to run. *How do we quantify this?* RESULT/DECISION: In _Rusu et al. 2017_ we decided that the scheme above is sufficient for the field galaxies, because it matches what was done for CFHTLenS.


## Tests involving CFHTLenS:

* 1. Something we need to to do is test if we are affected by the star-galaxy classification and the CFHTLENS incompleteness at i=23-24. We can do this by recalculating the histograms, where we set the limiting magnitude to i=23, 23.25, 35.5, 23.75, and see how the average, median of the count ratios change. For star-galaxy classification in particular, we compute the histograms using the original CFHTLENS classification on the one hand, but also by extending that classification to i>23, using machine learning. RESULT/DECISION: In _Rusu et al. 2017_ we considered i=23 and 24. We found that the final distributions for the external convergence do not vary much.
* 2. We also explore the choice of different apertures around our lens fields: 120", 90", 60", 45". We expect larger apertures to wash away the signal and have ratios closer to unity. RESULT/DECISION: In _Rusu et al. 2017_ we considered 120" and 45". We found that the final distributions for the external convergence do not vary much.

## Tests involving the Millennium simulation:

* 1. We need to identify lines of sight from the simulations that have weight ratios matching the lens fields/CFHTLENS weight ratios. There are no masks to worry about in the simulation catalogues. Just as in the case of lens fields/CFHTLENS, we can set up a grid of cells 4'x4' to cover the simulated catalogue, and for each cell compute weighted counts. For each cell, we divide the weighted counts by the weighted counts of all other cells in turn, thus obtaining distributions similar to those for lens fields/CFHTLENS. From these distributions we select the ones that have the same properties (average, median) with the ones for our 4 lenses. When we compute the weighted counts from the simulations, we should use the BPZ-, Lephare-determined photo-z and Mstar, but we can also repeat this using the "true" z, Mstar. This will give as a measure of how the scatter introduces by photo-z affects our count ratios. Also, it is unnecessary to work on the whole simulated catalogues. A subsample of 4 fields, matching the sky coverage of the CFHTLENS wide fields, should be what we need. RESULT/DECISION: We did this for the whole simulation.
* 2. Just as for the real data, we use the simulation to explore how the ratios change when using different magnitude cuts and aperture sizes. RESULT/DECISION: We did this in _Rusu et al. 2017_.
* 3. When measuring photo-z and Mstar for the simulated catalogue, it should be enough to use just BPZ for photo-z, and Lephare for stellar mass, just like for CFHTLENS; there should be no need to use multiple codes (EAZY,FAST), since the simulated photometry is homogeneous, and weighted ratios computed with different codes should be very similar. Again, this saves time. RESULT/DECISION: We did this.
* 4. According to Stefan's readme, the simulated galaxy models become incomplete for galaxies with stellar masses M_Stellar ~ 1e9 Msolar and below due to limited resolution of the simulation. So the catalog is stellar-mass limited at low redshifts. In the lens fields and CFHTLENS, there is a significant fraction of objects with lower stellar masses. To test for effects introduced by the simulation incompleteness, we could redo all the simulated histograms by taking a lower stellar mass cut of 1e9 Msolar. RESULT/DECISION: The 1e9 Msolar is not strict, just that the incompleteness decreases for lower masses. Our approach is relatively insensitive to this, because we use count ratios for both the real data (field/CFHTLenS) as well as the Millennium Simulation. 
* 5. Some of our galaxies have specz, which we will use when computing the histograms. When we look for similar lines of sight in the simulation, we should select the same fraction of objects with specz, and use their "true" _z_ instead of photo-z. RESULT/DECISION: We incorporated this in the code.
* 6. Other necessary checks? RESULT/DECISION: In _Rusu et al. 2017_ we provide a complete list of the systematics we tested.