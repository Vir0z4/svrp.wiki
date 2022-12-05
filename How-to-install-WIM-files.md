### Some WIMs cannot be installed, as the Windows partition gets assigned a random letter (except C:) and System Reserved partition gets assigned C:. We are currently researching a solution.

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

* Type `clean`(THIS WILL WIPE ALL DATA ON DISK)

* Type `create partition primary size=500`

* Type `format fs=ntfs quick label="System Reserved"`

* Type `assign letter=S`

* Type `active`

* Type `create partition primary`

* Type `format fs=ntfs quick label="Windows"`

* Type `assign letter=W`

* Type `exit`

## Applying the WIM

* Navigate to the area where you transferred wimlib-imagex with the command `cd (path)` (find partition letter using diskpart)

* To start the installation, execute the command `wimlib-imagex.exe apply (name).wim 1 W:`

Then, to create the boot files, you can use **one** of these methods (try first, then second, then third):

* `W:\Windows\System32\bcdboot.exe W:\Windows /s S:\`

* `bcdboot.exe W:\Windows /s S:\`

* `bootrec.exe /rebuildbcd`, then `bootrec.exe /fixboot`, then `bootrec.exe /fixmbr`

