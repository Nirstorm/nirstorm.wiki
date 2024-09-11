# NIRSTORM 2024
This page corresponds the mini-course given at the fNIRS conference in 20224. More information here: https://fnirs2024.fnirs.org/educational-course/minicourses/minicourse-edda-cg16/

# Outline:
- [Requirements](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#requirements)
- [Setup](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#setup)
- [Tutorials](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#Course)
- * [Module 1: Optimal Montage](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#module-1-optimal-montage)
- * [Module 2 : Channel-space analysis](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#module-2--channel-space-analysis)
- * [Module 3: Source-space analysis](https://github.com/Nirstorm/nirstorm/wiki/Mini-course-2024#module-3-source-space-analysis)



# Requirements 

* **Hardware**: a basic recent laptop should be fine.
* **An internet connection**. A dedicated wifi connection will be available on site for the participants of the workshop.
* **Operating system**: Linux, windows or Mac OS. Everything should work on all systems though we recommend using Linux since more tests have been done with it.
* **Disk space**: the full installation with dependencies and sample data should take no more than **4Gb**. Some space can be freed by cleaning the CPLEX dependency (saves ~3Gb).
* **Matlab**: version **> R2015b** is recommended.  
* **Before attending the workshop**: Please complete the following Setup section.

# Setup

## Brainstorm

If Brainstorm is already installed, update to the latest version (Menu bar: Update > Update Brainstorm).

For a new installation, Brainstorm requires a user to be registered in order to download it. This allows their development team to track their usage. Consult [Brainstorm tutorial ](https://neuroimage.usc.edu/brainstorm/Installation) for instruction on how to download Brainstorm   


For the first time it runs, brainstorm asks to specify a database folder. This will be the place where all the data imported by brainstorm will go. Create a folder named `brainstorm_db` in your `Documents` folder and specify it as your main brainstorm database. Then, the main brainstorm interface will be displayed. 


No prior knowledge of brainstorm is mandatory for the current workshop session which should cover the basics. However, if one wishes to get familiar with brainstorm features, we refer to the [brainstorm tutorials page](https://neuroimage.usc.edu/brainstorm/Tutorials).

**Important for mac users:** If the right-click doesn't work anywhere in the Brainstorm interface and you cannot get to see the popup menus in the database explorer, try to change the configuration of your trackpad in the system preferences and enable left-click.
Alternatively, connect a standard external mouse with two buttons. Some Apple pointing devices do not interact very well with Java/Matlab.


## CPLEX

CPLEX is a set of tools to perform functional optimization edited by IBM. It is used here to solve the integer programming problem during the optimal montage computation (last tutorial of this workshop).  
For license concerns, we cannot bundle the CPLEX library within NIRSTORM. One can purchase a **free** copy of CPLEX if they are students or academics. 

For this tutorial, download CPLEX 12.10. 

To download CPLEX :
* Visit http://ibm.biz/CPLEXonAI and create an account using your institutional email
* Once you are connected; go down the page and click on software and then ILOG CPLEX Optimization Studio and click on download. A new page will open
* In the search options,  select text, and write: "IBM ILOG CPLEX Optimization Studio V12.10 Multiplatform Multilingual eAssembly"
* Download "IBM ILOG CPLEX Optimization Studio V12.10 for X Multiplatform Multilingual" where X is your operating system (eg. Windows, Linux, MacOs)
* For MacOs, install CPlex. 
* For Linux, and Windows, unzip the file in your Documents

Finally, **add the path to the CPLEX Matlab bindings to the Matlab path**: go to the "Home" tab, click "Set path" (yellow folder icon) then click on "Add with subfolders" and select the folder of the CPLEX Matlab bindings.

In Mac, this file is in your application folder.

If you cannot get a working version of CPLEX, let us know during the workshop and we'll try to help you.

## Plug-In 

![enter image description here][12]

Using Brainstorm [plug-in system](https://neuroimage.usc.edu/brainstorm/Tutorials/Plugins), download the following plugins : 
* NIRS > NIRSTORM
* NIRS > MCXLAB-cl
* SPM12
* Inverse > Brainentropy 


## Download data sets

The total disk space required after data download and installation is **~1.3Go**. The size is quite large because of the optical data that are required for the computation of the forward model. The dataset can be downloaded from: https://osf.io/md54y/?view_only=0d8ad17d1e1449b5ad36864eeb3424ed . 

For the optimal montage, download Colin27 template, to do so, execute the following command in Matlab : 
nst_bst_set_template_anatomy('Colin27_4NIRS_Jan19', 0, 1)


** Licence ** This tutorial dataset (NIRS and MRI data) remains proprietary of the MultiFunkIm Laboratory of Dr Grova, at PERFORM centre, Concordia University, Montreal. Its use and transfer outside the Brainstorm tutorial, e.g. for research purposes, is prohibited without written consent from our group. For questions please contact Christophe Grova: christophe.grova@concordia.ca


## Download presentation slides

Presentation slides linked to this tutorial can be found at: https://docs.google.com/presentation/d/1coEdtI50Xpc_v4R9Vn5UiK0tkW4mUZuw/edit?usp=share_link&ouid=114007975416410855082&rtpof=true&sd=true



# Course 


## Module 1: Optimal Montage


This process is part of the **experiment planning**, taking place before the acquisition, where the experimenter wants to define where to place the optode on the scalp. Usually, a NIRS montage has limited coverage over the head and hence optodes are placed specifically on top of a predefined target cortical region of interest (ROI). However, due to the non-trivial light propagation across head tissues as well as the complex cortical topology, the optode placement cannot be optimally based solely on a pure geometrical criterion.
 
Here, the computation of the optimal NIRS montage consists of finding the set of optode coordinates whose **sensitivity to a predefined region of interest is maximized** ([Machado et al., 2014](#ref_machado2014); [Pellegrino et al., 2016](#ref_pellegrino2016)).

To achieve this, this process requires:
* an anatomical MRI,
* pre-computed fluence data,
* a target ROI, either on the cortex or on the scalp.

For ease of configuration, the current tutorial relies on the Colin27 template adapted to NIRS (included in the workshop sample data). Indeed, fluence maps have already been pre-computed for this anatomy so that one can directly run the optimal montage process without going through the forward model computation. However, the most accurate results are obtained when using the subject-specific MRI. The current procedure can be straightforwardly transposed to any MRI.   

Note that fluence data available in the downloaded sample data cover only the region of interest considered here. It amounts to around 1/10th of the head and data takes ~500Mb. In order not to have to download the whole head data (~6 Gb), NIRSTORM provides an on-demand fluence download system (specifically for the Colin27 template). 
It will download only the fluence data required to cover the considered region if they are not already available on the local drive (in `.brainstorm/defaults/nirstorm/fluence/MRI__Colin27_4NIRS`).

### Setup

 * Create a new subject, called "Subject_OM", with the default set-up
 * Go to the anatomy view, right-click on Subject_OM and select "Use template > Colin27_4NIRS_Jan19". To download the Colin27 template, to do so, execute the following command in Matlab : 
nst_bst_set_template_anatomy('Colin27_4NIRS_Jan19', 0, 1)

<img width="740" alt="Capture d’écran 2022-10-08 à 05 51 28" src="https://user-images.githubusercontent.com/24530402/194701508-3ed5b27f-f7b9-4166-95dd-67d2c547f63a.png">

### ROI definition

For ease of reproducibility, the ROI definition is atlas-based. For this tutorial, we will target the frontopolar gyrus. For that, we will target the region labeled "RPF G_and_S_transv_frontopol" from the Destrieux atlas. To visualise the region, 
  * Open the **mid** cortical mesh by double-clicking on it in the anatomical view of Subject_OM
  * Select the scout panel and use the drop-down menu to show the Destrieux atlas
  * Select the scout defining the bottom of the frontopolar gyrus, labeled "RPF G_and_S_transv_frontopol".

<img width="812" alt="Capture d’écran 2022-10-08 à 05 54 55" src="https://user-images.githubusercontent.com/24530402/194701658-d536eab1-82bb-43e5-a21e-0e9010fab091.png">

### Compute the optimal montage

The optimal montage works by searching for the best possible layout of optode pairings within a given region on the head mesh (search space). Each vertex in this region is a candidate holder on which an optode (source or detector) can be placed.
A montage is best if it maximizes the optical sensitivity over a pre-defined cortical region of interest.

Without any file in the process panel, click run and then NIRS > Source > Compute optimal montage. Select the subject and click on Edit. The following figure should appear : 

<img width="1144" alt="Capture d’écran 2022-10-08 à 17 40 21" src="https://user-images.githubusercontent.com/24530402/194728688-fa5789fb-e3ff-4c84-829d-2c4d81d86eee.png">



Here are the process parameters to fill in, along with some explanation about them:

* Cortical scout (target ROI), select Destrieux atlas and G_and_S_transv_frontopol R. 

* Search space : To avoid the explicit definition of the head region (search space), we will use the option 'use default search space' which constructs the head scout by projecting the target cortical scout onto the head mesh. Use 3 cm for the extent of scalp projection. Alternatively, note that the head scout could be given explicitly by selecting the head scout.

Montage : 
 * **Number of sources**: 4  
    Maximal number of sources in the optimal montage. The actual number in the resulting montage may be lower. 

 * **Number of detectors**: 8  
    Maximal number of detectors in the optimal montage. The actual number in the resulting montage may be lower.
   
 * **Number of adjacent**: 2  
    Minimal number of detectors that must be seen by any given source.
 * **Range of optodes distance**: 20 - 40 mm  
    Minimal and maximal distance between two optodes (source or detector). This applies to source-source, detector-dectector, and source-detector distances.
 * **Minimum source detector distance**: 20  mm  
    Minimal distance between a source and a detector.

Fluence information
 * **Fluence Data Source (URL or path)**: enter the path to the fluences. For colin27, specify "http://thomasvincent.xyz/nst_data/fluence/" and the necessary fluences will be automatically downloaded. 

 * **Wavelength (nm)**: 685  
   The wavelength of the fluence to load and which will be used to compute the optical sensitivity to the target cortical ROI. Note that optimal montages vary only very slightly across wavelengths. Hence we don't need to use the two actual wavelengths used during acquisitions. This saves some computation time!

* **Segmentation label **:   the label used to describe the tissues in your segmentation file. Here scalp (labeled as 1), skull (labeled as 2), CSF (labeled as 3), grey matter (labeled as 4), and white matter (labeled as 5)

Output: 

 * **Output condition name**: Optimal_Montage_frontal  
   The name of the condition (output functional folder) which will contain the computed montage.

* ** Folder for weight table ** : Folder to save the optical sensitivity to the target cortical ROI. 


### Process execution

The optimal montage computations comprise the following steps with their typical execution time in brackets:

   * **Mesh and anatomy loading** [< 10 sec]
   * **Loading of fluence files** [< 1 min]
   
     Fluence files will be first searched for in the folder .brainstorm/default/nirstorm/fluence.
     If not available, they will be requested from the resource specified previously (online here).
   
   * **Computation of the weight table (summed sensitivities)** [< 3 min]

     For every candidate pair, the sensitivity is computed by summation of the normalized fluence products over the cortical target ROI.
     This is done only for pairs fulfilling the distance constraints. This step if skipped if the weight table folder is specified and a weight table was already pre-computed. 

   * **Linear mixed integer optimization using CPLEX** [~ 5 min]   

     This is the main optimization procedure. It explores the search space and iteratively optimizes the combination of optode pairings while guaranteeing model constraints.

   * **Output saving** [< 5 sec] 
 
### Results

Switch to the functional tab of Subject_OM.

Under the newly created folder "Optimal_Montage_frontal", double click on "**NIRS-BRS channels (19)**". This will display the optimal montage along with some scalp regions. Ignore these regions for now.  

In the view control panel, switch the "Surface" tab, click on the "+" icon in the top right and select "cortex".
This will show the cortical mesh with the target frontopolar ROI for which the montage was optimized:
 
![unnamed](https://user-images.githubusercontent.com/29985544/73297420-8c8d4a80-41d9-11ea-8816-04873d5722d5.jpg)

In order to use the optode coordinates in a neuronavigation, they can be exported as a CSV file. 
Right-click on "**NIRS-BRS channels (19)**", select "**File > Export to File**" then for "Files of Type:" select "NIRS: Brainsight (*.txt)". Go to the folder `Documents\Nirstorm_workshop_PERFORM_2020` and enter filename "optimal_montage_frontal.txt".

Here is the content of the exported coordinate file, whose format can directly be used with the Brainsight neuronavigation system:
```
# Version: 5
# Coordinate system: NIftI-Aligned
# Created by: Brainstorm (nirstorm plugin)
# units: millimetres, degrees, milliseconds, and microvolts
# Encoding: UTF-8
# Notes: Each column is delimited by a tab. Each value within a column is delimited by a semicolon.
# Sample Name	Index	Loc. X	Loc. Y	Loc. Z	Offset
S1	1	61.801026	53.794879	20.827570	0.0
S2	2	58.614179	65.147586	-12.996690	0.0
S3	3	18.340509	84.492701	3.992621	0.0
S4	4	0.721182	85.338992	16.268421	0.0
D1	5	52.653816	67.712105	8.169515	0.0
D2	6	36.819009	72.131463	32.357219	0.0
D3	7	35.263908	77.335821	12.195818	0.0
D4	8	30.828533	79.924480	-26.315089	0.0
D5	9	43.354290	77.996386	-9.680977	0.0
D6	10	8.060217	87.471897	-13.272658	0.0
D7	11	-17.384161	84.440003	4.209488	0.0
D8	12	14.779627	78.451950	37.003541	0.0
```

# Module 2: Channel-space analysis


== Data Importation ==
 * Start Brainstorm (Matlab scripts or stand-alone version)
 * Select the menu File > Create new protocol. Name it "'''TutorialNIRS'''" and select the options:
  * "'''No, use individual anatomy'''",
  * "'''No, use one channel file per acquisition run (MEG/EEG)'''". <<BR>>In term of sensor configuration, NIRS is similar to EEG and the placement of optodes may change between subjects. Also, the channel definition will change during data processing, that's why you should always use one channel file per acquisition run, even if the optode placement does not change.

=== Import the anatomy ===
 * Switch to the "anatomy" view of the protocol.
 * Right-click on the TutorialNIRS folder > '''New subject''' > sub-01
  * Leave the default options you set for the protocol
 * Right-click on the subject node > '''Import anatomy folder''':
  * Set the file format: "Freesurfer + volumes atlases"
  * Select the folder: ''' nirstorm_tutorial_2024/derivatives/FreeSurfer/sub-01'''
  * Number of vertices of the cortex surface: 15000 (default value)
  * Answer "yes" when asked to apply the transformation.
 * Set the 3 required fiducial points, indicated below in (x,y,z) MRI coordinates. You can right-click on the MRI viewer > Edit fiducial positions > MRI coordinates, and copy-paste the following coordinates in the corresponding fields. Click [Save] when done.
  * NAS: 131,  213,  117
  * LPA: 51,  116,   80
  * RPA: 208,  117,  86
  * AC: 131,  128,  130
  * PC: 129,  103,  124
  * IH: 133,  135,  176

For more information about importing subject anatomy, consult: https://neuroimage.usc.edu/brainstorm/Tutorials/ImportAnatomy

 * Once the anatomy is imported, make sure that the surface "mid_15002V" is selected (green). If it is not, right-click on it and select "set as default cortex".
 * Resample the head mask to get a uniform mesh on the head. For that, right click on head mask and select remesh, then 10242 vertices

At this point, your database should looks like this:

{{attachment:figure2_database_init.png||width="100%"}}

=== Review the nirs functional data ===
The functional data used in this tutorial was produced by the Brainsight acquisition software and is available in the data subfolder of the nirs sample folder(nirstorm_tutorial_2024/sub-01/nirs). The data were exported according to the BIDS format:

See https://bids-specification.readthedocs.io/en/stable/modality-specific-files/near-infrared-spectroscopy.html for a description of each files.

To import this dataset in Brainstorm:

 * Go to the "functional data" view of the protocol.
 * Right-click on Subject01 > '''Review raw file'''
  * Select file type '''NIRS: SNIRF (.snirf)'''
  * Select file nirstorm_tutorial_2024/sub-01/nirs/sub-01_task-tapping_run-01.snirf
  *

=== Registration ===
In the same way as in the tutorial "[[http://neuroimage.usc.edu/brainstorm/Tutorials/ChannelFile|Channel file / MEG-MRI coregistration]]", the registration between the MRI and the NIRS is first based on three reference points Nasion, Left and Right ears. It can then be refined with either the full head shape of the subject or with manual adjustment.

 * The initial registration is based on the three fiducial points that define the Subject Coordinate System (SCS): nasion, left ear, and right ear. You have marked these three points in the MRI viewer in the [[http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSDataImport#Import_MRI|previous part]].
 * These same three points have also been marked before the acquisition of the NIRS recordings. The person who recorded this subject digitized their positions with a tracking device (here Brainsight). The position of these points are saved in the NIRS datasets (see fiducials.txt).
 * When the NIRS recordings are loaded into the Brainstorm database, they are aligned on the MRI using these fiducial points: the NAS/LPA/RPA points digitized with Brainsight are matched with the ones we placed in the MRI Viewer.

To review this registration:

 * Right-click on NIRS-BRS sensors (97) > Display sensors > '''NIRS (pairs)'''.This will display sources as red balls and detectors as green balls. Source/detector pairings are displayed as blue lines.
 * Right-click on NIRS-BRS sensors (97) > Display sensors > '''NIRS (scalp)'''.This will display sources as red balls and detectors as green balls
 * To check the coregistration, Right-click on NIRS-BRS sensors (97) > MRI registration > check.

For more information about the coregistration, consult "[[http://neuroimage.usc.edu/brainstorm/Tutorials/ChannelFile|Channel file / MEG-MRI coregistration]]"

=== Review of recording ===
Select "sub-01 |- sub-01_task-tapping_run-01 |- Link to raw file -> NIRS -> Display time series". It will open a new figure with superimposed channels.

{{attachment:figure34_signal_review.png||width="100%"}}

If coloring is not visible, right-click on the figure the select "Montage > NIRS Overlay > NIRS Overlay" Indeed, brainstorm uses a dynamical montage, called ''NIRS Overlay,'' to regroup and color-code nirs time-series depending on the wavelength (red: 830nm, green:686nm). The signals for a given pair of sources and detectors are also grouped when using the selection tool. So clicking one curve for one wavelength will also select the other wavelength for the same pair.

To import the events corresponding to your paradigm, consult https://neuroimage.usc.edu/brainstorm/Tutorials/EventMarkers

# Module 3: Source-space analysis


# References


Boas D, Culver J, Stott J, Dunn A. _Three dimensional Monte Carlo code for photon migration through complex heterogeneous media including the adult human head_. Opt Express. 2002 Feb 11;10(3):159-70 [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/19424345)


Boas D.A., Dale A.M., Franceschini M.A. _Diffuse optical imaging of brain activation: approaches to optimizing image sensitivity, resolution, and accuracy_. NeuroImage. 2004. Academic Press. pp. S275-S288
[pubmed](https://www.ncbi.nlm.nih.gov/pubmed/15501097)


Hansen C. and O’Leary DP., _The Use of the L-Curve in the Regularization of Discrete Ill-Posed Problems_. SIAM J. Sci. Comput., 14(6), 1487–1503 [SIAM](https://doi.org/10.1137/0914086)


Arridge SR, _Methods in diffuse optical imaging_. Philos Trans A Math Phys Eng Sci. 2011 Nov 28;369(1955):4558-76  [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/22006906)


Amblard C,, Lapalme E. and Jean-Marc Lina JM, _Biomagnetic source detection by maximum entropy and graphical models_. IEEE Trans Biomed Eng. 2004 Mar;51(3):427-42 [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/15000374) 


Grova, C. and Makni, S. and Flandin, G. and Ciuciu, P. and Gotman, J. and Poline, JB. _Anatomically informed interpolation of fMRI data on the cortical surface_ Neuroimage. 2006 Jul 15;31(4):1475-86. Epub 2006 May 2. [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/16650778)
 

Chowdhury RA, Lina JM, Kobayashi E, Grova C., _MEG source localization of spatially extended generators of epileptic activity: comparing entropic and hierarchical bayesian approaches_. PLoS One. 2013;8(2):e55969. doi: 10.1371/journal.pone.0055969. Epub 2013 Feb 13. [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/23418485)


Machado A, Marcotte O, Lina JM, Kobayashi E, Grova C., _Optimal optode montage on electroencephalography/functional near-infrared spectroscopy caps dedicated to study epileptic discharges_. J Biomed Opt. 2014 Feb;19(2):026010 [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/24525860)


Pellegrino G, Machado A, von Ellenrieder N, Watanabe S, Hall JA, Lina JM, Kobayashi E, Grova C., _Hemodynamic Response to Interictal Epileptiform Discharges Addressed by Personalized EEG-fNIRS Recordings_ Front Neurosci. 2016 Mar 22;10:102. [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/27047325)


Fang Q. and Boas DA., _Monte Carlo simulation of photon migration in 3D turbid media accelerated by graphics processing units_, Opt. Express 17, 20178-20190 (2009) [pubmed](https://www.ncbi.nlm.nih.gov/pubmed/19997242)


[12]: https://neuroimage.usc.edu/brainstorm/Tutorials/Plugins?action=AttachFile&do=get&target=example1.gif
[1]: https://github.com/Nirstorm/nirstorm/wiki/images/brainstorm_cheat_sheet_panels.png
[2]: https://user-images.githubusercontent.com/24530402/194708594-2cc7b5fc-96ec-4e25-ad72-2255173e34fa.png
[3]: https://user-images.githubusercontent.com/24530402/194699580-29d6716b-308f-4e71-8650-f45210908a7b.png
[4]: https://user-images.githubusercontent.com/24530402/194699584-74ddaa56-d0df-49df-8ac0-6c430b170c09.png
[5]: https://user-images.githubusercontent.com/24530402/194699590-6f7bcbaf-e1ab-4f2d-9a02-13a7ee1eb9b5.png
[6]: https://user-images.githubusercontent.com/24530402/194699595-39c5e4ff-2d46-4ee0-ba0a-f983b3c565cd.png
[7]: https://user-images.githubusercontent.com/24530402/194699599-3289e3a0-d3c7-41b4-a20a-338f9afcd0d1.png
[8]: https://user-images.githubusercontent.com/24530402/194699601-2f1b4ee7-09b9-4af4-a70a-cc7d8214e579.png
[9]: https://user-images.githubusercontent.com/24530402/194699607-8a7c093c-722e-4970-a4ad-a62f99d6c791.png
[31]:https://user-images.githubusercontent.com/24530402/194708860-0bffdec8-2399-4546-af2f-e72b21089152.png
[32]:https://user-images.githubusercontent.com/24530402/194707663-d45f7407-107f-4408-aec3-3e74fbb9d1b4.png
[33]:https://user-images.githubusercontent.com/24530402/194700051-7ca0128e-2a2e-4a81-8a8d-d0c0dcb2efc1.png


