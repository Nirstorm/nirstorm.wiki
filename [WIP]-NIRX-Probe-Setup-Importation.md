# Importing probe information from NIRX probe.Info file into Nirstorm

If you are using a NIRX device for data acquisition, you will be not able to import your utilized probe setup into brainstorm automatically by loading the .nirs file. Note that the probe information is not necessarily needed for fNIRS data analysis with nirstorm. However, if you want to visualize your data effectively with brainstorm you will need to import your probe information, respectively. Therefore, we provide a step by step tutorial to guide you through the importation process. 

If you need to convert your data into .nirs first, please follow this link: http://homer-fnirs.org/faq/#nirx2nirs. 

For NIRS measurements, the probe information is stored separately off the .nirs file as you will see in your subject folders. The generated .nirs file contains some default values that do not representate the true source and detector positions and do therefore not fit on the template head models in brainstorm. To import your actual probe information into brainstorm just follow these steps. 

Please note that this guide is only provisional. We will provide a more suitable and easier option to integrate probe setups for NIRX users in due time. 

## Step 1 Load respective files into matlab

Load an exemplary probe.info file of your experiment of one of your subjects into matlab. The probe.info file should be similar for each participant, if you don't changed your channel setup during your study. Otherwise you will need to do these steps for each setup individually. 
Simply open matlab and enter the following lines, while adopting you directory path respectively.

probe = load('C:\Users\Username\Experiments\Example\subject01\subject01_probeInfo.mat');

Similarly load the .nirs file of that subject into matlab while adopting the directory path.

nirs = load('C:\Users\Username\Experiments\Example\subject01\subject01_001.nirs', '-mat');

## Step 2 Get source and detector coordinates, simply run the following commands in matlab

Coords_S = probe.probeInfo.probes.coords_s3 /100;
Coords_D = probe.probeInfo.probes.coords_d3 / 100;

The coordinates are divided by 100 to scale from cm in m, which is supported by brainstorm.

## Step 3 Replace coordinates and create new .nirs file

Now replace the wrong coordinates in the .nirs file by their actual positions. Again, simply run the following commands.

nirs.SD.SrcPos = Coords_S;
nirs.SD.DetPos = Coords_D;

Create a new .nirs file of your subject, where only the coordinates have been replaced. All other files remain similar. Note that some variables that are not integrated are just not needed in brainstorm. Simply run the following command, where 'subject.nirs' should be replaced by your subject file name (e.g. 'subject01').

save('subject.nirs', '-mat', 'nirs.SD', 'nirs.t', 'nirs.d', 'nirs.s', 'nirs.aux')

## Step 4 Load your subject into Brainstorm subject folder and import your data file.

After you have loaded you subject data, you will see a NIRS BRS-channels file. Richt-click on it > Display Sensors > NIRS (pairs). You will see your probe setup nearby the actual template but still a little bit messed up. In this step, you will have to adjust your probe to the head template manually. Right-click on NIRS-BRS channels again > MRI Registration > Edit. 
This Step will need quite a bit of time to adjust your model properly. In the upper pannel you can choose between linear or rotational movements around the x, y, or z axis. If you have sufficiently adjusted the probes to the headmodel you can click on "OK" and save your progress. 

## Step 5 Replace Probe infos for all other subjects

You can do this either with a self written matlab script or organization program of your choise (such as melt), or by doing it manually. This step requires you to manipulate the brainstorm_db folder, which is highly unrecommended. Please make sure that you are aware of that and be attentive of the changes you will make. 
The probe information you want to access is stored here: brainstorm_db > "Name of your created project" > data > "subject name" > raw"subject name" > channel.nirsbrs.mat

Simply copy that file and replace it in every other subject folder. In brainstorm you will now have the appropriate head model for all participants. If you make further changes, brainstorm will ask you, if you want to transfer these changes to all other participants. 

However, as stated above, this process is not recommended and only provisional. Feel free to contact us if needed and ask about the current state of progress.