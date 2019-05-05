
# Examples

## Sample data

The data consist of one original subject undergoing a tapping task with an optimal montage over the motor cortex. This single subject has been duplicated 10 times to produce 10 dummy subjects coregistered with the Colin27 template. For each dummy subject, the coregistration was performed manually using the [manual registration](https://neuroimage.usc.edu/brainstorm/Tutorials/ChannelFile#Manual_registration) tool of brainstorm. Although inaccurate, this procedure has the advantage to simulate some spatial uncertainty, as it is the case when dealing with NIRS data for which one does not anatomical data and digitized optode position.

## Minimal example script

This [script](https://github.com/Nirstorm/nirstorm/blob/master/scripts/surface_template_full_group_pipeline_V1.m) provides a minimal working example of the pipeline on a set of 10 dummy subjects.


