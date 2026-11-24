## PT2313 Digital Audio Processor — Modified Firmware & Wiring Notes

Adapted from **"More Bass Treble and Volume! With PT2313 DSP"** by **Manoj kumar**  
(`AudioPT2313_Rotary_Youtube.ino`, [PCBWay Project](https://www.pcbway.com/project/shareproject/More_Bass_Treble_and_Volume_With_PT2313_DSP_a52edf95.html)),  
licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

### Modifications by Tobie van Dyk (2026)
- Added an **LCD backlight toggle** menu option to the rotary encoder interface (with assistance from Google Gemini)
- *[Add any other code changes here]*

### Required External Libraries (Install Separately)
- [LiquidCrystal_I2C](https://github.com/marcoschwartz/LiquidCrystal_I2C)
- [PT2313 by sumotoy](https://github.com/sumotoy/PT2313)

---

### Hardware Wiring Notes (PCB Layout Gotchas)

When wiring the PCB from the PCBWay project, watch out for two layout quirks before powering up:

1. **4-Pin I2C LCD Header — Square Pad is `SCL`:**  
   Do **not** assume the square solder pad is pin 1 / `GND`. On this PCB layout, the square pad connects to **`SCL`**. Verify the full pin order (`GND`, `VCC`, `SDA`, `SCL`) against your 16x2 LCD backpack so power and ground are not reversed.
2. **5-Pin Rotary Encoder — Swap `DT` and `CLK`:**  
   Swap the **Data (`DT`)** and **Clock (`CLK`)** lines between the PCB header and the encoder module so turning the knob **clockwise** increases volume/values rather than running anti-clockwise.

---

### Modified Sketch (`CC BY-SA 4.0`)

```cpp
/*
 * Modified Work — Attribution-ShareAlike (CC BY-SA 4.0)
 *
 * Original Project: "More Bass Treble and Volume! With PT2313 DSP"
 * Original Author:  Manoj kumar
 * Original File:    AudioPT2313_Rotary_Youtube.ino
 * Original URL:     [https://www.pcbway.com/project/shareproject/More_Bass_Treble_and_Volume_With_PT2313_DSP_a52edf95.html](https://www.pcbway.com/project/shareproject/More_Bass_Treble_and_Volume_With_PT2313_DSP_a52edf95.html)
 *
 * Modifications by Tobie van Dyk, 2026:
 *   - Added LCD backlight toggle menu option (with assistance from Google Gemini)
 *   - A few minor other changes not documented.
 *
 * External Libraries Required (install separately):
 *   - LiquidCrystal_I2C: [https://github.com/marcoschwartz/LiquidCrystal_I2C](https://github.com/marcoschwartz/LiquidCrystal_I2C)
 *   - PT2313: [https://github.com/sumotoy/PT2313](https://github.com/sumotoy/PT2313)
 *
 * License:
 *   This adapted work is licensed under Creative Commons Attribution-ShareAlike 4.0
 *   International (CC BY-SA 4.0). To view a copy of this license, visit:
 *   [https://creativecommons.org/licenses/by-sa/4.0/](https://creativecommons.org/licenses/by-sa/4.0/)
 */

Modified .ino sketch as below
```