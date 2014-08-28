Some ThinkPads were equipped with an ATI GPU for higher graphics performance, especially the SXGA Flexview models and all T60p models. 

Unfortunately, ThinkPad T60/T60p laptops with an ATI GPU require proprietary VGA blobs (extracted from the stock Lenovo BIOS) for the display to work with Coreboot. No one has reverse-engineered the VGA blob yet, so ATI GPUs are not supported by Libreboot. 

> **Note:** Truthfully, since everything else works, you can still use the computer headlessly through the serial port, using an ssh console. But obviously that sucks.

You have three options:

* **Install Coreboot with proprietary blobs**, using the VGABIOS blob from the Lenovo BIOS.
* **Replace the ATI Motherboard with an Intel Motherboard.** Not to worry, though; T60 Intel GPU boards go for only $10-30. It's not the easiest replacement, but as long as you follow the steps, everything will be fine.
* **Help reverse engineer the proprietary blob and ATI microcode** - This is not as impossible as it sounds, a similar process was done for the Intel GPU of the Libreboot ThinkPads. That said, it does require some advanced skills far beyond that of a layman. 

## Patching and Installing Coreboot

* [[T60p Extract VGABIOS]] - Using Linux, we can try and obtain the VGABIOS straight from memory.
  * [[T60p Extract VGABIOS From Backup]] - Alternatively, we can extract the VGABIOS from a BIOS backup.
* [[T60p Build Coreboot]] - Finally, we inject the VGABIOS into Libreboot source code.

## Replace ATI Motherboard with Intel Motherboard

If you do not want any proprietary blobs on your T60, you'll just have to replace the motherboard with an Intel board. This is a long process that requires you to completely disassemble the T60. It will not be easy for beginners, but if you've worked with laptops before, it will be ok.

Follow the [Hardware Maintenence Manual](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42t7844_03.pdf) to completely dissassemble your T60.

Lenovo also offers [an online video tutorial](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42t7844_03.pdf) showing exactly how to disassemble and reassemble the ThinkPad T60 safely and carefully.

## Build Coreboot with the Blob

Next, we must inject this VGABIOS into Coreboot source code (with all proprietary blobs), and build a custom ROM.

We must use Coreboot instead of Libreboot source code, since [ATI proprietary microcode is required for GPU acceleration.](https://libreplanet.org/wiki/Group:Hardware/Laptops_Comparison#Someone_needs_to_write_a_free_replacement_for_some_parts)

> **Note:** [Coreboot should not execute the VGA BIOS](http://www.coreboot.org/pipermail/coreboot/2011-November/067405.html), the file should only be
added. You may need to change the defaults for this.

## Flash Coreboot

Refer to `Flashing Libreboot on Lenovo ThinkPad BIOSes/Libreboot First Flash`, but use your custom ROM instead of the Libreboot ROMs.