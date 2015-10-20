<img src="http://i.imgur.com/UkgBKok.png" alt="BA Logo" height="200" width="200"> 

[**Bibliotheca Anonoma**](https://github.com/bibanon/bibanon/wiki)

[[Libreboot Laptops|Home]]
----------------

**NOTE:** _The Libreboot components of this wiki will be divested and merge upstream into the [Official Libreboot Documentation here.](http://libreboot.org) Please use that from now on. Coreboot components will remain here._

Libreboot laptops are certified by the FSF to protect your freedom. 

They contain no proprietary blobs of any kind, and have the best support for FSF certified GNU/LInux.

### ThinkPads

* [[ThinkPad X60, X60 Tablet|ThinkPad X60]]
* [[ThinkPad T60 (Intel GPU)|ThinkPad T60]]
  * [[Flexview Screens]]
  * [[CPU Buying Guide]]

### Macbooks

* [[Macbook 2,1|Macbook 2 1]]

### Other Tutorials

* [[Customizing Libreboot]]
* [[X60 T60 Hardware Flashing]]
  * [[Hardware Flashing with Raspberry Pi]]
* [[X200 X201 Hardware Flashing]]
  * [[Hardware Flashing with Raspeberry Pi| X200 X201 Hardware Flashing with Raspeberry Pi ]]
* [Installing Trisquel with Full Disk Encryption](http://dev.libreboot.org/docs/howtos/encrypted_trisquel.html)
* [[BIOS Flashchip Identification Method]]
* [[Phoenix BIOS Crisis Recovery]] - (under research) Software method for recovering the factory BIOS,  even if you lost the original dump.

Coreboot Laptops
----------------

Coreboot is an open source, user configurable BIOS. However, it does use a few proprietary blobs here and there.

### ThinkPads

These require hardware flashing. Due to Intel Management Firmware, proprietary blobs are required for newer Intel motherboards to even power up.

* [[ThinkPad T430/X230|ThinkPad X230]]
  * [[xx30 BIOS Whitelist Removal]]
  * [[xx30 BIOS Mod with Old Keyboard]] - Since Libreboot's ROMs each can use a different keyboard layout, would it be possible to modify Coreboot to work with the old xx20 keyboard? Or just mod the official BIOS to do so?
* [[ThinkPad X201|ThinkPad X200]]
* [[ThinkPad X200]]
* [[ThinkPad T60p (ATI GPU)|ThinkPad T60p]]
* [ThinkPad T22](http://www.coreboot.org/data/misc/t22/index.html) - Back when Coreboot was known as "LinuxBIOS", they installed it on a ThinkPad T22 for Richard Stallman.

### Chromebooks

Most Intel Chromebooks come with Coreboot preinstalled. SeaBIOS can optionally be installed to add Windows support. 

Just use [John Lewis's Installation Script for All Models](https://johnlewis.ie/custom-chromebook-firmware/rom-download/) to autoinstall.

* [[Chromebook Coreboot Installation]] - Install Coreboot + SeaBIOS for 2nd gen laptops. Not necessary for 3rd gen.
  * Acer C7 Chromebook
  * [[Toshiba Chromebook 2]] - The only 13-inch model around with an FHD 1920x1080 IPS screen.
  * [Samsung Series 5 550](https://johnlewis.ie/compiling-your-own-coreboot-firmware-for-the-samsung-series-5-550-chromebook/)
  * [Acer C720 Chromebook](http://www.phoronix.com/scan.php?page=article&item=acer_c720_linux&num=1)
  * [ThinkPad X131e Chromebook](http://allhailtothepenguin.blogspot.com/2014/02/installing-bodhi-on-lenovo-thinkpad.html)
  * [Install Typical BIOS](http://support.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x131e/downloads/DS029771)
* [[Chromebook Pixel]]

Build Notes
------------------

* [[Compiling Libreboot with SeaBIOS]]
* [[Compiling GRUB2 for Coreboot]]
* [[Future Website Design]]
* [[Other Custom BIOSes]]
  * [[Dual IDA C2D]]