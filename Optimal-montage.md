# Tutorial: optimal montage computation

Author: ''Thomas Vincent, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada'' (thomas.vincent at concordia dot ca)

Reference article describing the methodology ([pubmed](https://www.ncbi.nlm.nih.gov/pubmed/24525860)):

 Machado A, Marcotte O, Lina JM, Kobayashi E, Grova C., "_Optimal optode montage on electroencephalography/functional near-infrared spectroscopy caps dedicated to study epileptic discharges_". J Biomed Opt. 2014 Feb;19(2):026010.

Collaborators:
 * ''Alexis Machado, Multimodal Functional Imaging Lab., Biomedical Engineering Dpt, McGill University, Montreal, Canada''
 * ''Zhengchen Cai, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada''
 * ''Amanda Spilkin, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada''
 * ''Louis Bherer, Centre de recherche, Institut de Cardiologie de Montréal, Montréal, Canada''
 * ''Jean-Marc Lina, Electrical Engineering Dpt, Ecole de Technologie Supérieure, Montréal, Canada''
 * ''Christophe Grova, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada''

TODO: add illustration on large example + provide computation time
TODO: add details on head scout (include / exclude regions) + precomputed region
      => create a dedicated page on the template and refer to it
TODO: propose heuristic to set nb of optodes wrt scout area
TODO: provide insights on critical parameters relatex to high complexity (weights table)
TODO: add export of coordinate file. Mention that is works well with brainsight neurovigation 

## Introduction
This process is part of the **experimental planning**, taking place before the acquisition, where the experimenter wants to define where to place the optode on the scalp. Usually, a NIRS montage has a limited coverage over the head and hence optodes are placed specifically on top of a predefined target cortical region of interest (ROI). However, due to the non-trivial light propagation across  head tissues as well as the complex cortical topology, the optode placement cannot be optimally based solely on a pure geometrical criterion.
 
Here, the computation of the optimal NIRS montage consists here of finding the set of optode coordinates whose **sensitivity to a predefined region of interest is maximized**.

To achieve this, this process requires:
* an antomical MRI,
* pre-computed fluence data (see),
* a target ROI, either on the cortex or on the scalp.

For ease of configuration, the current tutorial relies on the Colin27 template. Indeed, fluence maps have already been pre-computed for this anatomy so that one can directly run the optimal montage without going through the forward model computation. However, the best results are obtained when using the subject-specific MRI. Still, the current procedure can be straightforwardly transposed to any MRI.   

## Download and installation
 * **Requirements**: You have already followed all the brainstorm introduction tutorials [#1 - #6](http://neuroimage.usc.edu/brainstorm/Tutorials) as well as the [http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping](NIRS finger tapping tutorial), 
 * you have a working copy of Brainstorm installed on your computer. ''' '''
 * the [nirstorm plugin](https://github.com/Nirstorm/nirstorm) has been downloaded and installed. See [this page(https://github.com/Nirstorm/nirstorm#installation) for instructions on installation.
 * Start Brainstorm (Matlab scripts or stand-alone version) ''' '''
 * Select the menu File > Create new protocol. Name it "TutorialNIRS" and select the options:
  * "No, use individual anatomy",
  * "No, use one channel file per acquisition run (MEG/EEG)".
  * Create a new subject, eg "Subject1"
  * Go to the anatomy view, right-click on Subject1 and select "Use template > Colin27_4NIRS"

## ROI definition

For ease of reproducibility, the ROI definition is atlas-based. However, one can define its own ROI but building a [curstom cortical scout](http://neuroimage.usc.edu/brainstorm/Tutorials/Scouts).

  * Open the cortex mesh by double-clicking on it in the anatomical view of subject1
  * Select the scout panel and use the drop-menu to show the Destrieux atlas
  * Select the scout "G_temp_sup-Plan_tempo L". It was chosen because of its small size which makes the computation time reasonable
  * Click on Scout > export to matlab and name it "scout_tmp_OM"
  * Use the drop-down menu to show "User scouts"
  * Click on Scout > Import from matlab and select scout_tmp_OM

![cortical scout](./images/OM_cortical_roi_scout_Destrieux_temp_sup.png)

## Compute the optimal montage

![cortical scout](./images/OM_cortical_roi_temp_sup_result.png)
