### How to enter the bootloader?

1. Turn off your phone
2. Hold down `volume up`
3. Connect the phone to your computer with a micro-usb cable
4. If the white screen for the bootloader comes up, you can release `volume up`

### How to unlock the bootloader?

1. Go there and register: https://hwid5.vmall.com/CAS/portal/userRegister/regbyemail.html
   * It may say 404, but the user is created and you can log in
2. Login and find the "Unlock" button
3. At this input field, fill these:
   * From EMUI 5.0 checked
   * Smartphone
   * Serial number of the phone
   * IMEI number of the primary SIM card
   * Product ID: `*#*#1357946#*#*`
4. Save the generated **&lt;hash&gt;**
5. [Enter the bootloader](#user-content-how-to-enter-the-bootloader)
   * [prerequisite: [install adb and fastboot on computer](PC-Tools#user-content-how-to-use-adb-and-fastboot-on-my-computer)]
6. Make sure the phone is connected to your computer with `fastboot devices`
   * If not, your adb/fastboot installation is flawed, install it again.
7. Run `fastboot oem unlock <hash>` to unlock the bootloader.
8. To ensure you really unlocked it, the two abbreviation (OEM and FRP) in the middle of the screen should be red.
9. You are done.

### How to lock bootloader?
