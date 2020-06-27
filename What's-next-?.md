This page is a roadmap of future development of NIRSTORM.

# Tutorials
* General tutorial (update existing tutorial in Brainstorm website)
* Write specific tutorial for each model (GLM / forward model / inverse problem / Optimum montage)


# Pre-processing
* ICA / PCA(see https://github.com/Nirstorm/nirstorm/issues/136): Already implemented in brainstorm for EEG/MEG. See how to allow the usage for NIRS. 
* Motion Correction. Examine the different possibility for motion correction (automatic?). Current option relies on semi-automatic motion correction with spline interpolation.  (see https://doi.org/10.1117/1.NPh.5.1.015003 or  10.1016/j.neuroimage.2018.09.025 - https://github.com/frankfishburn/TDDR )


# Inverse problem 
* MNE: perform the inversion in sensor space instead of source space (eg  J=(W^tW)^-1G^t(G(W^tW)^-1G^t + aI)^-1M )
* MNE: use reml to determine hyper-parameter 
* MEM: use wavelet-MEM

# Known issue


# Geeky programming details
* Remove the dependency to Matlab toolbox (eg Curve fitting toolbox in motion correction process) 
* Review the todo in the code ( find . -type f | grep -ri "todo” * )

