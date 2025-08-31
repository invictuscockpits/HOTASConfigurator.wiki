# Configurator Guide

This page is an overview of the tabs and options in the Invictus HOTAS Configurator.

---

## 🔌 Connection
- When you plug in your Invictus HOTAS device, the Configurator automatically detects it, so long as your firmware version is 2.1 or later.
- The status indicator will show **Connected** (green) and your current firmware version or **Disconnected** (red).  If your firmware is behind it may also show **Incompatible Firmware** (yellow).
- On first connection, you’ll be asked to **save your original configuration**. Keep this safe — it contains your factory calibration data.  It is specific to your device, and cannot be recovered if you lose it.  This isn't as important for devices shipped after 8/15/2025, but anything before that you should absolutely do it. 

---

## 📑 Pin Config (DEVELOPER MODE ONLY)
- Assign functions to each microcontroller pin.  
- Supported boards:
  - **Invictus HOTAS Family of control boards** 
- Pins can be configured for many different functions, however these are preprogrammed from the factory and should never be changed. 
- Choosing your board options from the drop down to the left under the device settings will automatically update the pins to what you need based on your board.


---

## 🎮 Button Config
- Map **physical buttons** to **logical joystick buttons**.
- Supports:
  - Normal buttons
  - POV hats (up to 4 POVs) (Note: BMS Only supports one POV Hat.  The logical buttons to reflect this are remapped by selecting BMS in the drop-down to the left.)
  
- Logical buttons are what Windows / simulators see.  I have automated their selection as much as possible.  You CAN change them, but you probably don't NEED to.

---

## 🎚️ Axes Config
- Configure and calibrate joystick axes.
- Settings include:
  - **Min / Center / Max** calibration values.  These calibration values on the VFT/SSC translate directly to required force values.  The numbers come from the RAW VALUE, or the gray bar on the axis.  If your device shipped after 8/15/2025, these numbers can be populated by stored factory data on your device that cannot normally be deleted. For orders prior to that, if you have lost the original values, you may need to recalibrate to your own personal taste.
  - **Invert axis** - This is not normally necessary as the device ships with the properly oriented axes.
  - **Filter** (smooth noisy inputs)  If you are experiencing a lot of bouncing on the axis, you can increase this number to balance it a bit.  
  - **Deadband** Commonly called a dead zone, this leaves an adjustable range at the center of the axis where it will not respond.  The deadband is carefully designed so that you can increase it to stop jitter at the center without affecting the response of the device. Typically, a value of 6-8 is sufficient to eliminate jitter at the center and hold a steady 0.  But, you can increase it significantly without any noticeable affect on flying if that proves neccessary.
- Each axis can also map to “axes-to-buttons” (turns analog travel into button presses).  This will become important when we release the throttle, so that you can hit the off, idle, and afterburner detents by moving the throttle.  It will require calibration to your specific device.  I will expand on this at release.  

See the WIKI page for the Axis calibration tab for more information about it.  

---

## 📈 Axes Curves
- Define custom response curves for each axis.
- 11-point editable curve (e.g., linear, exponential, S-curve).
- Useful for fine-tuning feel around the stick center or for throttles.

I may deprecate this page as I don't think it is necessary with the current design.  Please give me feedback if you want to keep it.  


---

## ⚙️ Advanced Settings
- Change language (English, Russian, Chinese, German supported).
- Switch between dark and light theme.
- Adjust font size.
- **Check for Updates** (pulls latest release info from GitHub for both the software and the firmware).
- **About Page**: version number, source links, and Invictus website.

---

## 🛠️ Developer Mode
*(Hidden — only for advanced users)*  
- Unlock with **Shift + D**.  
- Adds the **Developer tab**, where you can:
  - Read, write, and lock **Factory Force Anchors** (protected calibration block stored in flash).
  - Test advanced functions that are not normally visible.  
- Displays the application log and button log so you can read debug text and other information that is useful tome, but probably not useful to you. 

**Important:  There is a LOCK FORCE ANCHOR button on this page.  You SHOULD NOT click it! **   This locks your force anchors forever and makes them unchangeable. It cannot be undone and will require a complete erase of the device and reflash of the firmware, which will also cause you to lose your factory set force anchors forever.  
 
- Not required for everyday use, but if you insist, see the developer mode wiki.


