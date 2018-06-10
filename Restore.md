
### How to restore the original ROM?
1. Download the ROM
   * https://mega.nz/#!qbRyCYiI!G-1ctQEUKj_2ksHS-rU-yWiF8YZyiYSllQBSBbHoC78
   * (optional) flashing any ROM: https://forum.xda-developers.com/honor-9/development/tool-flash-official-firmware-recovery-t3769279
2. [Enter the bootloader](Bootloader#user-content-how-to-enter-the-bootloader)
3. Run `fastboot flash system system.img` to upload the ROM on the phone
4. (optional) Run `fastboot flash cust cust.img` (cust partition holds all the manufacturer's custom apps)

### How to update the original ROM with an update.zip file?
* https://logout.hu/bejegyzes/bubus66/huawei_firmware_finder_hasznalata.html

### How to restore original recovery?
1. Download the stock recovery
   * https://drive.google.com/file/d/1dFFjCG2xeg9E08SZFA7jC9y21iX1sJgD/view?usp=drivesdk
2. [Flash it from the bootloader](Recovery#user-content-how-to-install-a-new-recovery) You are done.

### How to lock the bootloader?
0. If the current ROM is not signed, it won't boot up and you're stuck in eRecovery, so the first thing you have to do is make sure it is indeed signed.
1. Run `fastboot oem relock <hash>` to lock the bootloader