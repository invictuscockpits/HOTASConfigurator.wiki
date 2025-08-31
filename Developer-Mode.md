# Developer Mode

The **Developer Mode** tab is a hidden section of the Invictus HOTAS Configurator.  
It is intended for factory use and advanced users only.  

⚠️ **Warning:** Misuse of Developer Mode can permanently change device calibration data.  
Most users should **never** need to access this tab.  If your device was shipped prior to 8/15/2025, or you purchase a control board separately from your device, you **may** want to set your own force anchors since you did not have them from the factory.  If so, carefully follow these instructions.  If you mess up, we can fix it, but it will likely require you to ship your device back to us at your expense.  This is not covered under any warranty.

---

## 🔓 How to Access
- Hold **Shift + D** while the Configurator is open.  
- A new **Developer** tab will appear in the main window.  

---

## 🏷️ Factory Force Anchors

Force anchors are **baseline calibration values** stored in a special protected flash page on the device.  
They represent the **raw axis values** (ADC counts) that correspond to specific physical force levels on the stick.  

- Anchors are **not** overwritten when you flash firmware.  
- Anchors are **persistent** across updates and settings changes.  
- Anchors ensure every axis has a **known reference point** for proper force scaling.
- You can choose different calibration values to experiment, but the anchors can be used to restore the true force values at any time.  

---

## Devices with Factory Set Force Anchors

- All Invictus HOTAS devices shipped **after 8/15/2025** include **pre-written factory force anchors**.  
- These values are determined with calibrated test equipment at the factory.  
- **You should never modify anchors on shipped devices** unless specifically instructed by Invictus support.  

---

## ✋ Anchor Actions

The Developer tab has three buttons:

- **Read Anchors** – Reads the current factory anchors from the device and displays them.  
- **Write Anchors** – Overwrites the factory anchors with the values currently set in the Developer tab.  
- **Lock Anchors** – **Permanently seals the anchors.**  
  - Once locked, anchors cannot be changed or unlocked.  
  - ⚠️ Only press this if you are **absolutely certain** the values are correct.  
  - Do not lock unless you have verified with accurate measurements.

---

## 🧮 Determining Force Anchor Values

If you have a device that was shipped prior to 8/15/2025, you may want to add force anchors to your device.  Anchors correspond to the **raw axis values** measured at specific percentages of maximum stick force:

- **100%** (full rated lbf)  
- **75%** (approx. ¾ rated lbf)  
- **50%** (approx. ½ rated lbf)  

For each direction:
- **Roll Left / Right** – 17 lbf  
- **Pitch Down** – 17 lbf  
- **Pitch Up [Digital FLCS (Block 40/42 or later)]** – 25 lbf  
- **Pitch Up [Analog FLCS (Block 30/32 or earlier)]** – 40 lbf  

---

### Method 1: Using a Force Gauge (Recommended)
1. Attach a calibrated force gauge to the stick just below the bottom of the trigger.  
2. Apply exactly 50%, 75%, and 100% of the rated force in each direction.  
3. Record the raw axis values shown on the gray bar of the corresponding axis in the Axes Config Tab.  
4. Enter these values into the Developer tab and **Write Anchors**.  
5. Once verified, you may choose to **Lock Anchors**, but again it is permanent and cannot be changed or unlocked, so make sure it works perfectly before doing that.

---

### Method 2: Estimation (No Gauge Available)
If you don’t have a force gauge:
1. Apply force to the stick in each direction that you want to represent the maximum force for that direction.  
   - Record this as the **100% value**.  
2.  Do it again, this time, estimating half and three-quarter force deflections for **50%** and **75% values**.  
   - These do not need to be exact but should reflect a reasonable progression.  
3. The system will interpolate between these points.  

⚠️ Note: Estimated values may reduce accuracy of force scaling. This should only be used if proper equipment is not available.

---

## ✅ Best Practices
- **Do not change anchors** on production devices shipped after 8/15/2025 unless instructed.  
- Always **Read Anchors** before attempting changes.  
- **Never press Lock** unless:
  - You have confirmed accurate values with a force gauge, or  
  - You are Invictus factory staff finalizing calibration.  
- Treat anchors as **permanent factory calibration** for your device.

---

👉 If you believe your anchors are incorrect, contact [Invictus Cockpit Systems support](https://invictuscockpits.com) before making changes.
