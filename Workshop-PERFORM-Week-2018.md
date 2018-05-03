# Setup

## Matlab

Having a version of matlab at least R2015b is recommended.

The matlab Curve Fitting Toolbox is required to perform motion correction

## Brainstorm

If Brainstorm is already installed, please update to the latest version.

For a new installation, Brainstorm requires a user to be registered in order to download it. This allows their development team to track their usage. You can proceed with the [registration at this page](http://neuroimage.usc.edu/bst/register.php).

Then use the newly created account to download the latest version of brainstorm [here](http://neuroimage.usc.edu/bst/download.php). On this page under "Software", download the archive named like "brainstorm_180501.zip". 

Uncompress this archive to a folder of your choice on your local drive, eg your `Documents` folder. Then run matlab and **change the current directory of matlab to the one where the archive was uncompressed**. This can be done either via the folder selector or by a command like (replace <current user> with your actual user name):
   * **Windows**: `cd C:\Users\<current user>\Documents\`   
   * **Mac OS**: `cd /Users/<current user>/Documents/`
   * **Linux**: `cd /home/<current user>/Documents/`

Once in the correct brainstorm folder, type the command `brainstorm` and agree to the license. 

For the first time it runs, brainstorm asks to specify a database folder. This will be the place where all the data imported by brainstorm will go. Create a folder named `brainstorm_db` in eg your `Documents` folder and specify it as your main brainstorm database. Then, the main brainstorm interface will be displayed. 

Note: you can avoid having to change to the brainstorm directory every time. To do so, while **brainstorm is running**, go to the "Home" tab of matlab then "Set path". There click on "Save" and "Close". Now you're able to run `brainstorm` without changing to the installation directory every time.

**Important for mac users:** If the right-click doesn't work anywhere in the Brainstorm interface and you cannot get to see the popup menus in the database explorer, try to change the configuration of your trackpad in the system preferences and enable left-click.
Alternatively, connect a standard external mouse with two buttons. Some Apple pointing devices do not interact very well with Java/Matlab.

## Nirstorm

Go to the [release page](https://github.com/Nirstorm/nirstorm/releases) of the project and download the latest version.

Uncompress the archive in the folder of your choice, eg your `Documents` folder. Then change the matlab directory to the folder where you uncrompressed the archive, eg `.../Documents/nirstorm-0.4`. Make sure brainstorm is running and run the following command in the matlab prompt:
```
nst_install('copy');
```

This will install all nirstorm processes into brainstorm. 

## CPLEX

Cplex is a set of tools to perform functional optimization. It is used here for optimal montage computation. 

**TODO**

## Tutorials

- Follow the tutorial on [basic NIRS data analysis](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping) in the channel space.
- Follow the tutorial on [optimal montage](https://github.com/Nirstorm/nirstorm/wiki/Optimal-montage).

