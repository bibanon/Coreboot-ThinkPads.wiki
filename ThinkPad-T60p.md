Some ThinkPads were equipped with an ATI GPU for higher graphics performance, especially the SXGA Flexview models and all T60p models. Unfortunately, ThinkPad T60/T60p laptops with an ATI GPU require proprietary VGA blobs (extracted from the stock Lenovo BIOS) for the display to work with Coreboot; thus they are not supported by Libreboot.

You have two options:

* **Replace the ATI Motherboard with an Intel Motherboard.** Not to worry, though; T60 Intel GPU boards go for only $10-30. It's not the easiest replacement, but as long as you follow the steps, everything will be fine.
* **Install Coreboot with proprietary blobs**, using the VGABIOS blob from the Lenovo BIOS.

## Replace ATI Motherboard with Intel Motherboard

If you do not want any proprietary blobs on your T60, you'll just have to replace the motherboard with an Intel board. This is a long process that requires you to completely disassemble the T60. It will not be easy for beginners, but if you've worked with laptops before, it will be ok.

Follow the [Hardware Maintenence Manual](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42t7844_03.pdf) to completely dissassemble your T60.

Lenovo also offers [an online video tutorial](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42t7844_03.pdf) showing exactly how to disassemble and reassemble the ThinkPad T60 safely and carefully.

## Obtain VGABIOS Blob

First, extract the VGABIOS blob from the Lenovo BIOS on your own laptop. The VGABIOS is probably unique to every laptop.

### Back up Official Lenovo BIOS

The Lenovo BIOS must be backed up, to extract the proprietary VGA blobs needed that allow Coreboot to use the ATI GPU.

This BIOS image is **unique to every motherboard**. It will be impossible to restore the Lenovo BIOS once it is lost. Do not use another laptop's BIOS image.

The factory image also comes in handy just in case the Lenovo BIOS needs to be restored.

1. From the `libreboot_bin/` folder, enter the `flashrom/` folder.

        cd flashrom

2. Run all three of these commands to backup the BIOS to `factory.bin` (don't panic, nothing is being installed):

        sudo ./flashrom -p internal -r factory.bin
        sudo ./flashrom_lenovobios_sst -p internal -r factory.bin
        sudo ./flashrom_lenovobios_macronix -p internal -r factory.bin

3. If a `factory.bin` file was created in the `flashrom/` folder, the Lenovo BIOS has been backed up successfully. If not, try the commands again. (If you're still having issues, your BIOS flashchip hasn't been detected)
4. Return to the `libreboot_bin/` folder.

        cd ..

### Extract Proprietary VGA Blob from Lenovo BIOS

* Source: [Coreboot Wiki - VGABIOS Blob Extraction](http://www.coreboot.org/VGA_support#How_to_retrieve_a_good_video_bios)

## Build Coreboot with the Blob

Next, we must inject this VGABIOS into Coreboot (with all proprietary blobs), and build a custom ROM.

## Flash Coreboot

Refer to `Flashing Libreboot on Lenovo ThinkPad BIOSes/Libreboot First Flash`, but use your custom ROM instead of the Libreboot ROMs.