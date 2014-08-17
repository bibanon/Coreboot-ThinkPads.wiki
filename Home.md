Coreboot is an open source BIOS for Intel PCs. Libreboot is a FSF-certified variant that reverse-engineers or removes all proprietary binary blobs from Coreboot; resulting in a fully open-source machine, from the BIOS down to the operating system.

The few laptops that support Libreboot are the only computers [endorsed by the Free Software Foundation](http://www.fsf.org/news/gluglug-x60-laptop-now-certified-to-respect-your-freedom). Once Libreboot is installed and the original Intel wifi card is replaced, no proprietary software of any kind is utilized on the computer.

---

Coreboot and Libreboot can be notoriously difficult to install. It doesn't help that the official Coreboot guide lacks detailed information about how to patch flashrom to work on the X60/T60, and the official Libreboot documentation can be mindboggling to read. 

This guide is designed to cut through the technical documentation, and create tutorials that teach hobbyists to install Libreboot on their own laptops.

Check the Sidebar for per-device guides.

## Disclaimer

* This guide has tutorials on how to install Coreboot, with proprietary blobs intact (sometimes it's just a necessary evil).
* This guide may mention, and may even show users how to install nonfree software (such as Windows, Mac OS X, Ubuntu, or Debian, *oh noes*).
* It will recommend that users back up their proprietary Lenovo BIOS.
* This guide prefers ready-made binaries from the Libreboot website, rather than fresh source code builds, for safety reasons.

If you take moral issue with this practice, just stick to [the official Libreboot Documentation](http://libreboot.org/docs/). 

Please respect the fact that we take a pragmatic, rather than partisan viewpoint on Free Software. We sure do prefer FLOSS software, but we will use nonfree software when there is no other choice.

If users choose to run proprietary blobs on their system to utilize certain features, let them be free to do what works for them.

## Purchasing Preflashed Libreboot Laptops

Because of the significant danger involved in flashing Libreboot laptops, many users might prefer to purchase a preflashed one.

There's only one seller selling one model at a high price at the moment.

* Gluglug UK
  * [ThinkPad X60](http://shop.gluglug.org.uk/product/ibm-lenovo-thinkpad-x60-coreboot/) ($350-400, 198 Pounds) - Pretty expensive for this sort of laptop, but currently it's the only choice around.
* Proposed Libreboot Laptop Sale Business - The creators of this guide plan to refurbish and sell a few Libreboot laptops, since in America, computer parts can be obtained at a fraction of the price in the UK.
  * ThinkPad X60
  * ThinkPad X60 Tablet
  * ThinkPad T60 Widescreen
  * ThinkPad T60 (Intel) Flexview 4:3 SXGA+
  * Macbook 2,1

## Supported Laptops

A larger list of supported laptops can be found at the [Libreboot website.](http://libreboot.org/)

* ThinkPad X60 Series
* ThinkPad T60/T60p Series with Intel GPU
  * T60 systems with **XGA (1024x768) screens** are NOT supported for some reason. But you'd definitely want to upgrade them to SXGA+, UXGA, or even QXGA Flexview displays anyway. Follow the **T60 Screen Upgrade Guide** for more details.
  * T60 systems with **ATI discrete GPU** are NOT supported by Libreboot, since they require proprietary blobs to display graphics. You could still try and install Coreboot on them, by extracting proprietary VGA code from the Lenovo BIOS. See **T60 ATI GPU Coreboot** for more details.
  * **Widescreen T60 laptops** have never been tested with Libreboot before. We assume that they might work; but who knows, maybe the screens might not display anything just like the XGA models. Install at your own risk.
* MacBook 2,1

Make sure you identify the exact model of the laptop you have! This will be important later.

## Custom Built Coreboot ROMs

Make your own coreboot roms, if you want to customize GRUB, or use SeaBIOS. Be sure to follow this procedure correctly, and test everything frequently; the laptop will be effectively bricked if the Coreboot ROM or the payload doesn't work.

## Flashing Coreboot on T60 Systems with ATI GPU

Unfortunately, ThinkPad T60 laptops with an ATI GPU require proprietary VGA blobs, extracted from the Lenovo BIOS, to function.

If you do not want any proprietary blobs on your T60, you'll just have to replace the motherboard with an Intel board. Not to worry, though; T60 Intel GPU boards go for $10-30.

### Back up Official Lenovo BIOS

The Lenovo BIOS must be backed up, to extract the proprietary VGA blobs needed that allow Coreboot to use the ATI GPU.

This BIOS image is **unique to every motherboard**. It will be impossible to restore the Lenovo BIOS once it is lost. Do not use another laptop's BIOS image.

The factory image also comes in handy just in case the Lenovo BIOS needs to be restored.

1. From the `libreboot_bin/` folder, enter the `flashrom/` folder.

    cd flashrom

2. Run *both* of these commands to backup the BIOS to `factory.bin` (don't panic, nothing is being installed):

    sudo ./flashrom_lenovobios_sst -p internal -r factory.bin
    sudo ./flashrom_lenovobios_macronix -p internal -r factory.bin

3. If a `factory.bin` file was created in the `flashrom/` folder, the Lenovo BIOS has been backed up successfully. If not, try the commands again.
4. Return to the `libreboot_bin/` folder.

    cd ..

### Extract Proprietary VGA Blob from Lenovo BIOS

### Build Coreboot with the Blob

### Flash Libreboot

Refer to `Flashing Libreboot on Lenovo ThinkPad BIOSes/Libreboot First Flash`, but use your custom ROM instead of the Libreboot ROMs.


