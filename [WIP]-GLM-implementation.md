This page is aimed to describe our specific implementation of the GLM in Nirstorm.

# Specification

This wiki page is aimed at describing the specifications for the implementation of the GLM and associated statistical inference in Nirstorm. 
We would like Nirstorm to be able to compute a configurable, easy-to-use GLM for first (individual) and second (group) level analysis

## First level analysis

Y = XB + e

### Design matrix X

- Define regressors based on events convolved by pre-defined basis functions (canonical HRF, HRF + derivatives...)
- Define regressors based on external measures
- Orthogonalize regressors of non-interest onto the event-based ones. 

### Fit
- Estimate serial (temporal) correlations using pre-whitening models (AR(1), 1/f)  or pre-colouring (Gaussian filter) approaches and estimate effective degrees of freedoms (Satterthwaite approximation [1])
- Estimate the B parameters (ReMl algorithm [2])

![Example of a design matrix](https://image.ibb.co/j34TTn/Design_Matrix_Hr_F.png)

- Be able to define a contrast matrix (general case : for t-test it will be a vector) testing for specific effects of interest.  
We can use the basic input format used in SPM, ie a vector of weights. But it can introduce some error since the user has to do the mapping with the regressors indexes himself.  
A better way could be to rely on semantic expression. Example:  
Let's say we have 4 regressors named reg_name1, reg_name2 ...   
The SPM-like contrast between the 2nd and last column is `0 1 0 -1`.  
Here we would have: `reg_name2 - reg_name4`.
  
- Perform a t-test or F-test according to the contrast matrix.
- Offer the possibility to threshold test values either with a Bonferroni correction or a more sophisticated multiple testing correction approach [3]
- Represent the results either on a 2D representation of the scalp, or as a texture projection on a 3D brain rendering ( using existing Brainstorm feature ) 


## Second level analysis

Including covariates at the group level will be achieved by adding specific regressors to the design (gender, age, metric from neuropsychological assessment...), by using the same mechanism as in the 1st level.

Then the fit can be performed by simple ordinary least-squares (no autocorrelation here). 

Perform one-sample or two-sample (paired or not) t-tests on contrast values obtained at the first level on a group of subjects.


## Interface with SPM
 
_Is this interface with SPM mandatory? Maybe we should review the [recent paper from Ted Huppert](http://www.mdpi.com/1999-4893/11/5/73) who did a lot of work to better statistically ground the GLM analysis for NIRS._

## Version breakdown

### v1 (draft) - Progress : 90%
- rely on band-passed filtered data - DONE
- design matrix specification from the events, convolved with the canonical HRF - DONE
- OLS fit - DONE 
- mapping of estimated beta values on the montage (channel-space) - DONE
- SPM-like contrast vector - DONE
- Bonferroni correction - DONE by brainstorm
- second-level as a simple test on the average - Todo

### v2 (draft) - Progress : DONE
- output of statistics with p-value thresholding mechanism  - DONE by brainstorm

### v3
- flexible design matrix definition with external regressors (use AUX channels, define proper external format if needed)
- orthogonalization mechanism
- AR model + ReMl fit
- F-test contrasts

### v4
- semantic contrast definition DONE
- advanced multiple comparison correction methods Check Brainstorm implementation

### v5
- add cortical projection (before or after GLM, to work out)

## References

[1] Satterthwaite, F. E.,
An Approximate Distribution of Estimates of Variance Components,
Biometrics Bulletin

[2] K.J. Friston, D.E. Glaser, R.N.A. Henson, S. Kiebel, C. Phillips, J. Ashburner,
Classical and Bayesian Inference in Neuroimaging: Applications,
NeuroImage 

[3] W. D. Penny and A. J. Holmes.
Statistical Parametric Mapping: The Analysis of Functional Brain Images
Chapter 12. Random Effects Analysis. Academic Press, 2007



***

# Implementation

## process_nst_compute_glm
This process aimed to determine the weight for the B matrix. Such as Y = XB +e. This process also return the error e that is made when using this model.

Inputs : 
* Hb data
* Basis function ( Hrf, Gamma ...) 
* Trend function ( Constant ) 

Outputs : 
The process creates 3/4 files : 
* (optional) The design matrix 
* B and its covariance covB
* the residual error e = Y - XB 

## process_nst_compute_ttest
Inputs : 
* B and its covariance 
* spm-like contrast vector
Outputs : 
* A pmap of activation

## process_nst_compute_group_stat

This process compute ttest at a groupe level.  This first implementation implement a test on the mean of the B : <img src="https://latex.codecogs.com/svg.latex?\Large&space;\hat{\beta}=\frac{1}{n}%20\sum%20\beta" title="\Large https://latex.codecogs.com/svg.latex?\Large&space;\hat{\beta}=\frac{1}{n}%20\sum%20\beta" /> 

As every B are independent,<img src="https://latex.codecogs.com/svg.latex?\Large&space;\hat{\beta}=\frac{1}{n}%20\sum%20cov(\beta)" title="\Large https://latex.codecogs.com/svg.latex?\Large&space;\hat{\beta}=\frac{1}{n}%20\sum%20cov(\beta)" /> 

Degree of freedom is the mean of the degree of freedom used in subject analysis. 

Inputs : 
Every Subject's B and covB that you want to include in the group analysis.

Output : 
* A pmap of activation


## Data Structure
Our first process works by saving our data into a 'matrixmat' structure but for a better implementation we propose to implement new data structure in order to hold GLM parameters and data. having our own data structure will also let us define our own visualisation process ( eg visualisation of the design matrix, or the B parameters )  

> **TV**

> matrixmat is the way to go for now I think, let's try to not add new data structures.

> Let's just stick to outputs that are using brainstorm objects and not save GLM parameters / data to avoid duplication. That said, we can store any relevant info in the Comment field of the Output.

> The B effects will be visualized as a functional map, the same way we visualize raw NIRS data. 

### design_matrix_mat : 
This structure will hold information about the design matrix  such as : 
* Regressors name 
* Basis function 
* Trend function 
* X : the design matrix

### ChannelStats
Similarly to Huppert's toolbox ( see [ChannelStats](https://bitbucket.org/huppertt/nirs-toolbox/src/default/%2Bnirs/%2Bcore/%40ChannelStats/ChannelStats.m) ), ChannelStats holds subject and group level channel statistics info such as : 

* description  - description of data (e.g. filename)
* variables    - a table containing w/ source, detector, type, cond for each regression coefficient

* beta         - regression coefficients
* covb         - covariance of beta
* dfe          - degrees of freedom

* e            - standard error
* cove         - covariance of the standard error 


* demographics - Dictionary containing demographics info (e.g. demographics('age') returns 28)
* conditions   - (dependent) list of stim conditions

* tstat        - (dependent) t-stats of beta
* p            - (dependent) p-values of beta
* q            - (dependent) q-values of beta (false discovery rate)
