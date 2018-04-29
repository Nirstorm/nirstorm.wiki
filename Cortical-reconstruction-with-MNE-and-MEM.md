This tutorial illustrates how to perform NIRS reconstruction using weighted Minimum Norm Estimate (MNE) and Maximum Entropy on the Mean (MEM).

Authors: 
* Zhengchen Cai, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
* Thomas Vincent, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada

# Presentation of the experiment

* Visual checkerboard task: 13 blocks of 20 seconds each, with rest period of 15 to 25 seconds
* One subject, one run of 17 minutes acquired with a sampling rate of 5Hz
* 2 sources and 10 detectors
* 2 wavelengths: 685nm and 830nm
* 3T MRI anatomy process by [FreeSurfer 5.3.0](https://surfer.nmr.mgh.harvard.edu/) and [SPM12](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/)

# Download and installation
* **Requirements**: You have already followed all the [[http://neuroimage.usc.edu/brainstorm/Tutorials|Brainstorm instroduction tutorials #1 to #6]] and NIRSTORM tutorial [[http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping|Tutorial: NIRS data importation, visualization and response estimate in the optode space]]
* The [[https://github.com/Nirstorm/nirstorm|nirstorm plugin]] has been downloaded and installed. [[https://github.com/Nirstorm/nirstorm#installation|See this page]] for instructions on installation
* Go to the [[http://neuroimage.usc.edu/bst/download.php|Download page]] of this website, and download the file: **sample_nirs_reconstruction.zip**
* Start Brainstorm (Matlab scripts or stand-alone version)

====== Import protocol ======
* Left-click on Brainstorm main panel > **File** > **Load protocol** > **Load from zip file > **Select the downloaded protocol file - **sample_nirs_reconstruction.zip**
* Switch to the "anatomy" view of the protocol and you should have a subject folder named as **Demo, **unfold the subject folder by left-clicking the "+" infront of the subject name, the following anatomical data will be used in this tutorial:
   - MRI: 3T MRI image of the subject
   - **Segmentation_5tissues**: anatomical segmentation performed by [[https://surfer.nmr.mgh.harvard.edu/|FreeSurfer 5.3.0]] and [[http://www.fil.ion.ucl.ac.uk/spm/software/spm12/|SPM12,]] tissues types contains scalp (labeled as 1), skull (labeled as 2), CSF (labeled as 3), gray matter (labeled as 4) and white matter 
	 (labeled as 5). In general, one could use segmentations calculated by other software. Note that the segmentation file was improted into Brainstorm as a MRI file, please make sure the label values are correct by double clicking 
	 on the segmentation file and reviewing by MRIViewer of Brainstorm. 
   - **Voronoi interpolator for MRI onto mid_25002v**: volume to cortical surface projection of NIRS sensitivity by using voronoi based projection ([[https://www.sciencedirect.com/science/article/pii/S105381190600139X?via%3Dihub|Grova C et al, Neuroimage 2006]]). This is process could be done by running one of 
	 the NIRSTORM process: **Run** > **NIRS** > **Compute Voronoi volume-to-cortex interpolator** > **select subject**  
   - **head_mask (10000,2,2)**: head mask calculated and remashed by Brainstorm. Note that the default head mask calculated by Brainstorm is not homogeneous. To reduce the NIRS montage registration error, it is always better to 
	 remash the head mash by **right-click the head mask file** > **right-click Remesh** > **enter 10000 as vertices number** 
   - **mid_25002V**: Resampled original mid-surface (mid_262390V) calculated by [[https://surfer.nmr.mgh.harvard.edu/|FreeSurfer 5.3.0]] which is in the middle of the pial and white surface. To get this file, one need to **right-click on the mid_262390V** > **select Less vertices** 
	 >  **enter 25000 as the number of vertices. **Note that this surface will be the reconstruction space in this tutorial, in general cases, one could use other surfaces (e.g. pial and white surface) and resample the surface according to 
	 the resolution requirement of the reconstruction. For **Maximum Entropy on the Mean (MEM), **25000 vertices is recommended. 

**Please make sure the default MRI, head mesh and cortical surface in the anatomy view are the ones listed above. To assign the default one, just right-click the MRI/scalp/cortex file and select Set as default MRI/scalp/cortex.**

* Switch to the "functional" view of the protocol and unfold the subject named as Demo. One should have the following folders and files:
   - **VisualTask_BlockDesign **folder which is the raw data review folder imported by "[[http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping|Review NIRS raw file"]]**. **
   - **VisualTask_BlockDesign_head_proj **folder which is the imported raw NIRS data following steps: drag and drop "Link to raw file" into the process field and press "Run". In the process menu, select "NIRS > Project montage to   
	 head mesh". Note that the motage registration could be done more accurately by Brainstorm process "[[http://neuroimage.usc.edu/brainstorm/Tutorials/ChannelFile|Refine registration with head points]]". This process requires at least 100 digitized head points. 
   - **VisualTask_BlockDesign_head_proj **folder contains several pre-porcessed files listed below 
	 - **NIRS-BRS channels (48)**: NIRS channel file. One could visualize the montage by double clicking this file 
	 - **NIRS data: **imported raw NIRS data 
	 - **NIRS data | IIP-filtered(0.005-0.5Hz)**: band-pass filtered raw data in between 0.005 and 0.5 Hz. This process suppose to remove the drift due to the detector sensitivity influenced by temperature change during 
	   acquisition
	 - **NIRS dOD**: log-ratio converted delta optical density
	 - **NIRS dOD | low(0.1Hz)**: low-pass (0.1Hz high cut-off) filtered dOD to remove cardiac and respiratory artifact 
	 - **Visual (13 files)**:  13 block trials exported from NIRS dOD | low(0.1Hz) with a window size of -10 seconds to 40 seconds 
	 - **AvgStderr Visual (13)**: block averaged trial of Visual (13 files) with standard error as erro bar. This data trial will be the import of the reconstruction

{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 14-44-44.png?width=1200}}

====== Pre-processing ======
* The pre-processing steps involved in this tutorial is listed blow. For more details of NIRS data pre-porcessing please refer to [[http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping|this tutorial]]. 
- Raw data importing and motage projection onto the head mesh
- Band-pass filtering (0.005 - 0.5Hz)
- Log-ration conversion
- Low-pass filtering of dOD (0.1Hz)
- Block trials (-10 - 40s) exportation and window averaging

====== NIRS reconstruction ======
NIRS reconstruction or tomography is solving two main problems. One is the **forward problem** which generates a forward model or sensitivity matrix that maps the absorption changes along the cortical region to optical density changes measured by each channel (Boas et al., 2002). Another is the **inverse problem** which consists in reconstructing the changes of hemodynamic activity within the brain from scalp measurements together with a forward model (Arridge, 2011). The forward problem can be solved by generating a **head model** that is specific for light propagation within the head. This requires a well-segmented head which contains five tissue types (i.e. scalp, skull, CSF, white matter and gray matter) and the optical proprietaries (i.e. absorption and scatting cofficient) of each tissue. On the other hand, solving the inverse problem is to solve a so-called ill-posed problem which has infinate number of solutions. To obtain a unique solution, specific reconstruction algorism are needed. In this tutorial, two reconsturction will be included that are Maximum Entropy on the Mean (MEM) and depth weighted Minimum Norm Estimate (MNE). 

====== Forward model calculation ======
Fluences of light for each optode (i.e. source and detector) was estimated by Monte Carlo simulations using MCXLAB developed by (Fang and Boas, 2009, http://mcx.space/wiki/index.cgi?Doc/MCXLAB). Sensitivity values in each voxel of each channel were computed by multiplication of fluence rate distributions using the adjoint method according to the Rytov approximation as described in (Boas et al., 2002). NIRSTORM can call MCXLAB and calculate the fluences for each optode. To do so, one has to set the MCXLAB folder path in matlab and has **a dedicated graphics card since MCXLAB is running by parallel computation using GPU**. Don worry, the sample package in this tutorial already contains all of the fluences files calculated by the firs step as following. If you are not able to run MCXLAB, just skip the first step. 
* Drag and drop "**AvgStderr Visual (13)**" into the process field and press "Run". In the process menu, select "NIRS > **Compute fluences for optodes by MCXlab**". Enter the fluences output path as set the parameters as the  
   following snapshot. All these parameters are described in detail on [[http://mcx.space/wiki/index.cgi?Doc/README|MCXLAB wiki page.]] The important ones are **cfg.gpuid** which indicate which GPU one would like to use for calculation and **cfg.nphoton** which assigns the number 
   of photon will be launched in the Monte Carlo simulations. The fluences data included in this package were calculated using **10**^{8} photons. If you have multiple GPUs, it is always better to use the one that is not working for 
   displaying purpose.  **Swep GPU **allows users to launch the computation one GPU by another **only when** the cooling system is not able to maintain a good temperature for graphic card during heavy computations. To reduce the 
   output file size, one could check the "**Set threshold for fluences**" and specify the threshold value. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 14-50-50.png}} 
* Drag and drop "**AvgStderr Visual (13)**" into the process field and press "Run". In the process menu, select "NIRS > **Compute head model from fluence**". Copy and paste the fluences file path into the **Fluence Data Source. **Checkbox "**Mask sensitivity projection in gray matter**" allows to only project the sensitivity values within gray matter to the cortex surface. "**Smooth the surface based sensitivity map"** will spatially smooth the sensitivity arrording to the FWHM value. After running this process, a NIRS head model file called **"NIRS head model from fluence"** will be showed in the functional folder. Note that in NIRSTORM, the sensitivity values within the gray matter volume were be projected onto the cortical surface using the Voronoi based method proposed by (Grova et al., 2006). This volume to surface interpolation method has the ability to preserve sulco-gyral morphology. After the interpolation, the sensitivity value of each vertex of the cortex mesh (default mesh in the anatomical view of Brainstorm) represents the mean sensitivity of a corresponding set of voxles that have closest distances to a certain vertex than to all other verties. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 14-52-17.png}}{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 14-54-15.png?height=408}}
* To visualize the sensitivity or head model on the cortical space, one need to Drag and drop "**AvgStderr Visual (13)**" into the process field and press "Run". In the process menu, select "NIRS > **Extract sensitivity surfaces from head model**". The sensitivity profile of each wavelength of the whole montage will be listed as "**Summed sensitivites -WL1"** and "**Summed sensitivites -WL1". **Users are also able to check the channel wised sensitivity map. Double click "**Sensitivites - WL1"** and "**Sensitivites - WL2" **and enter the number for instance **"101"** in the "**Time panel"** to show the sensitivity map of **S1D1**. With the same logic, 210 will be used for S2D10. The following .gif figure shows the summed sensitivity profile of the montage (top) and the sensitivity map of each channel (bottom).
{{..\Figure_NIRS_Reconstruction\Sensitivity.gif?width=1200}}

====== Reconstruction using Maximum Entropy on the Mean (MEM) ======
Maximum Entropy on the Mean (MEM) framework was first proposed by (Amblard et al., 2004) and then applied and evaluated in Electroencephalography (EEG) and Magnetoencephalography (MEG) studies to solve inverse problem for source localization (Grova et al., 2006; Chowdhury et al., 2013).  We have adapted, improved and evaluated NIRS reconstruction using MEM. Using realistic simulations and well-controlled finger tapping data, we demonstrated excellent accuracy and stability of DOT using MEM, when recovering the locations of the underlying hemodynamic responses together with their spatial extent along the cortical surface. Please refer to [[http://neuroimage.usc.edu/brainstorm/Tutorials/TutBEst|this tutorial]] for more details of MEM. Note that performing MEM requires the **BEst – "Brain Entropy in space and time" **package which is included in the NIRSTORM package. 
* Drag and drop "**AvgStderr Visual (13)**" into the process field and press "Run". In the process menu, select "NIRS > **Source reconstruction - cMEM**". 
   - **Reconstruction Field of view** (distance to montage border) defines the "Field of view" of the reconstruction. Since NIRS montage usually only covers part of the brain, it is not necessary to preform reconstuction to the whole 
	 brain. This field of view is defined by the distance between 100% inflated cortex sruface and the border of the montage on the head mesh (outline of all the optodes). 
   - **Depth weighting factor for MNE** and **Depth weighting factor for MEM** defines how much depth weighting one would like to set within the rang of [0 1]. The higher the value is the deeper the reconstruction would go. We 
	  highly recommend to use 0.5 for MNE and 0.3 for MEM in most of the cases. If needed, only tune the MEM one to be lower values for deeper regions. Please keep in mind that NIRS is a teachnique that can only detect 
	  hemodynamic activities within superfical regions of the brain. Depth weighting in NIRS reconstruction is mainly to somehow compensate the fact that NIRS sensitivity decrease exponentially to the depth and the reconsturcion 
	  prefers only very superfical regions without any depth weighting.  
	- **Set neghborhood order automatically **will automatically define the clustering parameter (neighborhood order) in MEM. Otherwise please make sure to set one in the MEM options panel during next step. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 15-03-20.png}}

* Select "**cMEM"** in the "**MEM options"** panel. Keep most of the prarmeters by default and set other parameters as following: 
 - Data definition > **Time window**: 0-35s which means only the data within 0 to 35 seconds will be reconstructed
 - Data definition > **Beaseline > within data > Window: **-5-0s which defines the baseline window that will be used to calculate the noise covariance matirx in MEM
 - Clustering > **Neighborhood order**: If "**Set neghborhood order automatically" **is not checked in the previous step, please give a number such as **"8" **for NIRS reconstruction. This neghborhood order defines the region growing 
   based clustering in MEM framework. Please refer to [[http://neuroimage.usc.edu/brainstorm/Tutorials/TutBEst|this tutorial]] for details. If "**Set neghborhood order automatically" **is checked in the previous step, this number will not be considered during MEM computation.
 - CPU parallel computation is allowed in MEM computation. To do so, click Expert and check Matlab parallel computing and make sure the parallel pool of Matlab is opened. This could save the time almost # of CPU cluster fold.  
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 15-03-58.png}}{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 15-05-34.png?height=606}}

* After around 15 minutes, the resonstruction will be finished. Unfold **AvgStderrL Visual(13), **MEM reconstruction results will be showed. To check the reconstruction map, just double click the file such as **"cMEM sources - HbO"** and **"cMEM sources - HbO". **Multiple results using different parameters can be listed under the same file. Since the reconstruction of each wavelength was done indepently, the reconstructed map of each wavelength was also avaiable to check. 
* To check the reconstructed time course of HbO/HbR, one need to mannually define a **scout** region and set the **Scout function as "All", **select "**Relative"** in "Time serier options > Values". [[http://neuroimage.usc.edu/brainstorm/Tutorials/Scouts|This tutorial]] contains all the details of using scout function. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 16-11-33.png?width=1200}}

====== Reconstruction using depth weighted Minimum Norm Estimate (MNE) ======
Minimum norm estimation is one of the most widely used reconstruction method in NIRS tomography. It minimizes the l_{2}-norm of the reconstruction error along with Tikhonov regularization (Boas et al., 2004b). 
* Drag and drop "**AvgStderr Visual (13)**" into the process field and press "Run". In the process menu, select "NIRS > **Source reconstruction - wMNE**". 
* All the parameter definitions have the same meanning as ones in MEM panel. Compute noise covariance of the baseline MNE will compute the noise covariance matrix according to the baseline window defined below. Otherwise, identity matrix will be used to model the noise covariance. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 16-16-01.png}}

* Note that standard L-Curve method (Hansen, 2000) was applied to optimize the regularization parameter in MNE model. This actually needs to solve the MNE equation several times to find the optimized regularization parameter so that it will take around 8 minutes to finish. Two L-Curves will be plotted right after the calculation. And the reconstruction results will be listed under "**AvgStderr Visual (13)**". Reconstructed time course can be plotted by using the scout function as mentioned in MEM section.  
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 15-14-18.png?width=600}}
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 16-20-12.png?width=1200}}

====== Influences of resampling the cortical surface ======
The cortical surface used in this tutorial was the **mid_25002V **which is resampled original mid-surface (mid_262390V) calculated by [[https://surfer.nmr.mgh.harvard.edu/|FreeSurfer 5.3.0.]] One may know that the surface mesh calculated by FreeSurfer is not homogeneous and there might be self-intersecting triangular elements. NIRS reconstruction in NIRSTORM is performing in surface space and some steps are related to the surface mesh quility such as the sensitivity projection using the Voronoi method and the cortex clustering in MEM. One could use the Brainstorm build-in fuction "**Resample surface"** by right-clicking on the original mid-surface (mid_262390V) and select one of the resampling options such as **iso2mesh **which can solve the problem of inhomogeneous and self-intersecting. By using this resampled cortical surface, we expected even better restruction results. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 16-22-12.png}}
* Just for fun, please set the resampled surface as the default cortex and redo the analysis mentioned above. Of course the **Compute Voronoi volume-to-cortex interpolator** and the **Compute head model from fluence **have to be recalculated since the default cortex mesh has been changed. The comparsion of the MEM reconstruction using the previous mid-surface (top) and the current one (bottom) is showed below. As one can see, the current one is smoother due the the fact that the mesh is more homogeneous. 
{{..\Figure_NIRS_Reconstruction\Screenshot from 2018-04-03 16-10-53.png?width=1200}}

