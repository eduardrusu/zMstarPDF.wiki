Here we outline our plan of action, given the following sources of systematics that we have identified or want to explore:


* **Photo-z estimation in the lens fields**: We want to use various photo-z codes (BPZ, EAZY, LEPHARE, STELLARPOPS) to estimate P(z) for the 4 lens fields, in order to test for systematics, since our data is not as well calibrated as CFHTLENS. In _[Rusu et al. 2017]_  

* **Photo-z template/filter mismatch between lens and normalisation fields**: The CFHTLenS data was very carefully calibrated, and the SED templates were carefully chosen, so it may not be fruitful to use multiple codes/templates in order to re-estimate P(z) on the CFHTLENS catalogue. This would save a lot of time. Even if, for example, a certain choice of templates biases P(z) in a certain way, the biases would likely be different for the lens fields and CFHTLenS, which have different numbers of filters, with differently calibrated photometry. So using the same templates for both catalogues would not remove the bias. *How do we quantify this systematic?*

* **Approximating the joint PDF for Mstar and z**: CFHTLenS currently provides P(z) from BPZ, and Mstar=Mstar(z_BEST_BPZ) from Lephare. We need to a) convert this into an approximate P(z,Mstar) and b) do the same thing in our lens fields (and the calibration simulated fields). 

*Possible strategy 1: above a certain P(z) threshold, hold z fix and use Lephare to compute Mstar=Mstar(z) for each value of z. Lephare outputs Mstar_med, Mstar_inf, Mstar_sup, which we record. It would take about a couple of weeks to do this on the whole CFHTLenS catalogue.*

*Possible strategy 2: assume that Pr(Mstar|z) is the same for all values of z, except for a simple D-squared scaling in the central Mstar value. This would take no extra Lephare calculation.
When we compute the weight ratios, we randomly select N points from P(z). For each of these, we select one Mstar value from P(Mstar=Mstar(z)), which we assume to be centered around Mstar=Mstar(z), with a Gaussian of sigma=Mstar_med-Mstar_inf(or _sup) on each side. This gives P(Mstar|z)P(z), and is computationally fast.*

The same approach can be used to estimate photo-z and stellar mass from the Millennium simulation, on a subsample chosen to be as large as CFHTLENS. *How do we quantify the systematic from using this approximation?*

* **Inconsistent use of templates in separate z and Mstar inferences**: In the above scheme we effectively use different code/templates when measuring z then we use for measuring Mstar. The complicated dependence on metallicity, extinction etc., which are considered independently if z and Mstar are not determined at the same time, means that we may get a modified P(z,Mstar) by doing so. The only solution would be to use STELLARPOPS, which we are unable to run. *How do we quantify this?*

While we run the photo-z and stellar mass codes on CFHTLENS and the Millennium simulation and wait for the results, we can explore various systematics, but using only the best-fit photo-z and stellar mass values already available, instead of P(z) and P(Mstar).

## Tests involving CFHTLenS:

- Something we need to to do is test if we are affected by the star-galaxy classification and the CFHTLENS incompleteness at i=23-24. We can do this by recalculating the histograms, where we set the limiting magnitude to i=23, 23.25, 35.5, 23.75, and see how the average, median of the count ratios change. For star-galaxy classification in particular, we compute the histograms using the original CFHTLENS classification on the one hand, but also by extending that classification to i>23, using machine learning
- We also explore the choice of different apertures around our lens fields: 120", 90", 60", 45". We expect larger apertures to wash away the signal and have ratios closer to unity.

## Tests involving the Millennium simulation:

- we need to identify lines of sight from the simulations that have weight ratios matching the lens fields/CFHTLENS weight ratios. There are no masks to worry about in the simulation catalogues. Just as in the case of lens fields/CFHTLENS, we can set up a grid of cells 4'x4' to cover the simulated catalogue, and for each cell compute weighted counts. For each cell, we divide the weighted counts by the weighted counts of all other cells in turn, thus obtaining distributions similar to those for lens fields/CFHTLENS. From these distributions we select the ones that have the same properties (average, median) with the ones for our 4 lenses. When we compute the weighted counts from the simulations, we should use the BPZ-, Lephare-determined photo-z and Mstar, but we can also repeat this using the "true" z, Mstar. This will give as a measure of how the scatter introduces by photo-z affects our count ratios. Also, it is unnecessary to work on the whole simulated catalogues. A subsample of 4 fields, matching the sky coverage of the CFHTLENS wide fields, should be what we need.
- Just as for the real data, we use the simulation to explore how the ratios change when using different magnitude cuts and aperture sizes
- When measuring photo-z and Mstar for the simulated catalogue, it should be enough to use just BPZ for photo-z, and Lephare for stellar mass, just like for CFHTLENS; there should be no need to use multiple codes (EAZY,FAST), since the simulated photometry is homogeneous, and weighted ratios computed with different codes should be very similar. Again, this saves time.
- right now a concern is that the histograms look different if we use the best-fit photo-z and Mstar, and if we use a rudimentary P(z) and P(Mstar). But can we say that the histograms using P(z) and P(Mstar) are closer to reality? We can check this by comparing both of these, in the Millennium simulations, with the histograms obtained using the "true" z and Mstar.
- we can also compute histograms for lens fields/simulations, to see how they compare with lens fields/CFHTLENS. We expect to see some differences, to say the least because the simulation uses a different cosmology.
- according to Stefan's readme, the simulated galaxy models become incomplete for galaxies with stellar masses M_Stellar ~ 1e9 Msolar and below due to limited resolution of the simulation. So the catalog is stellar-mass limited at low redshifts. In the lens fields and CFHTLENS, there is a significant fraction of objects with lower stellar masses. To test for effects introduced by the simulation incompleteness, we could redo all the simulated histograms by taking a lower stellar mass cut of 1e9 Msolar
- some of our galaxies have specz, which we will use when computing the histograms. When we look for similar lines of sight in the simulation, we should select the same fraction of objects with specz, and use their "true" z instead of photo-z
- other necessary checks?

