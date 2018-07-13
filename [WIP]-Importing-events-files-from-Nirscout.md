This tutorial illustrates how to imports events from a .evt files that has been created by Nirscout. This operation can be perform in order to extract stimulation events. Please refer to [this tutorial](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping#Extract_stimulation_events) for more details on how to perform pre-processings.    

# Data Setup 

This functionality require your files to be in Nirscout Event format : 
```
sample1  X X X X  
sample2  Y Y Y Y
...
sampleN  Z Z Z Z 
```
The first column indicate when events start ( and stop ). The others columns identify the events.
For example, the two first lines mean that Event1 coded by XXXX starts after sample1 samples and end after sample2 samples. We also know that Event2 coded by YYYY stars after sample2 events.

# How to use it ? 
![](http://i65.tinypic.com/125582g.png)

First you have to select the .evt file that contain your events. Then you have to input a name for each condition.
Keep in mind that you can rename events after giving them a name. 

# Merging Events 

If related events are coded by difference codes in the .evt file, you can merged them by giving them the same name. 