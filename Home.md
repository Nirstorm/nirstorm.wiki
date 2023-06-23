![NIRSTORM - a Brainstorm plugin for fNIRS data analysis.](https://user-images.githubusercontent.com/24530402/98286213-a4b4a600-1f71-11eb-8a76-8eff3f820e3a.png)

Welcome to the nirstorm wiki!

# Installation requirements

## Matlab version

Development is currently done under **matlab versions 2015a and 2017a** so these are more likely to be compatible than other matlab versions. However, we try to support backward compatibility as much as possible. If an error occurs with your installation, please [post the issue](https://github.com/Nirstorm/nirstorm/issues).

## External dependencies

Some processes require external dependencies:
 - [Cplex version >= 12.3](https://ibm.onthehub.com/WebStore/ProductSearchOfferingList.aspx?srch=cplex): for optimal montage
 - [MCXlab](http://mcx.space/wiki/index.cgi?Doc/MCXLAB): for computation of fluences (Cuda GPU is strongly recommended)
 - The matlab **Curve Fitting Toolbox** is required to perform motion correction  
 - The matlab **Signal Processing Toolbox** is required to perform filtering
  

# Training and workshops

 - [Nirstorm workshop 2022](https://github.com/Nirstorm/nirstorm/wiki/Workshop-fNIRS-2022#nirstorm)
 - [Nirstorm mini-course 2020](https://github.com/Nirstorm/nirstorm/wiki/NIRSTORM-Mini-Course-2020-%28PERFORM-Center%29)
 - [Nirstorm workshop during the PERFORM week 2018](https://github.com/Nirstorm/nirstorm/wiki/Workshop-PERFORM-Week-2018)
    
# Tutorials

  - [Optimal montage](https://github.com/Nirstorm/nirstorm/wiki/Optimal-montage) (experiment planning -- optimal sensor arrangement on the scalp)
  - [Channel-space analysis](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping) (data importation, movement correction, MBLL, filtering, window-averaging)
  - [Cortical source reconstruction](https://github.com/Nirstorm/nirstorm/wiki/Cortical-reconstruction-with-MNE-and-MEM)


# How to contribute
  - [Git workflow](https://github.com/Nirstorm/nirstorm/wiki/Git-workflow)
  - [How to write a brainstorm process](http://neuroimage.usc.edu/brainstorm/Tutorials/TutUserProcess)
  - [Development guidelines](https://github.com/Nirstorm/nirstorm/wiki/Development-guidelines) (doc- and test-driven, naming conventions, brainstorm integration...)
  - [Maintaining compatibility depending on matlab versions](https://github.com/Nirstorm/nirstorm/wiki/Support-different-matlab-versions)

# Team

Main developers:
 * Edouard Delaire, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
 * Thomas Vincent, EPIC Center, Montreal Heart Institute, Montreal, Canada
 * Zhengchen Cai, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
 * Robert Stojan, Sportpsychology, Chemnitz University of Technology, Germany
 * Alexis Machado, Multimodal Functional Imaging Lab., Biomedical Engineering Dpt, McGill University, Montreal, Canada
 
Collaborators:
 * Amanda Spilkin, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
 * Jean-Marc Lina, Electrical Engineering Dpt, Ecole de Technologie Supérieure, Montréal, Canada
 * Christophe Grova, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
 * Louis Bherer, EPIC Center, Montreal Heart Institute, Montreal, Canada
