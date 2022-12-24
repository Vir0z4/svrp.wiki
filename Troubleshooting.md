For support, please join the [Sony MegaServer](https://discord.gg/EdccRK73nC) Discord server and talk to us on the #vaio channel.

## Errors while running SVRP

### Process 1: `Write failed`

This problem happens because the file is in read-only, and SVRP failed to remove the attribute. To fix this issue, right click on the patchable file, go to `Properties`, and uncheck `Read-Only`. Then click on `Apply`.

### Process 1: `Read failed`

This means that the directory or file was not found. **Please check that the path and file contains no spaces** (path example: "C:\patchfiles") (file example: "MOD-WinDVD.mod"), and you entered the correct "first file" (for .sny files), **with file extention** (example: "sony.sny", or "p2.sny").

### Process 2: `The file did not begin with the magic characters that identify a WIM file`

This error usually means that process 1 failed, or you inputted the wrong "first file". Please try again, and check what error you obtain on process 1.

## Errors when installing the WIM (Windows)

### `The subsystem needed to support the image type is not present`

To install x64 WIMs (some older recoveries contain 32-bit Windows, and newer ones, 64-bit), you need the x64 version of wimlib-imagex. Using the x64 version should fix this problem.

### `This version of wimlib-imagex.exe is not compatible with the version of Windows you're running`

If you are currently using wimlib-imagex "windows-i686-bin", which is the 32-bit version, switch to the "windows-x86_64-bin", which is the 64-bit, and vice-versa.

## Errors on first boot (Windows)

**If you can see a BSOD at boot, but can't get a grasp of what it's saying, record a video using your phone, then stop on a frame with the BSOD.**

### BSOD: `Windows did not find any installed, licensed language packs for the system default UI language (0x0000012a)`

This error happens when the WIM doesn't have language packs pre-installed. To fix this issue, you must download and integrate language packs in the WIM.

**For Windows 7:**

* Install and open [Win Toolkit](https://www.majorgeeks.com/files/details/win_toolkit.html).

* Click on `All-In-One Integrator`, and open the WIM SVRP created. Then click on `Select` on the bottom left, and `Select [Sony]`. Then `Continue (No Preset)` on the bottom left.

* Click on `Updates + Languages` tab.

* Download `en-US` (and `language of recovery` if your recovery isn't in English US) language pack from [here](https://archive.org/details/windows-7-mui-all-language-packs-sp0-sp1-x86-x64). Make sure you download the correct language pack (SP0 or SP1, x86 or x64).

* Execute the language pack executable (exe), and shortly after it was opened, you should see a `lp.cab` file in the folder where the language pack executable is located. Select the file, and do `CTRL+C` and `CTRL+V` before it disappears. Do the same for the second language pack if you have downloaded two.

* Rename `lp - Copy.cab` to `lp1.cab` (if you have two language packs, rename the second to `lp2.cab`).

* Go back to Win Toolkit, and click on `Add`, `Add Updates` on the top left.

* Select `lp1.cab` (and `lp2.cab`) and click on open.

* Click on `Start` on the top left. The WIM will be rebuilt with the language packs integrated.

**For Windows Vista:**

This problem has not been observed on Vista yet, and no potential solutions have been found.