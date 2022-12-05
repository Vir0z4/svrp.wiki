### THIS GUIDE DOES NOT CURRENTLY WORK! It will be fixed today, 05/12/2022.

## Preparations

First, you need a Windows PE environment that you can run on the target machine (Windows ISOs, etc...). 

You then need a copy of [wimlib-imagex](https://wimlib.net) (we recommend the "windows-i686-bin" version for maximum compatibility). Extract the program, then copy it over to the root of your PE environment media, or on another USB drive or media.

Then, copy over the WIM file SVRP created to the wimlib-imagex folder you just transferred to your PE environment media, or on another USB drive or media.

## Initial setup

* First, boot into the PE environment on the target machine, and enter the command prompt (using Shift+F10 or "Repair your computer").

* Type `diskpart`

* Then `list disk`

* Find the number of the disk you want to install the WIM on.

* Then, type `select disk (disk number)`

* Type `list vol`

* Find the letter "Ltr" and number of the partition you wish to install the WIM on.

* Type `select vol (number of partition)`

* Type `format quick` (THIS WILL WIPE ALL DATA ON PARTITION)

* Type `exit`

## Applying the WIM

* Navigate to the area where you transferred wimlib-imagex with the command `cd (path)` (find partition letter using diskpart)

* To start the installation, execute the command `wimlib-imagex.exe apply (name).wim 1 (letter of partition you wish to install the WIM on):\`