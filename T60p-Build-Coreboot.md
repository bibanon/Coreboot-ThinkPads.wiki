Here, we inject the previously dumped VGABIOS into the Libreboot source code (with all proprietary blobs), and build a custom ROM.

We will need to modify the Libreboot build scripts to enable microcode, since [ATI proprietary microcode is required for GPU acceleration.](https://libreplanet.org/wiki/Group:Hardware/Laptops_Comparison#Someone_needs_to_write_a_free_replacement_for_some_parts)

> **Note:** [Coreboot should not execute the VGA BIOS](http://www.coreboot.org/pipermail/coreboot/2011-November/067405.html), the file should only be added. You may need to change the defaults for this.

### Preperation

Download and extract [the Libreboot source code from this site.](http://libreboot.org/docs/release.html) Enter the `libreboot_src` folder.

First, install all dependencies needed for Coreboot.

    sudo ./builddeb

Next, build GRUB and crossgcc with this script:

    sudo ./builddeps

### Configure Coreboot to use VGABIOS and Proprietary Microcode

We will need to modify the Libreboot scripts to use the VGABIOS, and possibly some proprietary microcode.

1. From `libreboot_src` , enter the `resources/libreboot/config/t60` folder. Edit the `config` file.
  * somehow edit that file to choose your VGABIOS (which is probably to be placed in the `libreboot_src` folder). Also edit to enable cpu microcode. You may need to use Coreboot editor to do this.

2. Return to the `libreboot_src` folder. Find this line in the `build` file:

        # move those into coreboot directory:
        mv grub.elf ../coreboot

3. Edit the `./build` script to move the `vgabios.bin` file over to `../coreboot` . 

        # move those into coreboot directory:
        cp -f vgabios.bin ../coreboot

4. Now that all the mods have been made, run `./build`.

        ./build

5. The roms will be created and put in the `libreboot_bin` folder above.

* Source: [Libreboot Documentation - Build Libreboot](http://libreboot.org/docs/index.html#build)