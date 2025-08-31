

If your device becomes unresponsive or cannot be flashed via USB, you can recover it using an **ST-Link** programmer and **STM32 Cube Programmer** software.

---

## 🔗 Required Tools
1. **ST-Link Programmer**  

   [ST-Link Programmer](https://www.amazon.com/dp/B07SQV6VLZ?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1)
    - This is the one I use, but any ST-Link V2 will work.

2. **Pogo-Pin Clamp** (*If you have a four pin header on your device, you do not need this.*)

   [Pogo-Pin Clamp](https://www.amazon.com/dp/B0DBT62LJT?ref_=ppx_hzod_title_dt_b_fed_asin_title_0_1)
    - This is the one I use, but any four pin version with a 2.54mm pitch will work.

3. **STM32 Cube Programmer Software**  

   [STM32 Cube Programmer](https://www.st.com/en/development-tools/stm32cubeprog.html)

---

<img src="https://github.com/invictuscockpits/HOTASConfigurator/blob/main/src/Images/VFT_Controller_render.PNG" alt="Gen 3 Board" width="300" align="right">

## 🔌 Connecting the ST-Link
1. There is either a four pin header or for through holes with pads at the op of your Control Board.  From left to right, the pads/pins are:
  -3.3v  **Do NOT connect to the 5v pin on the ST-Link**
  -SWDIO
  -SWCLK
  -GND
<br clear="left"/>
2. Connect the ST-Link pins to the device using the DuPont connectors included with the ST-Link either directly to the board four pin header or the pogo-pin clamp if you do not have a header:  
   - **3.3V → 3.3V** 
   - **SWDIO → SWDIO**  
   - **SWCLK → SWCLK**  
   - **GND → GND**  
    
3. Plug the ST-Link into your PC via USB.

---

## 🖥️ Using STM32 Cube Programmer Software
1. Open **STM32 Cube Programmer**.  
2. Select **ST-LINK** as the connection type.  
3. Press **Connect**.  
   - If connected successfully, the device information will appear on screen.  

---

## 🧹 Full Chip Erase
1. In Cube Programmer, go to the **Erasing & Programming** tab.  
2. Select **Full chip erase**.  
3. Run the erase process.  
   - This clears all existing firmware from the chip.

---

## 📂 Flashing the Bootloader
1. In the same tab, click **Browse** and select the file:  invictusbootloader.hex, which you can download from the firmware latest releases.
2. Ensure **Verify programming** is checked.  
3. Press **Start Programming**.  
- The bootloader will be written to the device.  

---

## ⚠️ Important: Do Not Flash the Application Yet
- It is recommended to **only flash the bootloader** using ST-Link.  Using the Invictus HOTAS Configurator to flash the rest of the firmware will allow you to verify that the bootloader was properly installed.  
- With just the bootloader installed:  
1. Disconnect the ST-Link.  
2. Reconnect the device to your PC via USB.  
3. The device will automatically enter **Flasher Mode**.  
4. Open the **Invictus HOTAS Configurator**, navigate to the advanced settings tab, click flash firmware, and select the `.bin` firmware file you downloaded from latest firmware release.
- This confirms that:
- The bootloader is working correctly.  
- The Configurator can communicate with your device.  
- The application firmware loads through the normal update process.

---

## ✅ Summary
- Use ST-Link + Cube Programmer only for recovery and flashing the **bootloader**.  
- Always flash the **application firmware** (`.bin` files) through the Invictus HOTAS Configurator.  
- This ensures proper USB communication and confirms your device is functioning as intended.
