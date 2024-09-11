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

A detailed version of the tutorial described in the slides will be available soon. 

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


