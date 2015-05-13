The **ThinkPad X200/X201** Series is a particularly desirable candidate for Coreboot/Libreboot, since they have a 16:10 aspect ratio with an option to install a beautiful 1280x800 IPS screen; just like that of the Flexview T60 systems.

## Possible Libreboot Support

There are rumors that the Roka RK9 (which has the exact same chipset as the X200) can have Intel ME disabled. The Libreboot team is [currently investigating the tantalizing possibility](http://libreboot.org/docs/release.html#noncritical_tasks) of adding a powerful laptop to the Libreboot family.

If it works out, the ThinkPad R400, which uses the same chipset, could also be compatible.

## Installing Coreboot on X200

For now, the ThinkPad X200 works with Coreboot, and requires these proprietary blobs:

* **CPU Microcode** - Intel's proprietary microcode patches for issues with CPUs. Sometimes necessary to prevent CPUs from malfunctioning.
* **VGA Option ROM** (optional) - Only needed for SeaBIOS, after boot most payloads will work without VGABIOS.
* **Intel ME** (Management Engine) - Enterprise laptop management chip. Leave as is.
* **Intel EC** (Embedded Controller) - Leave as is.

Unfortunately, a hardware flasher is required to install Coreboot on the X200 series.

### X200 Hardware Flashing

There are two different flashchips used on the X200: An 8 pin 4MB, and a 16 pin 8MB, located just under the palmrest. Make sure to find out your type before deciding to buy a 8-pin or 16-pin SOIC clip.

You can use either a Bus Pirate or Beagleboard Black (or even Raspberry Pi) to flash. 

#### 16-pin BIOS Chip

For Beagleboard Black, other pinouts coming soon...

    ===  front (display) on your X200 ====
     NC              -       - 21
     1               -       - 17
     NC              -       - NC
     NC              -       - NC
     NC              -       - NC
     NC              -       - NC
     18              -       - 3.3V PSU RED
     22              -       - NC - this is pin 1 on the flash chip
    ===  back (palmrest) on your X200 ===

<!--

Pin # | SPI Pin Name | Bus Pirate (Seeed Color) | Beagleboard Black
:----:|:------------:|:------------------------:|:-----------------:
1     |   CS         | White                    | Pin 17
2     |   MISO       | Black                    | Pin 21
3     | *not used*   | *not used*               | *not used*
4     |   GND        | Brown                    | Pin 1
5     |   MOSI       | Gray                     | Pin 18
6     |   CLK        | Purple                   | Pin 22
7     | *not used*   | *not used*               | *not used*
8     |   3.3V       | *red*                    | 3.3V PSU RED

-->

#### 8-pin BIOS Chip

> **Fun Fact:** _This chip pinout is exactly the same as the X60 and T60._

     8-pin POMONA 5250:
    
    ~~~~ VGA (left) ~~~~
            8765
            ----
            |  |
            ----
            1234
    ~~Hard Drive (right)~

Pin # | SPI Pin Name | Bus Pirate (Seeed Color) | [Beagleboard Black][1] | [Raspberry Pi][2]
:----:|:------------:|:------------------------:|:-----------------:|:------:
1     |   CS         | White                    | Pin 17            | 24
2     |   MISO       | Black                    | Pin 21            | 21
3     | *not used*   | *not used*               | *not used*        | *not used*
4     |   GND        | Brown                    | Pin 1             | 25
5     |   MOSI       | Gray                     | Pin 18            | 19
6     |   CLK        | Purple                   | Pin 22            | 23
7     | *not used*   | *not used*               | *not used*        | *not used*
8     |   3.3V       | *red*                    | [3.3V PSU RED][3] | 17

[1]: http://beagleboard.org/Support/bone101#headers
[2]: https://cloud.githubusercontent.com/assets/9902302/7549735/94ac35ec-f642-11e4-8ee7-b0d3ba94a88c.jpg
[3]: http://libreboot.org/docs/install/bbb_setup.html

* [Coreboot Wiki - ThinkPad X200](http://www.coreboot.org/Board:lenovo/x200)
* [Phoronix - The Lenovo X200 Now Works With Coreboot](http://www.phoronix.com/scan.php?page=news_item&px=MTc2MjE)
* [Anzwix - New Coreboot Mainboard - Lenovo X200](http://anzwix.com/a/Coreboot/Lenovox200NewMainboard)

### Supported Variants

* [ThinkPad X200](http://www.coreboot.org/Board:lenovo/x200)
  * ThinkPad X200s
  * ThinkPad X200 Tablet - Currently the digitizer doesn't work... should probably check the X60 Tablet for compatible code?

### Possible Supported Variants

* [ThinkPad R400](http://www.coreboot.org/pipermail/coreboot/2013-November/076695.html) - Uses DDR2 RAM, which is problematic. Maybe devs have fixed it.
* ThinkPad T400
  * ThinkPad T400s

## Installing Coreboot on X201

* Source: [Coreboot Wki - ThinkPad X201](http://www.coreboot.org/Board:lenovo/x201)

### Supported Variants

* [ThinkPad X201](http://www.coreboot.org/Board:lenovo/x201)
  * ThinkPad X201s
  * ThinkPad X201 Tablet

---

Possible support:

* ThinkPad T410
  * [ThinkPad T410s](http://patchwork.coreboot.org/patch/2798/)

## AFFS (IPS) Screen Mod for X200/X201 (non-tablet)

> **Notice:** We have clarified the replacement process to the best of our ability. However, you, the modifier, bear full responsibility for following the process correctly. 

The ThinkPad X200/X201 laptops are capable of using a very high quality AFFS/IPS BOE-Hydis screen (with CCFL backlight), which has a resolution of 16:10 1280x800. This screen is much brighter, has better viewing angles, and better color reproduction than the typical TN panel.

Many users prefer the normal X200/X201 to the tablet version, since it is lighter, cheaper to get, and uses full voltage CPU, unlike the low-voltage CPUs on the tablets.

### Purchase an AFFS Screen

Try to find a screen *without a glass touchscreen*; the seller will say that in their listing. Otherwise, you'll just have [to carefully slice off the glass with a craft knife](http://forum.thinkpads.com/viewtopic.php?p=566450#p566450) (Be careful, it uses very strong 3M VHB tape).

There are two types of screens: Matte and Glossy. The matte screens have an anti-glare layer, just like the current one on your laptop. The glossy screens don't have that layer and reflect light a little more, just like your smartphone or consumer laptop.

Finally, if the panel was heavily used in the past, the CCFL bulb has probably dimmed considerably. Buy a brand new panel if you want a fresh bulb.

Search for these part numbers on eBay:

* `HV121WX4-120` - BOE-Hydis: Matte, AFFS, CCFL, 1280x800
  * $75+15 (New) - [findusall](http://www.ebay.com/itm/LCD-SCREEN-FOR-12-1-Lenovo-ThinkPad-X200-X200T-X200S-HV121WX4-120-Display-A-/281194731702?pt=US_Laptop_Screens_LCD_Panels&hash=item41788318b6) - This is probably the best deal around, since it is completely new, and has no digitizer/glass touch panel.
  * $60 (New) - [BrandNewLCDs](http://www.ebay.com/itm/LAPTOP-LCD-SCREEN-FOR-BOEHYDIS-HV121WX4-120-12-1-WXGA-42T0568-42T0569-45N6091-/171278793504?pt=US_Laptop_Screens_LCD_Panels&hash=item27e102fb20) - Would be the best deal, but I'm not sure if this one has no digitizer/glass touch panel (asking the seller).
* `HV121WX4-110` - BOE-Hydis: Glossy, AFFS, CCFL, 1280x800
  * $60 (New) - [BrandNewLCDs](http://www.ebay.com/itm/LAPTOP-LCD-SCREEN-FOR-LENOVO-X200-W-O-TOUCHPAD-12-1-WXGA-ONLY-FOR-HV121WX4-110-/181264643247?pt=US_Laptop_Screens_LCD_Panels&hash=item2a3436f4af) - This is the second best deal; it's new, and has no digitizer/glass touch panel.
* `HV121WX4-100` - BOE-Hydis: Glossy, AFFS, CCFL, 1280x800
* `LTN121AP02-001` - Samsung: Matte, PVA, CCFL, 1280x800
  * PVA Screens have [far higher contrast than AFFS and same great colors](http://forum.thinkpads.com/viewtopic.php?p=596430), but the viewing angles are a little worse (still way better than the default TN panel). Also, this screen is cheaper and more common. It just depends on what you prefer.

### Check Model Type

Unfortunately, any X200/X201 that comes with an LED screen must replace their cable and inverter with a CCFL-compatible version to work with AFFS screens (since the X200 Tablet LED screens are not compatible). 

In general, most X200 systems have CCFL (though there are exceptions), and all X201 systems have LED.

To see which version you have, check the bottom of the ThinkPad. 

* If your ThinkPad has a warning label that states `and a lamp that contains mercury`, you have a CCFL version. Just plug the new screen in and go.
* If your ThinkPad does not have such a warning label, you have an LED version. Make sure to buy a CCFL cable and inverter to replace your current LED cable and inverter.

### Replacing the Cable and Inverter (LED versions only)

> **Note:** If your X200/X201 came with a CCFL screen, skip this step.

Find these part numbers on eBay, and purchase them:

* `44C9909` - CCFL LVDS cable with bluetooth and camera connections
* `42W8009` or `42W8010` - Inverter

(see HMM for instructions on replacing inverter and cable...)

### Replacing the screen

(check HMM)

### Gallery

* [yak's X200 AFFS -120 Mod](https://plus.google.com/photos/117436154327433424940/albums/5473327422531672289?banner=pwa)

### Sources

* [ThinkPad Forums - Matte AFFS Panel on X200](http://forum.thinkpads.com/viewtopic.php?f=2&t=84941)
* [ThinkPad Forums - Parts for X200 AFFS Mod](http://forum.thinkpads.com/viewtopic.php?p=660662#p660662)
* [ThinkWiki.de - X200 Displayumbau](http://thinkwiki.de/X200_Displayumbau)

## X200s AFFS Mod

The X200s/X201s models with 1440x900 WXGA+ screens are [too thin to use the thicker AFFS screen.](http://forum.thinkpads.com/viewtopic.php?p=618928#p618928) You will have to replace the entire lid with one from a regular X200/X201 to use this screen.

## X200/X201 Tablet AFFS/IPS Screens

All X200/X201 Tablet laptops come with an AFFS/IPS screen by default. However, the X200/X201 Tablet is capable of using LED backlit AFFS screens, which are superior since the CCFL bulbs will go dim with time.

### AFFS LED Screen Upgrade

First, buy one of the LED screens below from eBay (make sure the digitizer/touch panel is attached):

* [TabletPCReview - The Definitive X200 Tablet LCD Panel Resource](http://forum.tabletpcreview.com/lenovo-ibm/31644-definitive-x200-tablet-lcd-panel-resource.html)

Then, replace the CCFL cable and inverter with the LED versions:

* need parts number

## X200 Series Motherboard Upgrade to X201 Series

The ThinkPad X201 motherboard is a drop in replacement for the X200 motherboard; even if you did the AFFS mod. The X201 board offers these improvements:

* **Core i3/i5/i7** - 1st generation - Far more powerful, and more power efficient than Core 2 Duo.
* **Touchpad Support** - The X201 palmrest contains a multitouch touchpad.

---

You will need to replace the X200 palmrest with an X201 palmrest; which includes a touchpad.

[Lenovo Hardware Maintenance Manual - X200/X200s and X201/X201s](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/x200_x200s_x200si_x201_x201i_x201s_hmm_en_43y6632_10.pdf)

* Source: [ThinkPad Forums - Another successful X200->X201 Transformation](http://forum.thinkpads.com/viewtopic.php?f=43&t=104597)