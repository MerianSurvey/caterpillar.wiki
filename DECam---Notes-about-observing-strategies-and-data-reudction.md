## DECam: Observing Strategies and Data Reduction

- #decam #merian

---- 

### General Information
- [DECam Community Science Workshop 2018: Science Highlights, Coming Opportunities, LSST Synergies](https://www.noao.edu/meetings/decam2018/agenda.php)
	
### DES: Dark Energy Survey

- [The Dark Energy Survey Image Processing Pipeline](https://arxiv.org/abs/1801.03177)
	- DES data are handled by the `DESDM` system, not the community pipeline.
	- The `DESDM` can be found [here](https://des.ncsa.illinois.edu/releases/dr1/dr1-docs/processing)
- [The Dark Energy Survey: Data Release 1](https://iopscience.iop.org/article/10.3847/1538-4365/aae9f0/pdf)

- **Data Volume**: A single raw DECam exposure is ∼0.5 GB in size (compressed), and DES collects ∼300 science exposures per night. **150 GB** of raw data per night.

- **Observing Strategy**: 
	-  DES exposures are offset by roughly half the focal plane radius on average in successive visits to the same field, or “hex,” such that objects are observed by different CCDs in each “tiling.” This observing strategy minimizes inhomogeneities from the DECam geometry and enhances the relative photometric calibration. Blanco is an equatorial mount telescope, and there is no rotation between dithered and/or repeated exposures.
	-  Each position in the DES DR1 footprint is typically covered by three to five overlapping DECam exposures in each of the grizY bands.



### DECaLS: DESI Legacy Imaging Surveys

- [The DECaLS Proposal](https://www.legacysurvey.org/files/LargeSurvey.pdf)
- [Overview of the DESI Legacy Imaging Surveys](https://ui.adsabs.harvard.edu/abs/2019AJ....157..168D/abstract)

-  Imaging from the Legacy Surveys is first reduced through the NOAO Community Pipeline before being processed using the `Tractor.`
	-  `legacypipe` can be found [here](https://github.com/legacysurvey/legacypipe)
-  
- **Observing Strategy**: 
	- For the DECaLS observations, we adopt a tiling pattern (from [Hardin, Sloane, and Smith](http://neilsloane.com/icosahedral.codes/)) which can cover the entire sky with 15,872 tiles and which results in an effective area per tile of 2.60 deg2
	- DECam can reach the required depths for the fiducial DESI target (see § A) in total exposure times of 140, 100, and 200 sec in g, r, z in “nominal” conditions, defined as photometric and clear skies with seeing FWHM of 1.3 arcsec, airmass of 1.0 (i.e., zenith pointing), and sky brightness of 22.04, 20.91, and 18.46 AB mag arcsec−2, respectively. Accounting for weather loss, DECam is capable of imaging 9000 deg2 of the footprint of the Legacy Surveys to this depth in 157 scheduled nights
	- Because of the incomplete fill factor of DECam, **a 3-pass observing strategy** has been designed where these depths are met with 2 of the 3 exposures.
	- **Tiling Strategy**:  Our strategy is to use triplets of exposures offset by ∼1/3 the focal plane diameter + a small random offset, splitting the observations into 3 tilings of the sky: the “A” pointings will only be observed under photometric observations. The offset “B” and “C” pointings will ∼double the depth, fill the remaining gaps, and offer additional tie-downs in the photometric solutions for that fraction that happen to be photometric.
		-  We will tile the 6200 deg2 (500 more will be covered by DES) with 3 passes with large dithers; given the CCD gaps and 2 non-working CCDs, this will ensure that ∼99% of the footprint will be covered by a minimum of 2 passes.
		-  Because of gaps in the DECam focal plane, the tiling strategy will result in 99.5% of the footprint with at least 1 covering, 94% with at least 2 coverings, and 62% with 3 coverings
		-  This simple strategy is near-optimal for uniform coverage (Holmes, Hogg & Rix, 2012). It will result in photometry with the highest level of relative calibration possible given the sparse sampling.


### LARGER: Lyman Alpha Galaxies in the Epoch of Reionization (Narrow-band Survey):

- From [Zheng et al. 2019, PASP](https://arxiv.org/pdf/1903.09045.pdf)
	-  The exposure time per NB964 frame is **900s**. 
	-  Consecutive exposures are dithered by **∼100"**, so chip gaps and bad pixels do not lead to blank areas in the final stacks.
	-  We also take 0.5-1 hr z-band and Y -band exposures per field to exclude possible transients.

- **Note about DECam performance under low counts**:
	- As noted in the DECam handbook, some amplifiers are non-linear below ∼1000 e−. The pipeline can correct this, but it is better to take exposure long enough to avoid this.
	- Need to estimate the count-rate of sky background, then estimate the total count given the typical GAIN values of DECam CCD and the exposure time.
	- This can also provide the estimate of sky background brightness.

- Another important issue on the filter profile is about the wavelength-shifts at different locations of the filter. If there exist wavelength shifts, nearby sky emission lines can be included so that the survey depth is dependent on the filter positions

#### **Data Quality Reduction**:

- From [Zheng et al. 2017](https://arxiv.org/pdf/1703.02985.pdf) (COSMOS field)
	- The individual frames were stacked following the weighting method in Annis et al. (2014) with `SWarp.`
	- The zero-magnitudes of the DECam images were calibrated to the Subaru Suprime-Cam broadband magnitudes of the stars in the public COSMOS/UltraVISTA KS-selected catalog.
	- We calculated the narrowband completeness via Monte Carlo simulations with the `BALROG` software (Suchyta et al. 2016).

- From [Hu et al. 2019](https://arxiv.org/pdf/1903.09046.pdf) (COSMOS and CDFS field)
	- **Image Stacking**:  for each individual DECam frame, we obtain the PSF, atmospheric transmission, and exposure time to generate a weight mask using those parameters and the weight map provided by DECam Community Pipeline.
		- PSF estimated using `PSFex.`
		- We utilize a 4σ-clipping method to reject artifacts in each frame (i.e., satellite trails, meteors, etc.) that have not been masked out by the bad pixels masks provided by DECam Community Pipeline.
		- We use `SWarp` (Bertin et al. 2002) to resample and stack flux-normalized images with weight masks, and we obtain a stacked science image and a composite weight map.
	- **Photometric Calibration**:
		- The NB964 images are photometrically calibrated with **∼900 A and B type stars** in each field. More specifically, we use Python package SED Fitter (Robitaille et al. 2007) to perform spectral energy distribution fitting to the broadband photometries of stars with Castelli & Kurucz (2004) models (Castelli & Kurucz 2004) and then convolve the spectra with NB964 transmission curve to calculate the magnitudes of these stars in NB964 images.

### DECaPS: The DECam Plane Survey

- From [Schlafly et al. 2017](https://arxiv.org/pdf/1710.01309.pdf)
	-  DECaPS adopts a three-pass dither strategy, where each part of the footprint is observed with three different exposures, slightly offset from one another. The survey uses the three-pass tiling strategy developed for the DECam Legacy Survey (DESI Collaboration et al. 2016a,b)
	-  This tiling scheme uniformly covers the sky with pointings separated by distances closely matched to the DECam field of view. The three passes' field centers are slightly rotated relative to one another to dither the exposures around each tile center, filling in the gaps in the DECam focal plan.
	
	- Data reduction:
		- Based on the CP calibrated images (`InstCal`) and build a DECaPS pipeline that supplementary cosmetic masking, removal of jump in background level on CCD S7, and make a catalog
		
----
		
## Notes 2020-09-30

### Observing Strategy 

- **Tiling Strategy**:
	- We have the tiling patterns designed for DECaLS from Arjun Dey and Dustin Lang. It is a carefully designed seven passes of DECam exposures that cover the whole sky. DECaLS uses pass 1, 2, & 3. 
	- Under the 3 passes strategy, DECaLs have 99% of the area covered by 2 passes; 3 passes cover ~60% of the footprint. So we know the performance of this strategy pretty well. 
	- We can make use of the other passes if we want more than 3 exposures.
	- In addition to the CCD gaps, DECam also has bad CCD and amplifiers, but it is not a big deal under this tiling strategy unless we require really uniform coverage of an area.
	- We can visualize the exposure coverage and even individual CCD coverage of the 3-pass strategy on LegacyViewer. 
	- **TODO**: Prioritize some regions for Y1: We should design the 1st yr footprint based on the S19A HSC release, where the imaging and catalog data are available. And we should prioritize regions overlapping with other surveys.

- **Bright Star Mask**:
	- We will adopt the HSC bright star mask since the main science goal will rely on HSC g-g lensing measurement. After S18A, the new release will adopt a new background subtraction strategy so that the star mask will be smaller than before. We have the mask files now so that we can estimate their impact. 
	There are a few really bright stars in the expected footprint that have destroyed pretty much a whole HSC exposure. I was thinking about avoiding these regions during the design. But Dustin reminded me that DECam has a much larger FoV, so even for a star like Arcturus, not all exposure will be rendered useless. So I think maybe we don't need to worry about this. 
- **Exposure Time**:
	- For narrow-band filters, we want to make sure the ADU of the background in a given exposure will be high enough. DECam CCD becomes nonlinear when ADU drops below 1000. So we need to make sure our exposure time is long enough to avoid that. 
	- This is a concern for the "real" NB filter like the one used for LAE search. It should be Ok for us, but we could double-check. 
- **Broadband Data**:
	- Since we will tie our photometry to HSC broadband data, and we also have DECaLS data available, it is not really necessary to get broadband data on the same night. We certainly cannot afford to do that for the whole survey. But maybe for a few regions, such as the deep fields, we can do that and use it to test the photometric calibration accuracy. 
	We will not use the FGCM method developed by DES since we only have single-band data in one night.

### Data Reduction

- **Calibration of the Filter**
	- When the first filter is delivered to Blanco, we need to communicate with the summit crew to ensure they take proper calibration data, including the star flat. These data will enable us to use the community pipeline to reduce the data.
	- They can also estimate the real response curve and its spatial variation within the FoV using DECAL...This could be important to use. And let's hope the response curves are uniform across the FoV...

### Data Reduction

- **Calibration of the Filter**
	- When the first filter is delivered to Blanco, we need to communicate with the summit crew to ensure they take proper calibration data, including the star flat. These data will enable us to use the community pipeline to reduce the data.
	- They can also estimate the real response curve and its spatial variation within the FoV using DECAL...This could be important to use. And let's hope the response curves are uniform across the FoV...

- **Basic Data Reduction**
	- Based on what we have learned from different sources, there should be no problem dealing with these data using the community pipeline (CP). And the data reduction should happen in the background after the observation. We can go to NOAO and download the data after a while. 
	- We still need to communicate with Frank Valdes, who is in charge of CP, to ensure the basic data reduction is Ok. 
	- The CP will happen after every night's observation. It will create almost science-ready single-exposure data. For a single pointing, it can coadd a few dither to fill the gaps between CCDs. But if we are going to cover a large sky area, the CP cannot help us with that. 
		- So, we can grab the reduced single exposure data and handle the rest ourselves. Or we can organize the dithers for a single pointing together and let CP get a coadd for us.
		- For the real coadd process, we need to have a tiling strategy for the coadd data. For example, we can use the `brick` system by DECaLS or the `tract` system by HSC. 
	- Deep fields contain data from multiple nights, so it should be handled slightly differently. Based on the experience of the LARGER survey, we should let CP get the coadd data for a single night for us, then deal with the stacking on our own.

- **Photometric Calibration**
	- According to the LARGER survey, there should be no problem if we directly tie the photometry to HSC broadband data. The only issue is that our seeing might be significantly worse than the HSC ones, so we need to take that into account. Or we can use the DECaLS survey data. Both surveys calibrate the flux in AB magnitude and tie everything to the PS1 star catalog.
	- We can start with the observed stellar templates and calculate the theoretical color-terms for our narrow band. We can decide which broad-band color-combinations to use and what's the functional form. 
	- For the real calibration, I think we still want to use real, relatively isolated, not-saturated stars from the PS1 catalog to derive the color terms. For that, we need to do SED fitting to these stars, then derive the expected NB filter magnitude.
