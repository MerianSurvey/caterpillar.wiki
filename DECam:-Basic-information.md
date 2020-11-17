## DECam Basics

- #decam #merian 

----

### Basic Properties

- [DECam Data handbook](https://www.noao.edu/meetings/decam/media/DECam_Data_Handbook.pdf)
	- 62 2k X 4k CCDs; a total of 520M pixels
	- **FoV**: 3.0 square degree
	- **Pixel scale**: 0.263 arcsec/unbinned pixel
	- **CCD Gaps**: 201 pixels in rows; 153 pixels in columns
	- **Exposure overheads**: Readout + overhead: 17+3 sec

- [Status of the DECam CCD](http://www.ctio.noao.edu/noao/content/Status-DECam-CCDs)

### Observing using DECam

- [The DECam User Guide](http://www.ctio.noao.edu/noao/content/DECam-User-Guide)


### Data Reduction Pipeline

- [The DECam Community Pipeline Reference](https://ui.adsabs.harvard.edu/abs/2014ASPC..485..379V/abstract)
- [Detailed Description of the DECam Community Pipeline](https://www.noao.edu/noao/staff/fvaldes/CPDocPrelim/PL201_3.html)
- [Current DECam Calibration Files](http://www.ctio.noao.edu/noao/content/DECam-Calibration-Files)


#### List of Calibration Steps

- Electronic Bias Calibration
- Crosstalk Correction
- Saturation Masking
- Bad Pixel Masking and Interpolation
- Bias Calibration
- Linearity Correction
- Flat Field Gain Calibration
- Fringe Pattern Subtraction
- Bleed Trail and Edge Bleed Masking and Interpolation
- Astrometric Calibration
- Single Exposure Cosmic Ray Masking
- Photometric Characterization
- Sky Pattern Removal
- Illumination Correction
- Pixel Area Correction (not in V3.x.x)
- Remapping
- Multi-Exposure Transient Masking
- Coadding/Stacking

#### List of CP Calibration Files

- Crosstalk Coefficient File
- Saturation Level File
- Linearity File
- World Coordinate System Coefficients File
- Bad Pixel Map
- Bias/Zero Calibrations
- Dome Flat Calibrations
- Star Flat Calibrations
	- The star flat calibrations, one per filter, is a master calibration created outside of the CP. It is produced from many dithered exposures of a modestly dense stellar field taken as part of a separate calibration program.
- Fringe Calibrations
- Illumination Calibrations
	- Grouped by the filter are derived from run datasets when the exposures are sufficiently numerous, dithered, and unaffected by large sources.

#### Data Products

- There are currently four classes of data products: calibrations, instrumentally calibrated single exposures (non-remapped and remapped), and stacked (two versions of background subtraction). Each of these consists of the basic image flux data plus various ancillary files associated with the flux data. The current ancillary file types are data quality, weight, and coverage/exposure maps.