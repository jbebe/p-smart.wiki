### How to enter the recovery?
1. Press `volume up` and `power button` simultaneously
2. Release it when you see the "Booting..." text
3. You are in.

### How to install a new recovery?

1. [Enter the bootloader](Bootloader#user-content-how-to-enter-the-bootloader)
   * [The bootloader must be unlocked](Bootloader#user-content-how-to-unlock-the-bootloader)
   * You must use a stock kernel (this is obvious, all the other roms are pre-rooted)
2. Download the latest TWRP recovery
   * https://drive.google.com/file/d/1U68vtVbVwf4y1EELlOigLS6Wemc0A_P6/view?usp=drivesdk (TWRP 3.2.1-0)
3. Run `fastboot flash recovery_ramdisk <recovery_file>` to replace the current recovery. You are done.