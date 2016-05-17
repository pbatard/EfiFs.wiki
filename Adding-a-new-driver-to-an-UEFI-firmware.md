The content of this page describes how you an add a new file system EFI driver, such as the ones produced by efifs, to an existing UEFI firmware image.

For this example, we'll be using the NTFS x64 EFI driver `ntfs_x64.efi` along VMWare's x64 UEFI firmware, which we'll then run with VMWare Player in 64-bit mode on Windows.

# Extracting the VMWare 64-bit UEFI firmware

As detailed in [this blog post](http://pete.akeo.ie/2011/06/extracting-and-using-modified-vmware.html), if you have VMWare Player 64-bit installed, you should first navigate to `C:\Program Files (x86)\VMware\VMware Workstation\x64` and open `vmware-vmx.exe` in [7-zip](http://7-zip.org/).

There, in `.rsrc\1042\BINRES` you will find two 2MB binary resources, the second of which being the X64 UEFI firmware that is of interest to us:

TODO: img1.png

Simply extract this file somewhere as `efi64.rom`.

# Creating the UEFI firmware module

1. Download and extract the [latest `.7z` release of FFS](https://github.com/pbatard/ffs/releases) (which is a convenient archive of the EDK2's `GenSec` and `GenFfs` base tools, repackaged by yours truly).
2. In the directory where you extracted the FFS files, also copy the `ntfs_x64.efi` binary (a version of which can be downloaded [here](http://efi.akeo.ie/downloads/efifs-0.9/x64/)).
  * If you want to issue the commands manually, and after having generated __your own GUID__, you can go with something like:
  ```
GenSec -o pe32.sec ntfs_x64.efi -S EFI_SECTION_PE32
GenSec -o name.sec -S EFI_SECTION_USER_INTERFACE -n "NTFS"
GenSec -o ver.sec -S EFI_SECTION_VERSION -n "1.0"
GenFfs -g "98BD8DFF-C8F9-47E3-8488-8169D61357E5" -o ntfs_x64.ffs -i pe32.sec -i name.sec -i ver.sec -t EFI_FV_FILETYPE_DRIVER
  ```
  * Or, more simply, you can just run the __convenient__ `GenMod` script provided (that will create a new GUID for you if you don't pass one as parameter), with:
  ```
GenMod ntfs_x64.efi
  ```
  Either of these should result in a new `ntfs_x64.ffs` module having been created in your directory. This is a module that you can now import in your UEFI firmware.

# Adding the module to your firmware

