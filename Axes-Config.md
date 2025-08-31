# Axes Config Tab

The **Axes Config** tab allows you to calibrate, tune, and customize each axis on your Invictus HOTAS device.  
This page documents every option available and explains what it does.

---

## Axis List
- Up to **8 axes** are supported (X, Y, Z, Rx, Ry, Rz, Slider 1, Slider 2).
- Each axis has its own configuration panel. By default, only the axes needed for your device are displayed.

---

## Calibration Settings
### **Min / Center / Max**
- **Calib Min** – the lowest raw value the axis can produce.  
  Set this while holding the control at its minimum physical deflection.  
- **Calib Center** – the “neutral” position.  
  Used to ensure the axis recenters correctly even if sensors have offsets.
- **Calib Max** – the highest raw value the axis can produce.  
  Set this while holding the control at its maximum physical deflection.

Maximum and minimum are somewhat confusing here, but I haven't found a way to better describe it.  Let's consider the X axis (roll) for a SSC device.  The minimum number represents full roll left, and the maximum represents full roll right.  Generally, your device shipped with those numbers reflecting 17lbf (lbf is pounds-force, the unit of measure for the amount of force applied to the device).  You can easily change it to whatever you want it to be.  You can do it by feel, or with using your own force gauge. To set the minimum, pull the joystick to the left using as much force as you want to represent full roll left.  Note the RAW value (GRAY AXIS BAR) reading when you reach that force, and enter it into the minimum box. Do the same for the right side, but enter the value in the maximum box. Once you press Write to Device, you have stored the values, and the device will respond the way you want it to.  

⚠️ Tip: Use **Start Calibrate** → move the control through its full range → **Stop & Save** to auto-fill these values.

---

### **Center Checkbox**
- If **enabled**: the axis has a fixed center position, and you can adjust the `Calib Center` manually.  
- If **disabled**: the center is calculated automatically from Min and Max.

I highly recommend checking this box and setting center as **0** in the box next to it.  This is especially important in the pitch axis as the force values are different.  Pitch down is 17lbf and pitch up is 25lbf (digital) or 40lbf (analog).

---

## Output Settings
### **Output Enabled**
- Toggles whether this axis sends data to the PC.
- Useful if a grip has extra unused axes you don’t want Windows to see.

There is no real reason for you to use this setting, but I left it just in case.  I may hide it in future releases to avoid confusion.

### **Inverted**
- Flips the direction of axis output.  
  Example: pull stick back = positive pitch instead of negative.

  - This tool is not really useful for our application, but I left it in in case you decide to fix something yourself and accidentally invert the axis.
---

## Filters and Deadband
### **Filter**
- Smooths noisy input readings.  
- Options: Off, Level 1–7 (higher levels = stronger smoothing, more lag).  
- Use this if your axis jitters slightly around center.

Strain gauges are extremely sensitive and are going to jitter a little.  This can filter it out to some degree, but at the expense of causing lag.  Deadband is a better option for eliminating jitter at center.

### **Deadband**
- Ignores small movements around the center position.  

This can effectively eliminate jitter at center. I recommend setting it at somewhere between 6-8 as a good starting point, but you can increase it significantly if you need to in order to stop jitter at center.  It is unlikely you will increase it high enough to cause a noticeable affect on flying.  
- **Dynamic Jitter Control**: automatically scales the deadband relative to movement speed, allowing precise control near center while still suppressing noise.  This is a useful feature in keeping values more stable, but you can take it or leave it.  It does not have much effect on performance.

---

## Function Settings
### **Function**
- Defines a secondary function applied to the axis.  
- Options:
  - **None** – raw axis output only.
  - **Plus** – generates a virtual button when axis moves positive.
  - **Minus** – generates a virtual button when axis moves negative.
  - **Equal** – special case, triggers a button when axis is centered.

This has no use in current applications.  I should probably deprecate it.

### **Step Divider**
- Scales the raw ADC input down before processing.  
- Used with high-resolution sensors to match usable range.
- The default value of 50 is pretty good here.  You can bump it up as high as 255, but anything over 105 starts having noticeably negative effects.  

### **Prescaler**
- Applies a scaling factor to axis output.  
- Allows adjusting response speed or sensitivity.

Stick with the default value of 100 here. 

### **Resolution**
- This relates to the number of bits the analog to digital converter on the board uses.  Gen 1-3 boards use 12 bit, Gen 4 boards use 16 bit.  
- This is set by choosing a correct board on left of the screen.  You should not change it.  If you are having crazy responses on your axes, though, you can check here and make sure you didn't inadvertently change it. 

### **Offset Angle**
- Adds an offset (in 15° steps) to the axis’ zero point.  
- Useful if sensor installation is rotated physically.
You really shouldn't use this right now.  I eventually want to use it to introduce the option to apply the rotational offset present in the F-16 SSC, but it is complicated and I haven't successfully worked it out yet.  
---

## Source Selection
### **Main Source**
- Selects the primary input pin or device:
  - None
  - Encoder
  - Analog pin (A0–A15, B0–B15, C13–C15)
  - I2C devices (if configured)

This is automatically set and should not be changed.

### **Secondary Source**
- A second input that can combine with the main axis.  
- Example: dual-sensor redundancy.

Do not use.

### **I2C Address**
- Only used if an I2C sensor is assigned.  Gen 4 boards use I2C sensors. 
- Sets which device address to read from on the bus.

Do not change.
---

## Buttons from Axis (Axes → Buttons)
- Convert axis travel into button presses.
- **Button 1 / 2 / 3**:  
  - Select which type each axis-generated “virtual button” will be (Down, Up, Reset, Center, Function Enable, etc.).
  - Assigns logical button numbers for these events.
- Useful for throttle detents, afterburner notches, or trim wheels.

This will become a useful tool when we release our throttle, and you will need to adjust the slider to calibrate to your individual pit.

---

## Axis Curves (Linked Feature)
- Each axis can be shaped using **11 curve points** in the **Axes Curves tab**.
- Allows exponential or S-curve style responses.
- The Axes Config tab stores the curve points; editing is done in the Curves tab.

I really don't find this useful at all, but I left it in just in case you do. 


---

👉 Next: see [Axes Curves](Axes-Curves) for shaping axis response beyond calibration.
