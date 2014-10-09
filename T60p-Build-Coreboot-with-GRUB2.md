> **Warning:** The GRUB2 method is still under construction. We recommend that you use SeaBIOS on the ATI T60p until this section is ready.

If want to use a GRUB2 Payload instead of SeaBIOS, follow these steps. ([[This section|Compiling GRUB2 for Coreboot]] might also be helpful.)

### VGABIOS Extraction

Make sure that you've [[extracted the proprietary VGABIOS|T60p Extract VGABIOS]] from your own computer. Each one is unique to the machine.

Don't forget to write down the VGABIOS Vendor and Device ID, you will need to enter it later.

### Download Build Scripts

Grab our latest build scripts for the ATI T60 with git:

    git clone git://github.com/baslqc/t60p_coreboot_src.git
    cd t60p_coreboot_src

### Build GRUB2 and Coreboot

1. Place the `vgabios.bin` file into the `resources/t60p/` directory.

2. Install the dependencies needed to build GRUB2 and Libreboot with this script (for Debian/Ubuntu-based systems):

        ./deps-trisquel

3. Build and clean all dependencies:

        ./cleandeps
        ./builddeps

4. Finally, build coreboot with this script:

        ./build

5. The script will prompt for the VGABIOS Vendor and Device ID. For example, with an ID of (1002,7234):

        Type the VGABIOS Vendor ID (e.g. 1002) and press [ENTER]: 1002
            The Vendor ID entered is '1002'. Press Ctrl-C if this is incorrect.
        Type the VGABIOS Device ID (e.g. 714c) and press [ENTER]: 7234
            The Device ID entered is '7234'.
        The full VGABIOS ID will be (1002,714c). Press Ctrl-C if this is incorrect.

> **Warning:** Please ensure that you use the correct VGABIOS IDs, or else Coreboot will be unable to use the display.

Wait for the build scripts to finish, it can take a few minutes.

### Flashing the ROMs

1. There should be a new directory above `libreboot_src`, called `t60p_coreboot_bin` .

        cd ../t60p_coreboot_bin

2. After you've entered the directory `t60p_coreboot_bin`, [[follow the instructions here|ThinkPad T60#libreboot first flash]] to flash your chosen `coreboot.rom`.

> **Warning:** These Coreboot images are only to for the machine where the VGABIOS came from. You must build a set of images for other ATI T60p machines.

## Sources

GRUB2 relies on Coreboot to run the VGABIOS. Make sure **Device -> Run VGA Option ROMs** is enabled. Also, disable **Device -> Re-run VGA Option ROMs on S3 resume**.

* [Libreboot Documentation - Building Libreboot](http://libreboot.org/docs/index.html#build_dependencies)