> **Note:** This method is under construction, and still needs to be tested on other hardware than the T60.

## Raspberry Pi (ThinkPad X60/T60 and Macbook 2,1)

The Raspberry Pi (a multipurpose $25 Linux computer) can be used as a BIOS flashing tool, thanks to its GPIO pins and SPI support.

> **Note:** The Raspberry Pi Model A is not supported, since it has no GPIO pins.

### Disassembling the ThinkPad

Follow the [X60 Hardware Maintenance Manual](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42x3550_04.pdf) or [T60 Hardware Maintenance Manual](http://download.lenovo.com/ibmdl/pub/pc/pccbbs/mobiles_pdf/42t7844_04.pdf) to disassemble the laptop, until you can access the BIOS chip.

For photos, follow the [Libreboot T60 Recovery Guide](http://libreboot.org/docs/install/t60_unbrick.html).

* On the X60, the BIOS chip is on the bottom of the motherboard, under a layer of protective black tape.
* On the T60, the BIOS chip is just under the palmrest, but blocked by a magnesium frame (which you will have to remove).

### Pomona Clip Pinout

Diagram of the 26 GPIO Pins of the Raspberry Pi Model B (for the Model B+ with 40 pins, start counting from the right and leave 14 pins):

![](http://i.imgur.com/GjuQaJN.png)
![](http://i.imgur.com/WkNvOUy.png)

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

Make sure the pinouts are correct; otherwise, Flashrom will fail to detect a chip, or it will "detect" a `0x0` chip. Finally, make sure that the Pomona clip makes contact with the metal wires of the chip. It can be a challenge, but keep trying.

### How to supply power to the flashchip

There are two ways to supply power to the chip: plugging in an AC adapter (without turning the laptop on), and using the 8th 3.3v pin.

I have found that the SST chips work best with the 8th pin, while the Macronix chips require an AC Adapter to power up.

**Never connect both the 8th pin and the AC adapter at the same time.**

Your results may vary.

## Reading the Flashchip

First, visually inspect (with a magnifying glass) the type of flashchip on the motherboard. 

Next, download and compile the latest Flashrom source code on the Raspberry Pi.

    sudo apt-get install build-essential pciutils usbutils libpci-dev libusb-dev libftdi-dev zlib1g-dev subversion
    svn co svn://flashrom.org/flashrom/trunk flashrom
    cd flashrom
    make
    sudo modprobe spi_bcm2708
    sudo modprobe spidev

If your chip is an SST, run this command:

    sudo ./flashrom -p linux_spi:dev=/dev/spidev0.0 -r test.rom

If your chip is a Macronix, run this command:

    sudo ./flashrom -c "MX25L1605" -p linux_spi:dev=/dev/spidev0.0 -r test.rom

Next, check the md5sum of the dump:

    md5sum test.rom

Run the `flashrom` command again to make a second dump. Then, check the md5sum of the second dump:

    md5sum test.rom

If the md5sums match after three tries, `flashrom` has managed to read the flashchip precisely (but not always accurately). You may try and flash Libreboot now.

## Flashing Libreboot

> **Note:** replace `/path/to/libreboot.rom` with the location of your chosen ROM, such as `../bin/x60/libreboot_usqwerty.rom`):

If your chip is an SST, run this command: 

    sudo ./flashrom -p linux_spi:dev=/dev/spidev0.0 -w /path/to/libreboot.rom

If your chip is a Macronix, run this command:

    sudo ./flashrom -c "MX25L1605" -p linux_spi:dev=/dev/spidev0.0 -w /path/to/libreboot.rom
    
Once that command outputs the following, the flash has completed successfully. If not, just flash again.

    Reading old flash chip contents... done.
    Erasing and writing flash chip... Erase/write done.
    Verifying flash... VERIFIED.

### Sources

* [Scruss - Simple ADC with the Raspberry Pi](http://scruss.com/blog/2013/02/02/simple-adc-with-the-raspberry-pi/)
* [Flashing coreboot on a T60 with a Raspberry Pi - the_unconventional's blog](https://blogs.fsfe.org/the_unconventional/2015/05/08/flashing-coreboot-on-a-t60-with-a-raspberry-pi/)
* **Pomona SOIC Clip flashing**
  * [Arch Linux Wiki - Installing Arch Linux on Chromebook](https://wiki.archlinux.org/index.php/Chromebook)
  * [Google Drive - Raspberry Pi SOIC Clip connection](https://drive.google.com/folderview?id=0B9f62MH0umbmRTA2Xzd5WHhjWEU&usp=sharing)
  * [rPI with Flashrom and SOIC Clip Powerpoint](http://satxhackers.org/wp/hack-content/uploads/2013/04/rPI_flashrom.pdf)

### Raspberry Pi Pinout Diagrams

MCP |   3008 Pin    |    Pi GPIO Pin #  |   Pi Pin Name
----|---------------|-------------------|-----------------
 16 | `VDD`         |       1           |  `3.3 V`
 15 | `VREF`        |       1           |  `3.3 V`
 14 | `AGND`        |       6           |  `GND`
 13 | `CLK`         |      23           |  `GPIO11 SPI0_SCLK`
 12 | `DOUT`        |      21           |  `GPIO09 SPI0_MISO`
 11 | `DIN`         |      19           |  `GPIO10 SPI0_MOSI`
 10 | `CS`          |      24           |  `GPIO08 CE0`
  9 | `DGND`        |       6           |  `GND`

* Source: [Perl & Raspberry Pi - Raspberry Pi GPIO Pinout](http://raspberrypi.znix.com/hipidocs/topic_gpiopins.htm)

## Raspberry Pi (C720 Chromebook)

The Raspberry Pi (a multipurpose $25 Linux computer) can be used as a BIOS flashing tool, thanks to its GPIO pins and SPI support.

### What you need

* $25 - Raspberry Pi Model B (Rev.2 or higher)
* $10-20 - SOIC-8 Pomona Clip 
  * Usually comes bundled with nice, color-colored *female to female* wires

### Raspberry Pi Pinouts

GPIO Pinouts:

![](http://i.imgur.com/GjuQaJN.png)
![](http://i.imgur.com/WkNvOUy.png)

> *Diagram made by ["Pacman" from Win-Raid Forums*](http://www.win-raid.com/t58f16-Guide-Recover-from-failed-BIOS-flash-using-Raspberry-PI.html)

SOIC Pinouts:

![](http://i.imgur.com/2Z9tveR.png)

### Plugging in the SOIC Clip

We have to connect the Raspberry Pi to the SOIC Clip as shown in the below diagram (using the f-f wires usually included with the Pomona clip).

![SOIC Pinouts for C720 Chromebook](http://i.imgur.com/2Z9tveR.png)

(C720 Only?) The diagram depicts a "bridged" connection. You will need to fashion one with some copper wire:

![Bridged wires](http://i.imgur.com/iDJQu0x.jpg)

Plug in the wires to the clip as shown below:

![Pomona Clip connections](http://i.imgur.com/zQjqQCk.jpg)

Plug in the other end of the wires to the Raspberry Pi as shown below:

![Raspberry Pi connections](http://i.imgur.com/c7CcppU.jpg)

(C720 only?) Plug in the "bridged" wires as shown below:

![Bridged wires connected](http://i.imgur.com/MCvpyDi.jpg)

Finally, put the Pomona SOIC clip on the chip:

![Pomona Clip Connected](http://i.imgur.com/BBZlEgh.jpg)

### Flashrom

[Once it's all set up, flashrom works out of the box.](http://www.flashrom.org/RaspberryPi)

### Sources

* **Pomona SOIC Clip flashing**
  * [Arch Linux Wiki - Installing Arch Linux on Chromebook](https://wiki.archlinux.org/index.php/Chromebook)
  * [Google Drive - Raspberry Pi SOIC Clip connection](https://drive.google.com/folderview?id=0B9f62MH0umbmRTA2Xzd5WHhjWEU&usp=sharing)
  * [rPI with Flashrom and SOIC Clip Powerpoint](http://satxhackers.org/wp/hack-content/uploads/2013/04/rPI_flashrom.pdf)
  * [Tnhh - Unbricking Chromebook with Beaglebone](http://www.tnhh.net/2014/08/25/unbricking-chromebook-with-beaglebone.html) 
* **Use a DIY DIP System to flash an desoldered BIOS chip**
  * [Viktak - How to recover laptop after failed BIOS flash](http://diy.viktak.com/2014/07/how-to-recover-laptop-after-failed-bios.html)
  * [Win-Raid - Recover from Failed BIOS Flashing using Raspberry Pi](http://www.win-raid.com/t58f16-Guide-Recover-from-failed-BIOS-flash-using-Raspberry-PI.html)