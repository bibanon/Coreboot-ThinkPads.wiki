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

     8-pin for X60:
    
    ~~~~ LCD (Front) ~~~~
            8765
            ----
            |  |
            ----
            1234
    ~~~ Palmrest (back) ~~

Pin # | SPI Pin Name | BP (Seeed) | BP (Spkfun) | [Beagleboard Black][1] | [Raspberry Pi][2]
:----:|:------------:|:----------:|:-----------:|:-----------------:|:------:
1     |   CS         | White      | Red         | Pin 17            | 24
2     |   MISO       | Black      | Brown       | Pin 21            | 21
3     | *not used*   | *not used* | *not used*  | *not used*        | *not used*
4     |   GND        | Brown      | Black       | Pin 1             | 25
5     |   MOSI       | Gray       | Orange      | Pin 18            | 19
6     |   CLK        | Purple     | Yellow      | Pin 22            | 23
7     | *not used*   | *not used* | *not used*  | *not used*        | *not used*
8     |   3.3V       | *red*      | White       | [3.3V PSU RED][3] | 17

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

    sudo apt-get install build-essential pciutils usbutils libpci-dev libusb-dev libftdi1 libftdi-dev zlib1g-dev subversion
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


## Raspberry Pi (ThinkPad X200)

Requirements:

An x86, x86_64, or arm7l (for changing the libreboot.rom image mac address)

Raspberry Pi and peripherals

Relevant SOIC clip

6 female - female jumpers

Internet connection

Screw drivers


Follow the [ThinkPad X200: Initial installation guide](http://libreboot.org/docs/install/x200_external.html) to disassemble the laptop, and access the BIOS rom chip.

#x86 refers to commands to be run on the x86 computer, and pi# refers to commands to be run on the pi.


Make folder to work in


    x86# mkdir ~/work


Download Noobs from https://www.raspberrypi.org/downloads/ You should torrent it, and remember to seed.  :)


Download libreboot and verify signature


    x86# curl -# http://mirrors.mit.edu/libreboot/20150208/libreboot_bin.tar.xz -o ~/Downloads/libreboot_bin.tar.xz

    x86# curl -# http://mirrors.mit.edu/libreboot/20150208/libreboot_bin.tar.xz.sig -o ~/Downloads/libreboot_bin.tar.xz.sig

    x86# gpg --keyserver prefered.keyserver.org --recv-keys 0x656F212E

    x86# for signature in $(ls *.sig); do gpg --verify $signature; done


Unpackage noobs and libreboot

    x86# mkdir ~/work/noobs

    x86# unzip ~/Downloads/NOOBS_v1_4_1.zip -d ~/work/noobs/

    x86# cd ~/work && tar -xvf ~/Downloads/tar -xvf ~/Downloads/libreboot_bin.tar.xz

Install Noobs to your fat32 formatted SD card

    x86# cp -R ~/work/noobs/* /path/to/mounted/SDcard/

Set up Noobs

Use Raspbian unless you're a wizard, in which case why do you need a guide?

Enable the following under 'Advanced Options':

SSH server

SPI

I2C

On first boot

    pi# sudo apt-get update && sudo apt-get dist-upgrade && reboot

On second boot

    pi# sudo apt-get update && sudo apt-get install libftdi1 libftdi-dev libusb-dev libpci-dev subversion

Other dependencies that should already be installed with the noobs base install include:

pciutils, zlib, libusb, build-essential

If they are missing then install them.

    pi# svn co svn://flashrom.org/flashrom/trunk ~/flashrom

    pi# cd ~/flashrom

    pi# make

    pi# sudo make install

On x86 box change the libereboot.rom mac address

    x86# cd ~/work/libreboot_bin/

Move your rom of choice to the folder ~/work/libreboot_bin/ E.G I use the 8mb usqwerty rom

    x86# ./ich9macchange XX:XX:XX:XX:XX:XX

    x86# cp bin/x200_8mb/x200_8mb_usqwerty_vesafb.rom ~/work/libreboot_bin/libreboot.rom

Move the libreboot.rom image over to your pi

    x86# scp /home/john/work/libreboot_bin/libreboot.rom pi@your.pi.address:flashrom/

Shutdown your pi, write down your rom chip model, and wire up the clip

    pi# sudo shutdown now -hP

Chip model name

![](http://i.imgur.com/GMbcbqS.jpg)

Pinout. You may want to download the image so you can zoom in on the text.

![](http://i.imgur.com/QkoInwr.jpg)

Spec sheet so you can adjust your pinout for 8 pin 4Mb chips as necessary

![](http://i.imgur.com/IQI0Shj.gif)


Restart your pi, check for errors, and flash the rom

Check that it can be read successfully

    pi# cd flashrom

    pi# ./flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=512 --chip your_chip_name -r romread1.rom

    pi# ./flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=512 --chip your_chip_name -r romread2.rom

    pi# ./flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=512 --chip your_chip_name -r romread3.rom

    pi# sha512sum romread*.rom

If they are identical sha512 hashes then you can generally assume that it's safe to flash your rom.

    pi# ./flashrom -p linux_spi:dev=/dev/spidev0.0,spispeed=512 --chip your_chip_name -w libreboot.rom

It may fail a couple times, but keep at it and when you get the message "Verifying flash... Verified" or "Warning: Chip content is identical to the requested image" then you're done. Shut down your pi, put your box back together, and install a libre OS for great good!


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