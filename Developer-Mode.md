<img src="https://github.com/user-attachments/assets/d0188479-0202-4b78-a5e4-3c55c6b37e7a" width="1200">


# Developer Mode

The **Developer Mode** tab is a hidden section of the Invictus HOTAS Configurator.  
It is intended only for factory use and advanced users.  

⚠️ **Warning:** Misuse of Developer Mode can permanently change calibration data. Most users should never need to access this tab.

---

## 🔓 How to Access
- Hold **Shift + D** while the Configurator is open.  
- A new **Developer** tab will appear in the main window.  

---

## 🏷️ Factory Force Anchors

Force anchors are **baseline calibration values** stored in a protected flash page on the device.  
They represent the **raw axis values (ADC counts)** that correspond to specific physical force levels on the stick.  

- Anchors are **not erased** when firmware is updated.  
- Anchors are **persistent** across all settings changes.  
- Anchors ensure every axis has a **known reference point** for proper force scaling.  
- You can experiment with alternate anchors, but factory-set anchors are always the reference.  

---

## Devices with Factory-Set Anchors
- All Invictus HOTAS devices shipped **after 8/15/2025** include **factory-set force anchors**.  
- These are measured using calibrated equipment and should never be changed unless directed by Invictus support.  

> ⚠️ If you overwrite or lock factory anchors, you cannot restore them without returning the device for service. This is not covered under warranty.

---

## ✋ Anchor Actions
The Developer tab provides three anchor-related actions:

- **Read Anchors** – Displays the current factory anchors stored on the device.  
- **Write Anchors** – Replaces existing anchors with the values you enter in Developer Mode.  
- **Lock Anchors** – Permanently seals the anchors.  
  - Once locked, anchors cannot be modified or unlocked.  
  - ⚠️ Only lock anchors if you are **absolutely certain** they are correct.  
  - Locking should only be performed with accurate, verified measurements.

---

## 🧮 Determining Force Anchor Values
If your device shipped **before 8/15/2025**, anchors may not be present. You can set your own values.

Anchors correspond to raw ADC values measured at specific percentages of maximum stick force:

- **100%** = full rated force  
- **75%** = approximately ¾ force  
- **50%** = approximately ½ force  

Force levels by direction:
- **Roll Left / Right** – 17 lbf  
- **Pitch Down** – 17 lbf  
- **Pitch Up (Digital FLCS, Block 40/42+)** – 25 lbf  
- **Pitch Up (Analog FLCS, Block 30/32-)** – 40 lbf  

---

### Method 1: Using a Force Gauge (Recommended)
1. Attach a calibrated force gauge to the stick just below the trigger.  
2. Apply 50%, 75%, and 100% of the rated force in each direction.  
3. Click **Set Anchor** next to the appropriate box corresponding to axis you are working on.    
4. Once verified, you may choose to **Lock Anchors**.  
   - ⚠️ This is permanent — do not lock until you are certain the anchors are correct.  It only prevents you from changing it wile in developer mode.  You may not want to do this so you can change them later.

---

### Method 2: Estimation (No Gauge Available)
If you don’t have a force gauge:
1. Deflect the stick to what you want to represent as the maximum (100%) force. Click **Set Anchor**.  
2. Estimate halfway and three-quarter deflections for 50% and 75% values.  
  

⚠️ Estimated anchors reduce accuracy. Use only if proper equipment is not available.

---

## ✅ Best Practices
- **Do not modify anchors** on devices shipped after 8/15/2025.  
- Always **Read Anchors** before writing.  
- Never press **Lock Anchors** unless:
  - You have confirmed accurate values with a force gauge, or  
  - You are Invictus staff finalizing calibration.  
- Treat anchors as **permanent factory calibration** for your device.  

---

👉 If you believe your anchors are incorrect, contact [Invictus Cockpit Systems Support](https://invictuscockpits.com) before making any changes.
