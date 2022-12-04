## Preparations
First, locate all the patchable (.sny) files on your recovery partition or discs using [this guide](https://github.com/Vir0z4/svrp/wiki/How-to-find-.sny-files). These files should have a .sny file extention (if you do not have .sny files, your recovery partition or discs aren't supported yet). Make sure to check every disc for patchable files!

Then, copy all the patchable files from the recovery partition or discs to a writable folder, which complete path does not contain spaces (example: "C:\vaiorecoveryfiles"). The folder must contain only the patchable files.

## Installing SVRP

Download the [latest release](https://github.com/Vir0z4/svrp/releases/latest) of SVRP. Proceed with the installation.

Make sure you are installing SVRP in a writable directory which complete path does not contain spaces (example: "C:\SVRP").

## Using SVRP

Start the program. You will then be asked to copy and paste the full path to the folder with patchable files.

After that, you will be asked to enter the full name of the first patchable file, which usually has the shortest name (example: sony.sny). You also need to enter the file extention.

A UAC (User Account Control) prompt will open, click yes, then the first process will start. This process usually takes around 2-3 seconds. After the process was completed, you are asked to check the first patchable file. If the "date modified" was changed to the current time (time process 1 was ran), it means the process has succeded.

Press enter to continue with process 2.

If process 2 succeded without errors, you should now find your WIM file in the input directory (folder with patchable files).

To learn more on how to install WIM files, please visit this page.