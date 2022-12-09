For support, please join the [Sony MegaServer](https://discord.gg/EdccRK73nC) Discord server and talk to us on the #vaio channel.

## Errors while running SVRP

### Process 1: `Write failed`

This problem happens because the file is in read-only. To fix this issue, right click on the patchable file, go to `Properties`, and uncheck `Read-Only`. Then click on `Apply`.

### Process 1: `Read failed`

This means that the directory or file was not found. Please check that the path contains no spaces (example: "C:\patchfiles"), and you entered the correct "first file", with file extention (example: "sony.sny", or "p2.sny").

### Process 2: `The file did not begin with the magic characters that identify a WIM file`

This error usually means that process 1 failed, or you inputted the wrong "first file". Please try again, and check what error you obtain on process 1.

## Errors when installing the WIM (Windows)

### `The subsystem needed to support the image type is not present`

To install x64 WIMs (some older recoveries contain 32-bit Windows, and newer ones, 64-bit), you need the x64 version of wimlib-imagex. Using the x64 version should fix this problem.

## Errors on first boot (Windows)

### BSOD: `Windows did not find any installed, licensed language packs for the system default UI language (0x0000012a)`

This error is currently being investigated.