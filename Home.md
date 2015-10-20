**NOTE:** _The Libreboot components of this wiki will be divested and merge upstream into the [Official Libreboot Documentation here.](http://libreboot.org) Please use that from now on. Coreboot components will remain here._

[<img src="http://i.imgur.com/P6UxxVE.jpg" height="500" width="580" style="float:left">](http://i.imgur.com/P6UxxVE.jpg)

Coreboot is an open source BIOS for Intel PCs. Libreboot is a FSF-certified variant that reverse-engineers or removes all proprietary binary blobs from Coreboot; resulting in a fully open-source machine, from the BIOS down to the operating system.

The few laptops that support Libreboot are the only computers [endorsed by the Free Software Foundation](http://www.fsf.org/news/gluglug-x60-laptop-now-certified-to-respect-your-freedom). Once Libreboot is installed and the original Intel wifi card is replaced, no proprietary software of any kind is utilized on the computer.

---

This wiki contains information on Libreboot laptops, Coreboot laptops (using proprietary VGABIOS), and Chromebooks as well.

Check the Sidebar for per-device guides.

All content on this wiki, and any future content is hereby released under the [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.

<!--

## Disclaimer

* This guide has tutorials on how to install Coreboot, with proprietary blobs intact.
* This guide may mention, and may even show users how to install nonfree software (such as Windows, Mac OS X, Ubuntu, or Debian, *oh noes*).
* It will recommend that users back up their proprietary Lenovo BIOS.
* This guide prefers ready-made binaries from the Libreboot website, rather than fresh source code builds, for safety reasons.

If you take moral issue with this practice, just stick to [the official Libreboot Documentation](http://libreboot.org/docs/). Please respect the fact that we take a pragmatic, rather than partisan viewpoint on Free Software. We absolutely prefer FLOSS alternatives, but some users resort to nonfree software when there is no other choice.

If users choose to run proprietary blobs on their system to utilize certain features, let them be free to do what works for them. -->

## Purchasing Preflashed Libreboot Laptops

Because of the significant danger involved in flashing Libreboot laptops, many users might prefer to purchase a preflashed one.

* Gluglug UK
  * [ThinkPad X60](http://shop.gluglug.org.uk/product/ibm-lenovo-thinkpad-x60-coreboot/) ($350-400, 198 Pounds) - Pretty expensive for this sort of laptop, but currently it's the only choice around.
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


