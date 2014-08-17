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
