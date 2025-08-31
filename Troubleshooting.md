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





