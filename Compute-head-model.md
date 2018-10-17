A head model describes how a given montage "illuminates" the brain. The term "head model" comes from the MEG/EEG literature, but the term "lead field matrix" is used in the NIRS setting.
  
This matrix is of size `nb_pairs x nb_wavelength x nb_vertices` and comprises the sensitivity of each cortical vertex with respect to a given optode pairs at a given wavelength. More precisely, for a given pair of source-detector, the sensitivity is proportional to the amount of light emitted by the source that is able to reach a given cortical point and scattered back to the detector.

It is involved in the forward model that links cortical hemodynamic signals to the optical signals measured by the montage: `y_scalp(lambda) = M(lambda) * y_cortex(lambda)`.

In practice, M is computed as the product of the source fluence and the detector fluence.   

# Inputs

* NIRS data (montage definition): on which the process is applied (to dragg-and-dropp in the process panel).
* 5-layers segmentation: 

  The segmentation volume used to compute fluence data must be available in the subject anatomy folder and labeled **"segmentation_5tissue"**. It is a volume of tissue indexes (integer from 0 to 4) with the same shape as the MRI, typically produced by freesurfer.

* fluences computed at each vertex in the field of view:

  Fluence volumes can be computed for a given anatomy using **refer to ...**. Alternatively, if you are using a nirstorm anatomical template (eg Colin27_4NIRS), precomputed fluences are available on-line and will be downloaded on demand from this process.

  **Warning:** fluence data take a lot of disk space (~1Mb per vertex, ~6Gb for a whole cortex - per wavelength). However, the download process will only fetch the fluence data that are required for the input montage. Expect between 200 Mb -- 500 Mb of fluence data for a typical NIRS montage. 

# Process parameters

![head model parameters](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/head_model_computation_setup.png)

* **Fluence Data Source**: the location of the fluence data files, which can either be.
    - the output path of the nirstorm processes "Compute fluence from montage" [TODO: link to doc]. This process must have been run using to the same current default anatomy. 
    - the URL of nirstorm repository: fluence data precomputed on the anatomical templates (eg Colin27_4NIRS).

* **Use closest available wavelength**: if fluences for a given wavelength are not found, then use fluences of the closest available wavelength in the data source. We recommend using the exact wavelength. If an anatomical template is used and a precomputation is not available for a given wavelength, then it is acceptable to use an inexact wavelength. The difference will be negligible compared with the anatomical uncertainty.

* **Grey matter masking**: constrain fluence data to the grey matter, to avoid partial volume effects.

* **Spatial smoothing**: smooth the output cortical sensitivity maps.

* **Smoothing FWHM**: full at half maximum of the spatial smoothing.

# Ouputs

![head model parameters](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/head_model_computation_output_db.png)

# Example

 
  