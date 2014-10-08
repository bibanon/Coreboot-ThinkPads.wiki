This method hacks up Libreboot's build scripts to create Coreboot images for the ATI T60 instead.

### Method 2: Use Libreboot's GRUB2 as the Payload

> **Warning:** The GRUB2 method is still under construction. We recommend that you use SeaBIOS until this section is ready.

If you would rather use Libreboot's GRUB2 Payload instead, follow these steps. ([[This section|Compiling GRUB2 for Coreboot]] might also be helpful.)

1. Enter the Libreboot source code folder `libreboot_src`, which was previously downloaded.

2. Install the dependencies needed to build GRUB2 and Libreboot with this script (for Debian-based systems):

        ./deps-trisquel

3. Download and patch the latest Libreboot source code from git:

        ./getall 

4. Finally, build everything using this Libreboot script:

        ./buildall

5. Find the GRUB2 Payload `grub.elf` under the `libreboot_src/coreboot` folder.

6. Copy `grub.elf` to the `coreboot/` source code folder _(the one downloaded through Git)_.

7. From the `coreboot/` folder, use this command to visually configure the `.config` file.

        make menuconfig

8. GRUB2 relies on Coreboot to run the VGABIOS. Make sure **Device -> Run VGA Option ROMs** is enabled. Also, disable **Device -> Re-run VGA Option ROMs on S3 resume**.

* Source: [Libreboot Documentation - Building Libreboot](http://libreboot.org/docs/index.html#build_dependencies)