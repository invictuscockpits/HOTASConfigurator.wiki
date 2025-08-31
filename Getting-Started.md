# Getting Started

This page explains the initial setup of your device using the Invictus HOTAS Configurator.  
These dropdowns and buttons define which hardware you’re configuring, how it maps to your simulator, and how settings are read/written.

---

## 🖥️ Board Selection (Gen 1–3, Gen 4)
- This dropdown tells the Configurator which Invictus control board you are using. Click the green information icon to help you determine which you have. 
- **Gen 1–3**:  All of these work the same way, so there is no need to differentiate between them. 
- **Gen 4**: The newest generation of VFT control board uses different pin mapping, a new ADC, and has some additional quality of life improvements.
- This choice automatically populates pin mapping, ADC information, and other important settings.  


---

## ✋ Grip Selection
- Select which grip (joystick handle) is attached to your base.  
- Available grips include:
  - **Invictus Viper**
  - **Thrustmaster® Warthog**
  - **Thrustmaster® Cougar**
  - **Tianhang 26 button**
  - **Tianhang 30 button**
- The selected grip profile loads:
  - The correct **logical button map** (so each button is named correctly in the UI).
  - The correct **shift register configuration** (button count and type).


---

## 🎮 Sim Selection
- Choose which simulator you are setting up for:
  - **DCS World**
  - **Falcon BMS**
  - **MSFS** (and others, if added later)
- Why it matters:
  - Some simulators (like Falcon BMS) only support **one POV hat**.  
    → The Configurator automatically **remaps POV2–POV4** to normal buttons in this case.  
  - Other sims (like DCS and MSFS) keep the original grip-defined POV functions.
- This lets you have **one grip profile** but adapt it automatically to multiple simulators.

---

## 📥 Read Settings from Device
- **Reads the current settings** from the hardware.  
- Populates the Configurator with the values stored on your device.  
- Use this **before making changes**, to ensure you’re editing your actual settings and not just the default configurator values.

⚠️ If you skip reading from the device, you might overwrite calibration settings with defaults.

---

## 📤 Write Settings to Device
- **Sends the settings from the GUI into the device**.  
- Applies all changes you’ve made in the Configurator.  
- Once written, the device will begin using the new settings immediately.  
- Always check that calibration, grip profile, and sim selection are correct **before writing**.

---

## 💾 Config Workflow
A typical safe workflow is:
1. Plug in your device.  
2. **Read from Device**.  
3. Select **Board, Grip, and Sim**.  
4. **Write to Device** to save changes.  

I've really tried to make this as simple as possible.


---

👉 Next: see [Configurator Guide](Configurator-Guide) for detailed breakdowns of each tab (Pins, Buttons, Axes, etc.).
