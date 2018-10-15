A head model describes how a given montage "illuminates" the brain. The term "head model" comes from the MEG/EEG literature, but the term "lead field matrix" is used in the NIRS setting.
  
This matrix is of size `nb_pairs x nb_wavelength x nb_vertices` and comprises the sensitivity of each cortical vertex with respect to a given optode pairs at a given wavelength. More precisely, for a given pair of source-detector, the sensitivity is proportional to the amount of light emitted by the source that is able to reach a given cortical point and scattered back to the detector.

It is involved in the forward model that links cortical hemodynamic signals to the optical signals measured by the montage: `y_scalp = M * y_cortex`.

In practice, M is computed as the product of the source fluence and the detector fluence.   

# Inputs

* NIRS data (montage definition): on which the process is applied (dragged-and-dropped in the process panel).
* 5-layers segmentation: 

  The segmentation volume used to compute fluence data must be available in the anatomy folder and labeled **"segmentation_5tissue"**. It is a volume of tissue indexes (integer from 0 to 4) with the same shape as the MRI, typically produced by freesurfer.

* fluences computed at each vertex in the field of view:

  Fluence volumes can be computed for a given anatomy using **refer to ...**. Alternatively, if you are using a nirstorm anatomical template (eg Colin27_4NIRS), precomputed fluences are available online and can be downloaded on demand from this process.

  **Warning:** fluence data take a lot of disk space (~1Mb per vertex, ~6Gb for a whole cortex - per wavelength). However, the download process will only fetch the fluence data that are required for the input montage. Expect between 200 Mb -- 500 Mb of fluence data. 

# Process parameters

<img src="https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/process_import_head_model_parameters.png" alt="Parameters for head model importation"/>



# Ouputs

# Example

 
  