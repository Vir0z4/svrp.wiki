### **Batch version is outdated and recommended to advanced users only! Please use the [GUI version](https://github.com/Vir0z4/svrp/wiki/How-to-use-SVRP-(GUI-version)).**

Please only use the batch version for custom extention support (advanced users only).

## Preparations
First, copy all the patchable (.sny and .mod) files from your recovery partition or discs using [this guide](https://github.com/Vir0z4/svrp/wiki/How-to-find-.sny-and-.mod-files). 
If you do not have .sny files (which are the most important), your recovery partition or discs aren't supported yet. If you don't have .mod files, but only .sny files, you can continue.

**Make sure that you copied all the files to a writable folder which path contains no spaces!** (example: "C:\patchfiles")

If you're having any issues when using SVRP, please see the [Troubleshooting](https://github.com/Vir0z4/svrp/wiki/Troubleshooting) page.

## Installing SVRP

Download the [latest release](https://github.com/Vir0z4/svrp/releases/latest) of SVRP. Proceed with the installation.

Make sure you are installing SVRP in a writable directory which complete path does not contain spaces (default: "C:\SVRP").

The program **must be ran from the executable** (SVRP.exe), **not** the batch file (SVRP.bat), as otherwise things will break!

## Using SVRP for .sny files (Windows installation)

* Start the program. Type "1" and press enter. You will then be asked to copy and paste the full path to the folder with patchable files.

* After that, you will be asked to enter the full name of the first patchable file, which usually has the shortest name (example: "sony.sny" or "p2.sny"). You also need to enter the file extension.

* Process 1 will start. This process usually takes around 2-3 seconds. If an error happened during the process, please try again. **If you already ran this process on this file and it was successful, it will always show an error when ran again, however please continue.**

* Press enter to continue with process 2.

* If process 2 succeded without errors, you should now find your WIM file in the input directory (folder with patchable files).

To learn more on how to install the WIM file (Windows), please visit [this page](https://github.com/Vir0z4/svrp/wiki/How-to-install-WIM-files).

## Using SVRP for .mod files (Applications)

Please only extract .mod files after installing Windows.

* Make sure that all the names of .mod files **don't contain spaces**.

* Start the program. Type "2" and press enter. You will then be asked to copy and paste the full path to the folder with patchable files.

* After that, you will be asked to enter the full name of the .mod file to be extracted (example: "MODJ-164418.mod"). You also need to enter the file extension.

* Process 1 will start. This process usually takes around 2-3 seconds. If you already ran this process on this file and it was successful, it will always show an error when ran again, however please continue. Some .mod files will show "Invalid header bytes detected" in this process, please continue anyway.

* Press enter to continue with process 2.

* If process 2 succeded without errors, the extracted .mod should be in the "extract" folder in the input folder (folder with patchable files).

* You are asked if you want to extract another .mod file (in the same folder you inputted), or go back to menu.