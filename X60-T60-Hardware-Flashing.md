[<img src="http://i.imgur.com/lhMUMu4.jpg" alt="Probably should use a new picture of the Bus Pirate." height="600" width="500">](http://i.imgur.com/lhMUMu4.jpg)

If the motherboard is bricked or has a Supervisor password on it, you must use a hardware flasher to install Coreboot/Libreboot on it. 

## Bus Pirate Configuration

I used a bus pirate clone from here, which uses [the Seeed Studio pinout.](dangerousprototypes.com/docs/Common_Bus_Pirate_cable_pinouts) Your cable colors may differ.

    8765
    ----
    |  |
    ----
    1234

1. CS (white)
2. MISO (black)
3. *not used*
4. GND (brown)
5. MOSI (gray)
6. CLK (purple)
7. *not used*
8. 3.3V (red) - Depends on chip

Make sure the pinouts are correct; otherwise, Bus Pirate will fail to detect a chip, or it will "detect" an `0x0` chip. Finally, make sure that the Pomona clip makes contact with the metal wires of the chip. It can be a challenge, but keep trying.

### How to supply power to the flashchip

There are two ways to supply power to the chip: plugging in an AC adapter (without turning it on), and using the 8th 3.3v pin.

I have found that the SST chips work best with the 8th pin, while the Macronix chips require an AC Adapter to power up. 

Your results may vary.

## Upgrade Bus Pirate to Firmware 6.2 (Linux)

You'll probably want to upgrade the Bus Pirate firmware to [a special beta version](http://dangerousprototypes.com/forum/viewtopic.php?f=40&t=3864&start=15#p41505), which will read/write at 8MHz instead of just 2MHz. Otherwise, the flash could take a very, very long time (almost 20 minutes to complete the process for me...). This guide is designed for Linux.

1. Download and extract the [special beta bootloader](http://dangerousprototypes.com/forum/viewtopic.php?f=40&t=3864&start=15#p41505).

2. Download and extract the [latest Bus Pirate package](http://dangerousprototypes.com/docs/Bus_Pirate#Download) (which contains flashing tools for you to use).

3. Identify whether your Bus Pirate is hardware revision v3 or v4. Most Bus Pirates on the market are v3, since v4 is still experimental.

4. Once you know which one is yours, go into either `BPv3-firmware` or `BPv4-firmware` (extracted from the Bus Pirate Package zip). Copy the `.hex` files extracted from the *special beta version* into this folder.

5. From a Linux terminal, use GNU Screen to make contact with the Bus Pirate console.

        screen /dev/ttyUSB0 115200 8N1

6. Press **Enter**, and a HiZ prompt should appear. Type `$` and press Enter to send the Bus Pirate into Bootloader mode.

        HiZ> $

7. The console will ask `Are you sure?` Type `y` and press **Enter**. Bus Pirate will enter Bootloader Mode.

        Are you sure? y
        BOOTLOADER

8. Once this is done, we need to quit the `screen` session and free up the port for `PirateLoader`. Open up another terminal to check which `screen` sessions are active:

        screen -ls

9. The following output will be displayed. From this, we see that the socket ID is `8803` (yours will differ).

        There is a screen on:
           8803.pts-7.ThinkPad-X60 (09/04/2014 09:42:27 PM)        (Attached)
        1 Socket in /var/run/screen/S-trisquel.


9.  Run the following command to quit that screen session (Replace `8803` with your own socket):

         screen -X -S 8803 quit

9. Navigate the terminal to the `BPv3-firmware` folder, and make `pirate-loader_lnx` executable with `chmod`:

        chmod +x pirate-loader_lnx

9. Now use `PirateLoader` to install the *special beta bootloader*.

        ./pirate-loader_lnx --dev=/dev/ttyUSB0 --hex=bpv3-spifix.hex

* Source: [Flashrom - Bus Pirate](http://flashrom.org/Bus_Pirate)

## Reading the Flashchip with Bus Pirate

First, visually inspect (with a magnifying glass) the type of flashchip on the motherboard. 

Next, download and extract the Libreboot binaries, and enter the `libreboot_bin/flashrom` folder.

    cd libreboot_bin
    cd flashrom

If it is an SST, run this command:

    sudo ./flashrom_lenovobios_sst -p buspirate_spi:dev=/dev/ttyUSB0 -r test.rom

If it is a Macronix, run this command:

    sudo ./flashrom_lenovobios_macronix -c "MX25L1605" -p buspirate_spi:dev=/dev/ttyUSB0 -r test.rom

Next, check the md5sum of the dump:

    md5sum test.rom

Run the `flashrom` command again to make a second dump. Then, check the md5sum of the second dump:

    md5sum test.rom

If the md5sums match after three tries, `flashrom` has managed to read the flashchip precisely (but not always accurately). You may try and flash Libreboot now.

## Flashing Libreboot with Bus Pirate

> **Note:** replace `/path/to/libreboot.rom` with the location of your chosen ROM, such as `../bin/x60/libreboot_usqwerty.rom`):

If your chip is SST, run this command: 

    sudo ./flashrom_lenovobios_sst -p buspirate_spi:dev=/dev/ttyUSB0 -w /path/to/libreboot.rom

If your chip is Macronix, run this command:

    sudo ./flashrom_lenovobios_macronix -c "MX25L1605" -p buspirate_spi:dev=/dev/ttyUSB0 -w /path/to/libreboot.rom
    
Once that command outputs the following, the flash has completed successfully. If not, just flash again.

    Reading old flash chip contents... done.
    Erasing and writing flash chip... Erase/write done.
    Verifying flash... VERIFIED.

## Raspberry Pi

![](http://i.imgur.com/omO7R.jpg)

The $25 Raspberry Pi, a multipurpose Linux computer, would be the perfect BIOS flashing tool, thanks to it's GPIO pins and SPI support.

### Flashrom

[Once it's all set up, flashrom works out of the box.](http://www.flashrom.org/RaspberryPi)

### Sources

* **Pomona SOIC Clip flashing**
  * [rPI with Flashrom and SOIC Clip Powerpoint](http://satxhackers.org/wp/hack-content/uploads/2013/04/rPI_flashrom.pdf)
  * [Tnhh - Unbricking Chromebook with Beaglebone](http://www.tnhh.net/2014/08/25/unbricking-chromebook-with-beaglebone.html) 
* **Use a DIY DIP System to flash an desoldered BIOS chip**
  * [Viktak - How to recover laptop after failed BIOS flash](http://diy.viktak.com/2014/07/how-to-recover-laptop-after-failed-bios.html)
  * [Win-Raid - Recover from Failed BIOS Flashing using Raspberry Pi](http://www.win-raid.com/t58f16-Guide-Recover-from-failed-BIOS-flash-using-Raspberry-PI.html)