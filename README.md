# STM32F405 General Purpose Sensorboard

This is an optimized, general-purpose development board powered by the **STM32F405RGT6** microcontroller. It is designed for easy, low-cost manufacturing through the **JLCPCB SMT Assembly** service, while adding fun interactive peripherals for home projects.

![STM32F405 General Purpose Sensorboard 3D View](images/3d_2.png)

---

## 🛠️ Key Design Upgrades & Optimizations

We redesigned the board to significantly reduce SMT assembly costs and add interactive features:

* **USB Type-C Upgrade:** Replaced the micro-USB connector with a modern, robust USB-C receptacle (`C165948`). Routed with a 90Ω differential impedance pair ($0.1671\text{ mm}$ width, $0.25\text{ mm}$ spacing) and connected using a solid ground zone for mechanical and electrical reliability.
* **Massive Cost Optimization:** 
  * Replaced the expensive $10.27 NAND flash with a standard **$0.30 32Mbit SPI NOR Flash (`GD25Q32CSIGR` / `C318845`)**, which is a standard SOIC-8 Basic Part.
  * Marked the high-cost accelerometer (`U301` / BMI088) and pressure sensor (`U300` / BMP280) as **DNP (Do Not Populate)** in the SMT order to save over $30 in component and loading fees.
  * Replaced all complex PicoBlade connectors with standard **2.54mm through-hole pin headers** (DNP for SMT assembly, easy to solder at home).
* **Power Supply:** Kept the original **MP2359 1.2A Buck Converter** to provide a highly stable and powerful 3.3V rail.
* **Added Peripherals:**
  * **4x WS2812B NeoPixel RGB LEDs:** Daisy-chained and driven directly from pin **`PC15`** of the MCU.
  * **SMT Passive Buzzer:** Driven by an NPN transistor (`S8050`) and a flyback protection diode (`1N4148W`) connected to pin **`PB7`** (TIM4_CH2) through a $2.2\text{ k}\Omega$ base resistor.
  * **Ambient Light Sensor:** A clear-lens visible light phototransistor (`PT19-21C/L41/TR8`) set up in a voltage divider with a $10\text{ k}\Omega$ resistor, outputting to analog pin **`PC0`** (ADC123_IN10).
  * **OLED Header:** A dedicated 1x04 header socket for standard SSD1306 0.96" I2C screens.

---

## 💶 Manufacturing & Ordering Cost

This board was ordered from **JLCPCB** using their SMT assembly service:
* **PCBs Ordered:** 5 pieces (4-layer stackup: JLC04161H-3313).
* **Assembled Boards:** 2 pieces fully SMT-assembled (with sensors and headers marked as DNP to solder manually).
* **Total Order Price:** **~$150 USD** (including shipping and assembly setup).

---

## 📂 Repository Structure

* `/Connectors.kicad_sch` — Schematic sheet for external USB-C and header connections.
* `/MCU.kicad_sch` — Schematic sheet for the STM32F405, Flash, LEDs, Buzzer, and Phototransistor.
* `/Power.kicad_sch` — Schematic sheet for the MP2359 3.3V buck regulator.
* `/RBoard.kicad_pcb` — KiCad 9 PCB layout with optimized zones, differential routing, and stitching vias.
* `/images/3d.png` — Top-down 3D PCB render.
* `/images/3d_2.png` — Angled 3D PCB render showing SMT components.
* `/images/Front_Assembly.png` — SMT assembly component placement diagram.
