
# Examples

## Sample data

The data consist of one original subject undergoing a tapping task with an optimal montage over the motor cortex. This single subject has been duplicated 10 times to produce 10 dummy subjects coregistered with the Colin27 template. For each dummy subject, the coregistration was performed manually using the [manual registration](https://neuroimage.usc.edu/brainstorm/Tutorials/ChannelFile#Manual_registration) tool of brainstorm. Although inaccurate, this procedure has the advantage to simulate some spatial uncertainty, as it is the case when dealing with NIRS data for which one does not anatomical data and digitized optode position.

## Minimal example script

This [script](https://github.com/Nirstorm/nirstorm/blob/master/scripts/surface_template_full_group_pipeline_V1.m) provides a minimal working example of the pipeline on a set of 10 dummy subjects. Starting from raw data, it performs some default preprocessings up to cortical projection on the Colin27 template. Then a GLM with precoloring is run for all nodes of the surface to produce subject-level contrast maps. These maps finally enter a group-level GLM with producing mixed effects contrast maps.

Here is a detailed outline of the performed steps:
1. Importation

  Add snapshots here

2. Preprocessings

  Add DB snapshot here

3. Subject-level GLM

  Add DB snapshot + contrast maps

4. Group-level 

  Add DB snapshot + contrast t-maps




