# Axes Curves Tab

**Full disclosure, I do not use this tab at all and had ChatGPT write this wiki page.  If it is wrong, report an issue and I will correct it.**  

The **Axes Curves** tab allows you to adjust how raw axis input values are translated into output values seen by Windows and simulators.  
This is where you fine-tune response curves for pitch, roll, throttle, rudder, and sliders.

---

## Overview
- Each axis has an **11-point curve**.  
- Points are spaced evenly across the input range (0–100%).  
- You can drag points up/down to reshape the response.  
- Curves are saved per-axis in the device configuration.

---

## Editing Curves
### How to adjust
1. Move an axis to select it.
2. Use the mouse to drag curve points, or type values directly into the point list.
3. Save to device to apply changes.

### Default curve
- Linear: output matches input (straight 45° line).

### Example shapes
- **Exponential** – shallow near center, steep near edges (useful for sticks: finer aim control).  
- **S-curve** – shallow at both ends, steeper mid-travel (useful for throttles: more control at idle and full power).  
- **Inverted** – flips response if axis is inverted.

---

## Options per Axis
- **Enable/Disable Axis Curve** – toggle whether shaping applies.
- **Reset Curve** – restore to linear default.
- **Output Preview** – live bar shows current axis position with the curve applied.

---

## Interaction with Axes Config
- Calibration values (Min, Center, Max) from the **Axes Config** tab are applied first.  
- The curve reshapes the normalized axis after calibration.  
- Deadband and filtering are also applied before the curve.

⚠️ Important: Always calibrate first in **Axes Config**, then adjust curves.

---

## Use Cases
- **Flight Stick (Pitch/Roll)**:  
  Add exponential curve for smoother control near center.
- **Throttle**:  
  Add an S-curve to give fine control near idle and max while keeping rapid mid-range.
- **Rudder Pedals**:  
  Keep mostly linear, maybe a small deadband curve around center.
- **Trim Wheel / Sliders**:  
  Use linear or slightly softened curve for predictable trim steps.

---

## Tips
- Keep adjustments small. Large jumps between points can cause abrupt output steps.
- Use the live preview to confirm smooth travel.


---

👉 Next: see [Axes Config](Axes-Config) for calibration, filters, and deadband setup before curves.
