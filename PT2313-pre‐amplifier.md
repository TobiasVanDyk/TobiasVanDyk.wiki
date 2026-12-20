## PT2313 Digital Audio Processor — Modified Firmware & Wiring Notes

Adapted and fixed, from the project materials in **"More Bass Treble and Volume! With PT2313 DSP"** by **Manoj Kumar**  
AudioPT2313_Rotary_Youtube.ino [**PCBWay Project**](https://www.pcbway.com/project/shareproject/More_Bass_Treble_and_Volume_With_PT2313_DSP_a52edf95.html),  
Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) for all the Arduino Nano + PT2313 sections and for everything else the [licenses as discussed here](https://github.com/TobiasVanDyk/RPi-Pico1-Pico2-Applications/tree/main/DacPico) applies.

### Modifications (December 2026)
- Route the 9 volt supply to PT2313 pin 2 by removing the 5v pin from the Nano, soldering a wire to it that supplies 5v to the LCD and the rotary encoder directly, and using the previous 5v bus as the new 9v supply. Refer to the sixth photo below. This fix does not need any PCB trace modifications - just a re-routing of the 9v and 5v supply lines. Note that the Nano should be removed from its socket for re-programming with this new wiring scheme and the mute and input push-button PCB pads must not be used - if they are required only use the two push-button pads that are connected directly to the Nano.
- Added an **LCD backlight toggle** menu option to the rotary encoder interface (with assistance from Google Gemini)
- Adjusted interrupts to also work with the Nano Every.
- A few minor other changes not documented such as adjusting the bass and treble to +14dB to -14dB.
- Change the four bass capacitors to 180nF or 220nF - this creates a more realistic bass boost around 50Hz, for larger speakers.

### Combined RP2040 Zero + PCM5102A 24bit 96kHz USB-DAC and PT2313 preamplifier in the same sloped front box - refer to [**DAC**](https://github.com/TobiasVanDyk/RPi-Pico1-Pico2-Applications/tree/main/DacPico)
Building details as below:
```
PC5102A   Pico1/2    PicoZero
------------------------------
DIN 	  GPIO18     GPIO29        
LCRCK 	  GPIO20     GPIO26     
BCLK 	  GPIO21     GPIO27     
MCLK 	  GPIO22     GPIO28 This is SCLK on the DAC
                     Can combine all LED functions in PicoZero WS2812B GPIO16 LED
LED6 6    GPIO6      GPIO6  Green 48kHz 44.1kHz  use 10k resistor 
LED7 7    GPIO7      GPIO7  Red   96kHz 44.1kHz  use 4k7 resistor   
PICOLED   GPIO25     GPIO8  i2s data active - User LED 

VIN       VSYS/VBUS  5V (Note PCM5102A using ME6211 LDO is functional with 3V3 to VIN)
GND       GND        GND
```
Build files: [**PicoZeroBuildFiles.zip**](https://github.com/user-attachments/files/35933825/PicoZeroBuildFiles.zip)<br>
Case files: [**PicoZeroCase.zip**](https://github.com/user-attachments/files/35923316/PicoZeroCase.zip)<br>

There is also a standalone RP2350-Zero DAC as shown below with the firmware, build files and case.<br>
[**PicoZero-RP2350-DAC.zip**](https://github.com/user-attachments/files/36088136/PicoZero-RP2350-DAC.zip)<br>
<img height="150" alt="c1" src="https://github.com/user-attachments/assets/1cec05b1-7e37-423c-be2a-1286fbda83c6" />
<img height="150" alt="c2" src="https://github.com/user-attachments/assets/f650976a-fb28-493f-8843-666a0480f64b" />

- **Pico Macropad with PT2313 support is completed:** The new version of the C# App - see the three screendumps below (Win10 and Win11) - and the Waveshare capacitive touch LCD1 macropad code and firmware are attached below. The three Fritzing diagrams below show three of the possible connection options between the LCDMacropad and the PT2313 via the Qwiic connector. It either use the [**Adafruit QT 3V to 5V Level Booster Breakout**](https://www.adafruit.com/product/5649) to interface and supply 5v power, or the PT2313's own 9 volt PSU and interface the I2C SDA and SCL control lines, or you can connect the macropad directly to the PT2313 provided the I2C pull-up resistors are only to the 3v3 line on the macropad side. If the \*pt\*v1 option is used then the macropad's media-keys will control the PT2313 Volume Bass Treble and Mute settings. [**Pico2A4LCDLarge-PT2313.zip**](https://github.com/user-attachments/files/36586372/Pico2A4LCDLarge-PT2313.zip) [**Serial2Pico80-NET10.zip**](https://github.com/user-attachments/files/36606113/Serial2Pico80-NET10.zip)<br>
<img height="180" alt="preamp1" src="https://github.com/user-attachments/assets/022b5b9e-716e-42b4-bc7a-d3f9a8451340" />
<img height="180" alt="preamp2" src="https://github.com/user-attachments/assets/9718d3ab-f3e1-4ce6-9597-bc90d6c6094b" />
<img height="180" alt="preamp3" src="https://github.com/user-attachments/assets/13142843-71e2-4454-82ea-578eab6194d2" /><br>
<img height="100" alt="connect3" src="https://github.com/user-attachments/assets/0c59e61d-cc6c-406d-a9bc-6352f1573b3a" />
<img height="100" alt="connect2" src="https://github.com/user-attachments/assets/83838b5d-de4d-47ea-b4f7-6dba86b0f3ed" />
<img height="100" alt="connect1" src="https://github.com/user-attachments/assets/40043e6f-c600-446d-8759-621a62e2362a" />
<img height="100" alt="connect4" src="https://github.com/user-attachments/assets/83038348-d098-4753-bb3f-86542b9600fb" />
<img height="100" alt="Mediakeys" src="https://github.com/user-attachments/assets/7505b9c4-7a90-4ddf-9d6a-f6be11c368c5" />

This is the next I2C extension for the [**Pico Macropad**](https://github.com/TobiasVanDyk/PicoTouchMacroPad) using both PT2314 and PT2313 modules but then without the Nano MCU controller. It is available as two versions: with the PicoZero + PCM5102A DAC, and with just the PT231x pre-amplifier. The macropad's media-control page already has Volume, Bass, and Treble Up-Down controls, and one or more, rotary encoders can also be assigned to them, with touch-buttons for loudness on/off and the other PT2313/4 settings. The PT2313 is 9 volt powered and has only three connections to the macropad - SDA, SCL and GND. No 3v to 5v translate module is required as the i2c pullups are on the macropad to 3v3. The old Wire0 only PT2313 library is used and will be adapted later for the other i2c bus if required. The PT2313 module is turned out to be very easy to control and configure.<br><br>
<img height="120" alt="d1" src="https://github.com/user-attachments/assets/3cff7c68-c7ef-4a44-9601-49075a3991a4" />
<img height="120" alt="d2" src="https://github.com/user-attachments/assets/71acd4b9-38fe-420f-a247-79038b720e2e" />
<img height="120" alt="d3" src="https://github.com/user-attachments/assets/d1b4918c-ffff-4f0e-b9c3-837d200abedd" />
<img height="120" alt="Fixed" src="https://github.com/user-attachments/assets/9d0e61b1-03ee-489b-8fde-cc674b2d275f" />

### Required External Libraries (Install Separately)
- [LiquidCrystal_I2C](https://github.com/marcoschwartz/LiquidCrystal_I2C)
- [PT2313 by sumotoy](https://github.com/sumotoy/PT2313)

### Hardware Wiring Notes (PCB Layout Gotchas)

When wiring the PCB from the PCBWay project, watch out for four layout adjustments before powering up:
1. **Route the 9 volt supply to the PT2313 using the previous 5 volt bus:** 
Power the PT2313 pin 2 with the 9v supply by removing the 5v pin from the Nano, and then soldering a wire to the empty pin that then supplies 5v directly to the LCD and the rotary encoder. It then converts the previous 5v bus to the 9v supply - i.e never connect the mute and input pushbutton with this re-configuration. Refer to the last photo above. This fix does not need any PCB trace modifications - just a re-routing of the 9v and 5v supply lines. Note that the Nano should be removed from its socket for re-programming with this new wiring scheme. 
2. **4-Pin I2C LCD Header — Square Pad is `SCL`:**  
 Do **not** assume the square solder pad is pin 1 / `GND`. On this PCB layout, the square pad connects to **`SCL`**. Verify the full pin order (`GND`, `VCC`, `SDA`, `SCL`) against your 16x2 LCD backpack so power and ground are not reversed. If the 9v re-routing is done, the 5v LCD supply is connected directly to the wire from the Nano's 5v pin.
3. **5-Pin Rotary Encoder — Swap `DT` and `CLK`:**  
Swap the **Data (`DT`)** and **Clock (`CLK`)** lines between the PCB header and the encoder module so turning the knob **clockwise** increases volume/values rather than running anti-clockwise. If the 9v re-routing is done, the 5v Encoder pin is connected directly to the wire from the Nano's 5v pin. The now empty encoder 5v PCB pad is then connected to the 9v supply on the on/off switch.
4. **Mute and Input-Select push-buttons:**  
If not fitted the Arduino Nano will happily change inputs as fast as the program allows it. Fit a jumper to connect the Nano's D4 and D5 inputs to the 10k pull-down resistors. If the 9 volt re-routing is done never connect the mute and input buttons using the PCB pads - use the two traces that connect directly to the Arduino Nano's pins only.
<img height="150" alt="preamp1" src="https://github.com/user-attachments/assets/fcbb2b25-87e6-4615-b29e-d616ced9cd1d" />
<img height="150" alt="preamp2" src="https://github.com/user-attachments/assets/0f3697e6-1f81-459b-aabb-05daa70adaa0" />
<img height="150" alt="case1a" src="https://github.com/user-attachments/assets/697819a6-d0b7-49fb-84c1-e196885d2cf0" />

Modified -as described above, Arduino sketch attached
[**AudioPT2313Rotary4.zip**](https://github.com/user-attachments/files/36172245/AudioPT2313Rotary4.zip)<br>
Enclosure Sloped Front attached - there is a top lid option with no screws visible.
[**Enclosure Sloped Front.zip**](https://github.com/user-attachments/files/35698582/Enclosure.Sloped.Front.for.PT2313.pre-amp.zip)
