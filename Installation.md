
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