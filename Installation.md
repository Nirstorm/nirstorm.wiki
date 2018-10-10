
The following provide instructions for installing from a stable release downloaded from the [project release page](https://github.com/Nirstorm/nirstorm/releases).

To synchronize with the bleeding-edge (and possibly unstable) version using git, see the wiki page [Git workflow](https://github.com/Nirstorm/nirstorm/wiki/Git-workflow). 

# Installation

[Brainstorm](http://neuroimage.usc.edu/brainstorm/) must be installed prior to installing nirstorm. 

In the source nirstorm folder (either uncompressed from the release archive or synchronized using git), the script `nst_install.m` takes care of copying or linking processes and functions into the brainstorm user folder.

Parts of the nirstorm plugin may already be shipped with the lastest brainstorm version and are available in the process selection menu in the "NIRS" submenu (modified bear lambert law and bad channel tagging).
The current installation will override them.

Run brainstorm before installing nirstorm.
All commands indicated below must be run in the nirstorm folder where the archive was uncrompressed.

### Copy installation (windows, linux)

To copy all processes and functions into the brainstorm user folder, run under matlab:
```matlab
>> nst_install('copy');
```
When updates are downloaded, this installation command must be run again for changes to take effect.

### Linked installation (linux only)

To create symbolic links of all processes and functions into the brainstorm user folder, run under matlab:
```matlab
>> nst_install('link');
```
When updates are downloaded, this installation command has to be run again only if there are new files.




# Troubleshooting

## Clean bad installation

Due to a bug in the installation on windows, there were some errors in the uninstallation scripts that were generated in the brainstorm user folder.

While running `nst_install('copy')`, if you had some warnings like:
```
Warning: Escaped character '\U' is not valid. See 'doc sprintf' for supported special characters.
In install_package>execute_file_operations (line 247)
In install_package (line 77)
In nst_install (line 70)
```
or errors like:
```
Error: File: uninstall_brainentropy.m Line: 2 Column: 6
Character vector is not terminated properly.
```
then make sure to clean your brainstom user folder (should something like C:\Users\MyUser\brainstorm), by removing the following files:

    uninstall_brainentropy.m
    process/uninstall_nirstorm.m

Then you can run `nst_install('copy')` again. It should warn you about already existing files and show you where they will be backuped in your brainstom home folder. Finally, you can check these files and see if you want to clean them.