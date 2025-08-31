# Troubleshooting

This page covers common issues with the **Invictus HOTAS Configurator** and how to fix them.

---

## 🚫 Device Not Detected
- **Check firmware version** -The Invictus HOTAS Configurator software does not work with any firmware version earlier than 2.1.1.  If your device shipped before 8/15/2025 you will need to use the Invictus VFT Configurator available on our website at www.invictuscockpits.com to flash the latest release of the firmware before using this software.
- **Check USB cable** – must be a data-capable cable, not a charge-only cable.  If a cable is labeled Charge and Sync it is probably good to go.
- **Try another port** – use a direct USB port on your PC (avoid hubs).
- **Drivers** – Windows should auto-install HID drivers; no special driver required.


If still not detected:
- Press **Reset** on the board if available.

---

## 🔄 Configurator Intermittently Shows “Disconnected”
- The Configurator polls HID devices continuously.  
- If the connection drops:
  - Try unplugging/replugging the USB cable.
  - Increase **USB Exchange Period** (Advanced Settings → USB period in ms).
  - Avoid other apps that might capture joystick input at the same time.

---

## ⚠️ Firmware Flashing Errors
During firmware updates, you may see these messages:

- **SIZE ERROR**  
  The `.bin` file is too large for the device’s flash memory.  
  → Use the correct firmware release for your board.

- **CRC ERROR**  
  File checksum mismatch.  
  → Re-download the firmware or verify the file isn’t corrupted.

- **ERASE ERROR**  
  Device flash memory could not be erased.  
  → Retry flashing. If persistent, the board may have hardware faults.

- **ERROR (666)**  
  Unknown error condition.  
  → Restart the Configurator and device, then try again.


---

## 🎛️ Calibration Problems
- If axes don’t center correctly:
  - Make sure the **Center** checkbox is selected, and the value in the box next to it is set to **0**.
  - Re-run calibration in **Axes Config** tab.
  - Check **Invert** is set correctly.
  - Add a small **Deadband** if the axis jitters around center.
- If values only update slowly:
  - Lower the **Filter** level or disable filtering.
- If checking the Digital/Analog and force scaling buttons at the top of the Axes Config Tab produces strange results:
  - You do not have Force Anchors set, typically because your device shipped before 8/15/2025.  You can use developer mode to set force anchors.  
  


---


- **Developer Mode tab hidden**:  
  - Press **Shift + D** to toggle Developer Mode.  
  - This adds the Developer tab for factory anchor tools.

---

## 🕹️ Legacy Configurator

If you are using an older Invictus VFT or SSC device with a firmware version earlier than v2.1.1, it is not supported by the Invictus HOTAS Configurator.  To update to a firmware version that can use the Invictus HOTAS Configurator, please take the following steps:
- Download the [Legacy Invictus VFT Configurator Software](https://invictuscockpits.com/pages/invictus-vft-configurator-software) and open it to use it to flash the new firmware.  
- [Download Latest Firmware Release](https://github.com/invictuscockpits/HOTASFirmware/releases/latest).  Specifically, you will need the .bin file.  Make note of where you saved it. (Likely your downloads folder.)
- Navigate to the advanced settings tab of the legacy configurator.  
- Click "Enter Flasher Mode"
  - The device will reset.  When it returns, it should have **Invictus Flasher** as the device name, and the green indicator beneath should show **connected** but without the firmware version. 
    - Click **Flash Firmware** and select the .bin file you downloaded earlier.  The firmware will flash, the device will disconnect, and it will no longer be visible in the legacy software.  
    - Open **Invictus HOTAS Configurator**.  If successful, the device will now appear there.
  - If the device resets, but the device name still reads **Invictus VFT**, part of your firmware is unfortunately corrupted, and it will not allow you to update the firmware.  It will continue to work as delivered, but you will never be able to update the firmware. Rest assured I will make it right.  Your options are as follows:
    - Erase the device and reflash the bootloader and firmware.  It isn't particularly hard to do, but it requires a cheap ST-Link device and some software.  This is the quickest way to get you back up and running.  The procedure and necessary hardware for flashing the firmware can be found in the [Reflashing Firmware](https://github.com/invictuscockpits/HOTASConfigurator/wiki/Reflashing-Firmware-with-ST%E2%80%90Link-and-STM32-Cube-Programmer) section of the wiki. 
    - Send the control board back.  If you are a US resident, I will provide you with a return label and you can ship me the **control board only**.  I will update the board to the latest edition of the firmware and send it back.
    - If you are outside the US, the shipping and tariff costs will likely exceed the cost of just sending you a new board.  Reach out to me on Discord at the Invictus Support email and I will start the process of getting a new board to you with the latest firmware installed.
    - For both US and International customers, you can also send your entire device back and I will install the new firmware, calibrate your device and include persistent force anchors so that you always have hard coded, accurate force values for your device.  I won't charge you for this as a way to make up for my mistake, but you will have to bear the cost of shipping the device both ways.  





