We have two methods; one using official Coreboot source code, and the other using Libreboot source code. Libreboot code is explicitly designed for the platform and has useful extra patches; however, all proprietary code is removed, which might be required to get the ATI GPU running.

## Method 1: Using Coreboot Source Code

In this method, SeaBIOS will be used. SeaBIOS will display perfectly unlike on Libreboot, since it is able to use the proprietary VGABIOS.

### Preparation

1. Install all the packages required to build Coreboot:

        sudo apt-get install libncurses-dev iasl libc6-dev bison flex git

2. Then, clone the Coreboot source code with Git:

        git clone http://review.coreboot.org/p/coreboot
        cd coreboot
        git submodule update --init --checkout

3. Download and extract the [Libreboot source code.](http://libreboot.org/docs/release.html)

4. Obtain the T60 Coreboot `config` file, found under the `resources/libreboot/config/t60` folder.

5. Copy that `config` file to the `coreboot` source code folder (cloned from Git).

6. Rename the `config` file to `.config` . `.config` will become a hidden file.

> **Note:** Libreboot's T60 config file for Coreboot has most options preset, reducing our workload.

7. From the `coreboot` folder, use this command to visually configure the `.config` file.

        make menuconfig

8. Enter the **Payload** menu. Go to the **Add a Payload** submenu and choose SeaBIOS instead of GRUB2.

        Add a payload -->
         [ ] GRUB2
         [*] SeaBIOS

> **Note:** [SeaBIOS automatically detects and runs VGABIOS binaries on it's own.](http://www.coreboot.org/pipermail/coreboot/2011-November/067405.html) If you are not using SeaBIOS as the payload (e.g. GRUB2), enable **Device/Run VGA Option ROMs**, so that Coreboot will run the VGABIOS itself.

9. Enter the **VGABIOS** menu, and enable the following settings. Use the VGA PCI IDs given when you dumped the `vgabios.bin`:

        VGA BIOS  --->
         [*] Add a VGA BIOS image
         (vgabios.bin) VGA BIOS path and filename
         (1002,7145) VGA device PCI IDs

10. Now exit configuration, and run `make crossgcc` to build the Coreboot toolchain. (The Coreboot toolchain is used since many distro toolchains have been modified and are incompatible with Coreboot)

        make crossgcc

11. Run `make` to build coreboot.

        make

12. Finally, we need to patch the compiled `coreboot.rom` so that it does not overwrite the Lenovo BIOS (protected by `bucts 1`). This step is very important! It provides a safety net in case Coreboot does not run the first time.

        cd build; dd if=coreboot.rom of=top64k.bin bs=1 skip=$[$(stat -c %s coreboot.rom) - 0x10000] count=64k; dd if=coreboot.rom bs=1 skip=$[$(stat -c %s coreboot.rom) - 0x20000] count=64k | hexdump; dd if=top64k.bin of=coreboot.rom bs=1 seek=$[$(stat -c %s coreboot.rom) - 0x20000] count=64k conv=notrunc


12. Flash that Coreboot ROM [[by following these instructions.|ThinkPad T60#libreboot first flash]]

* Source: [Coreboot Wiki - VGA Support](http://www.coreboot.org/VGA_support)

## Method 2: Patch Libreboot Source Code 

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