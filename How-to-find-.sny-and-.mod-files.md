## Preparations

Please mount your recovery partition, insert your recovery discs, or extract ISOs (using 7-Zip or Win-RAR).

## Getting .sny files

**.sny files contain the WIM (Windows installation).**

Sony sometimes hid the files. On some recoveries, you can find them on the root, but on others, they are hidden in the "data" folder.

**In order to find them quickly**, use the "Search" function on explorer simply by typing `.sny` (make sure to check **all** discs!). Then, copy all the files to a **writable folder which path does not contain spaces**.

**Sometimes no .sny files can be found on the first recovery disc**, but can be found on the second, third, or vice versa. If no .sny files can be found, your recovery is not yet supported.

If you do not have .sny files, your recovery partition or discs aren't supported yet.

## Getting .mod files

**.mod files contain applications.**

Sometimes, .mod files are already bundled inside .sny files. So before extracting .mod files, please extract the WIM from .sny files and install Windows. If applications are already installed, there is no need to extract .mod files. Otherwise, you need to extract all .mod files one by one and install them one by one on the Windows installation that originate from the .sny files.

**In order to find .mod files**, use the "Search" function on explorer simply by typing `.mod` (make sure to check **all** discs!). Then, copy all desired files to a **writable folder which path does not contain spaces**.

These files have mostly random names, and cannot be used to identify which app is which .mod file. 