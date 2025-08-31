
# Axes Settings

The **Axes Settings** tab allows you to calibrate, tune, and customize each axis on your Invictus HOTAS device.  
This page explains every option and what it does.

---

## Axis List
- Up to **8 axes** are supported: X, Y, Z, Rx, Ry, Rz, Slider 1, Slider 2.  
- Each axis has its own settings panel. Only the axes supported by your board and grip are displayed.

---

## Calibration Settings

### **Min / Center / Max**
- **Calib Min** – the lowest raw value the axis should recognize (full left/down travel).  
- **Calib Center** – the neutral rest position.  
- **Calib Max** – the highest raw value the axis should recognize (full right/up travel).  

Typical force levels:
- **Roll (X)**: Min = full roll left (~17 lbf), Max = full roll right (~17 lbf)  
- **Pitch (Y)**: Down = 17 lbf, Up = 25 lbf (digital FLCS) or 40 lbf (analog FLCS)  

⚠️ **Tip:** Use **Start Calibrate → move through full travel → Stop & Save** to auto-fill these values.  
For more precision, you can enter values manually by noting the **Raw Value** (gray bar) at each force level.

---

### **Center Checkbox**
- When checked: lets you define a fixed center point (recommended).  
- Best practice: set **Center = 0** for consistent results.  

This is especially important on the pitch axis, since up and down forces differ.

---

## Output Settings

### **Output Enabled**
- Toggles whether the axis sends data to the PC.  
- Useful if your device has extra axes you don’t want exposed to Windows.

### **Inverted**
- Reverses the output direction.  
- Example: pulling back = positive pitch instead of negative.  
- Normally not needed, since devices ship with axes oriented correctly.

---

## Filters and Deadband

### **Filter**
- Smooths noisy input.  
- Levels: **Off, 1–7** (higher = more smoothing, more lag).  

Note: Strain gauges are very sensitive. Filtering can reduce jitter, but at the expense of responsiveness.  
Use sparingly — deadband is often a better choice.

### **Deadband**
- Ignores small movements around center to eliminate jitter.  
- Recommended starting value: **6–8**.  
- Can be increased further with little impact on flying precision.

### **Dynamic Jitter Control**
- Automatically scales the deadband based on movement speed.  
- Helps stabilize axes near center while retaining smooth response at edges.

---

## Function Settings

### **Function**
- Optional virtual button outputs triggered by axis movement.  
- Options:
  - **None** – no button functions  
  - **Plus** – button press when axis moves positive  
  - **Minus** – button press when axis moves negative  
  - **Equal** – button press when axis is centered  

### **Step Divider**
- Scales the raw input before processing.  
- Default = **50** (recommended).  
- Lower = finer sensitivity; higher = coarser response.  

### **Prescaler**
- Multiplies axis output.  
- Default = **100** (recommended).  

### **Resolution**
- Determines bit-depth of axis reporting.  
- Gen 1–3 boards: **12-bit**  
- Gen 4 boards: **16-bit**  
- Automatically set by board selection. Do not change unless troubleshooting abnormal values.

### **Offset Angle**
- Shifts axis zero point in **15° increments**.  
- Reserved for future use (e.g., simulating the F-16 SSC stick angle). Normally leave at 0.

---

## Source Selection

### **Main Source**
- Selects the hardware input for this axis:
  - None  
  - Encoder  
  - Analog pin (A0–A15, B0–B15, C13–C15)  
  - I²C sensor (Gen 4 boards only)  

> ⚠️ Automatically set by board and grip selection. Do not change.

### **Secondary Source**
- Optional redundancy input.  
- Not used in current devices.

### **I²C Address**
- Only used for I²C sensors on Gen 4 boards.  
- Automatically populated. Do not change.

---

## Axes → Buttons (Axis-Generated Buttons)
- Converts axis movement into virtual button presses.  
- Options for **Button 1, 2, 3**:
  - **Down**, **Up**, **Reset**, **Center**, or **Function Enable**  
- Useful for throttle detents (idle, afterburner) or trim wheels.  

> Example: Set Button 1 = “Idle Detent,” Button 2 = “Afterburner” on a throttle axis.

---

## Axis Curves (Linked Feature)
- Each axis can use an **11-point curve** to reshape output.  
- Editing curves is done in the **Axes Curves** tab.  
- Stored values are visible in Axes Settings but adjusted in the Curves tab.

---

👉 Next: see [Axes Curves](Axes-Curves) for more on shaping response.
