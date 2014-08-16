## Libreboot on Apple Macbook 2,1

![](http://dev.libreboot.org/macbook21.jpg)

* **Compatible Parts Numbers:** Apple MacBook2,1 (MA699LL/A, MA701LL/A, MB061LL/A, MA700LL/A, MB063LL/A, MB062LL/A)
  * Source: Libreboot Website

One particularly interesting Libreboot system is an **Apple MacBook 2,1**. It goes for around $100-200 complete on eBay, since it has been completely abandoned by Apple.

It has a very nice 13.3 inch IPS 1280x800 screen, and even a Core 2 Duo processor.

Documentation is sparse, but it's far easier than on Linux.

### Installing Linux

Since Libreboot is designed to use GNU/Linux, we recommend installing it on a Macbook before proceeding.

> **Note:** Later on, Libreboot can be modified to use a SeaBIOS payload if Mac OS X will be retained. See later sections on this topic.

First, at least 15GB of free space for a second partition needs to be freed on the hard drive. Amazingly, the hard drive can be resized while Mac OS X is running.

1. Open the app **Applications/Utilities/Disk Utility**.

2. On the left panel, click the hard drive where Mac OS X is installed to (not the partition under it named "Macintosh HD")

3. On the right panel, click the **Partition** tab.

4. Pull the corner of the **Macintosh HD** partition, under the **Partition Layout** section, until at least 15GBs or more of free space is available.

5. Click the **Apply** button to confirm the new partition scheme.

6. Don't create any new partitions; the Linux installation will create one for you.

---

> **Note:** It's best to burn and install from a LiveCD; due to the Macbook's EFI firmware, it will be very difficult to boot from LiveUSB.

1. Download a Linux LiveCD ISO, preferably Ubuntu, Debian, or Trisquel. 

2. Burn the downloaded ISO image to a CD.

3. Reboot the Macbook, and hold down the Alt/Control key while it boots.

4. The bootloader will detect the GNU/Linux CD as `Windows` (because Apple doesn't think GNU/Linux exists). Press Enter to boot.

5. Install GNU/Linux; make sure the installer uses the free space, and does not overwrite Mac OS X. After installation, eject the CD, and turn off the Macbook.

6. Turn on the Macbook, and hold down the Alt/Control key while it boots.

7. The GNU/Linux installation (on the hard disk) will once again be seen as `Windows`. Press Enter to boot. 

Now to install libreboot, follow #flashrom_macbook21. 

### Installing Flashrom

1. Download the [latest binary release of Libreboot](http://libreboot.org/docs/release.html), and unzip it using this command:

    tar -xvzf ~/Downloads/libreboot-bin.tar.gz

2. Enter the `libreboot-bin` directory.

    cd 

### Flashing Libreboot

Unlike the ThinkPads, the Macbook does not need flashrom to be patched; it works out of the box. 

> **Note:** Flashrom doesn't officially support the Macbook yet, so you'll have to add the parameter `:laptop=force_I_want_a_brick`. The parameter is just a warning against those who force flashrom to run on untested chips.

2. Ensure that flashrom has been installed, and flash Libreboot to:

    sudo flashrom -p internal:laptop=force_I_want_a_brick -w /path/to/libreboot.rom

Wait for flashrom to finish, which can take a while. Watch for the output to end with this message:

    VERIFIED

> **Warning:** If `flashrom` outputs `FAILED`, DO NOT TURN OFF YOUR COMPUTER! Run the flashrom command again. If it still fails, contact the [Flashrom IRC](http://webchat.freenode.net/?channels=flashrom&uio=d4) immediately.

3. Power off the Macbook. Do not restart. To ensure a clean shutdown, run this command:

    sudo halt

Source: [Jason Self's Libreboot Macbook 2,1 - With installation tips](https://identi.ca/jxself/note/ERAr-xP9Sie41Uz3G803jA)

### The Updates that enabled MacBook 2,1

These patches were made by Vladimir Serbinenko and Mono Moosbart.

* [2014-03-2 - MacBook 2,1 port added, no EC or audio support](http://review.coreboot.org/#/c/5321/)
* [2014-03-15 - Fixed EC, now lid and battery indicator works](http://review.coreboot.org/#/c/5323/)
* [2014-05-31 - Fixed audio](http://review.coreboot.org/#/c/5324/)

In general, since the hardware is very similar to the X60, most of the stuff should work. Better yet, the MacBook comes with an Atheros WiFi card by default, so no need to switch it out like on the ThinkPads.

### Sources

* [Jason Self's Libreboot Macbook 2,1 - With installation tips](https://identi.ca/jxself/note/ERAr-xP9Sie41Uz3G803jA)
* [H-Node - Apple MacBook 2,1 Coreboot Description](http://h-node.org/notebooks/view/en/1135/MacBook2-1---Mac-F4208CAA)
