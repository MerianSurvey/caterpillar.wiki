## Astrometric Calibration for the Merian Survey

---- 

- #merian

### Reference Catalogs

- [HSC pipeline reference catalog can be found here](http://tigress-web.princeton.edu/~HSC/refcats/)
	- Current PS1 version is: `ps1_pv3_3pi_20170110`. On HSC website, it is in `astrometry.net` format and is a compilation of many small files.

- `legacypipe` is no longer using PS-1 catalog, but there is still a copy of PS-1 on the NERSC computer. Should copy it over to local hard drive and `Tiger`.
	- The `PS1` catalog at `Cori` is at `/project/projectdirs/cosmo/work/ps1/cats/chunks-qz-star-v3`
		- The `ps1cat.py` that has the `HealpixedCatalog` class is [here](https://github.com/legacysurvey/legacypipe/blob/master/py/legacypipe/ps1cat.py)
	- The `Gaia` catalog at `Cori` is at `/project/projectdirs/cosmo/work/gaia/chunks-gaia-dr2-astrom-2`
		- The `gaiacat.py` has the `GaiaCatalog` class is [here](https://github.com/legacysurvey/legacypipe/blob/master/py/legacypipe/gaiacat.py).

### Learning from the `legacypipe`

- [Test cases for astrometry](https://github.com/legacysurvey/legacypipe/blob/master/py/test/astrom.py)

- `py/legacypipe/gaiacat.py` has the class to access and match with Gaia catalogs organized by their `healpix` pixel number:
	- `GaiaCatalog()` class is a super set of `HealpixedCatalog()` class.
	- `get_catalog_radec_box()` method
	- Can also convert all the `nan` in proper motions to zero.

- `py/legacypipe/ps1cat.py` contains the definition of `HealpixedCatalog()` class:
	- This is used to find all the PS1 stars in a given DECaLS CCD.
	- `healpix_for_radec()`: Returns the `healpix` number for a given single (scalar) RA,Dec.
	- `get_catalog_in_wcs()`: Returns the catalogs overlapping with a WCS header.

- `py/legacypipe/ps1cat.py` also defines the `ps1cat` class:
	- Location of the catalogs is defined in the environment variable `PS1CAT_DIR`
	- `get_stars()`: Return the set of PS1 or Gaia-PS1 matched stars on a given CCD with well-measured `grz` magnitudes.

- `py/legacypipe/ps1cat.py` also has `ps1_to_decam` which defines the color-terms between PS-1 and DECam

- `py/legacypipe/reference.py`:
	- `get_reference_sources(survey, targetwcs, pixscale, bands)`, uses the `read_gaia()` function.

- `py/legacyanalysis/profile-ccds-touching-wcs.py`:
	- This is also useful for [[Merian - Stacking]]
	- `ccds_touching_wcs(targetwcs, ccds, ccdrad=0.17, polygons=True)`: to see if a WCS touches one CCD image.
	- Here the `ccds` is a `fits_table` object of CCDs. `fits_table` is from `astrometry.util.fits`.
	- It makes use of the `polygons_intersect` function from `astrometry.util.miscutils`.

- `py/legacyanalysis/refit-wcs.py`: 
	- Re-fit the WCS for a given CCD based on: `expnum`, `ccdname`.
	- This script also has something to do with force photometry of stars.
	