
## About This Project

This project is my attempt at designing a fully programmable bench power supply from the ground up.

Most hobbyist power supplies are either simple fixed-voltage supplies or rely heavily on pre-built modules. I wanted to understand the entire system myself, from power conversion and feedback control to measurement, user interface, and digital regulation. The result is a custom-designed power supply capable of generating an adjustable output of approximately 0V to 30V at up to 5A from a standard 12V DC adapter.

The design combines modern switching power electronics with digital control, allowing the power supply to behave more like a commercial laboratory instrument than a traditional adjustable supply.

---

# Motivation
I love watching ElectroBOOM and he loves to blow up capacitors so I got some FOMO and needed a way to safely blow some capacitors up! (jk)
During electronics prototyping, I often found myself needing different voltages and current limits depending on the project being tested. Instead of purchasing a commercial bench supply, I decided to design one myself.

The primary objectives were:

- Wide adjustable voltage range
- Current limiting capability
- Digital control instead of analog potentiometers
- Real-time voltage and current monitoring
- Large and readable displays
- USB connectivity for future expansion
- Learning advanced power electronics in the process

This project was intended not only as a practical tool but also as a way to gain hands-on experience with high-power DC-DC converter design.

---

# Design Goals

| Parameter | Target |
|------------|------------|
| Input Voltage | 12V DC |
| Output Voltage | ~0V - 30V |
| Maximum Current | 5A |
| Maximum Power | 150W |
| Regulation Method | Digital |
| User Interface | Rotary Encoders |
| Display | LED 7-Segment Displays |
| Communication | USB |

---

# System Overview

The power supply can be divided into several major sections:

1. Power Input and Protection
2. Power Conversion
3. Measurement System
4. Control Electronics
5. User Interface

The overall concept is shown below:
12V Adapter--> Input Protection--> Buck/Boost Stage--> Current& Votlage measurement--> Microcontroller processing loop with Encoder inputs, DAC control and Display Interfacte--> Output 0-30V @5A

---

# Power Conversion

One of the biggest challenges in the project is that the output voltage can be significantly higher than the input voltage.

Since the system is powered from a 12V adapter but needs to produce up to 30V at the output, a boost-capable power architecture is required.

The power stage is built around:

- LM5116 synchronous controller
- LM51231 synchronous boost controller
- High-current MOSFETs
- Shielded power inductors
- Precision current sensing

These components allow efficient conversion while minimizing heat generation.

The theoretical maximum output power was designed around:

```text
30V × 5A = 150W
```

making the supply suitable for most low- and medium-power electronics projects.

---

# Digital Control

Rather than using traditional potentiometers for voltage adjustment, this design uses a digital control system.

At the center of the project is an:

### ATmega328P

The microcontroller is responsible for:

- Reading user inputs
- Monitoring output voltage/current
- Controlling the output setpoint
- Driving the displays
- Managing system behavior

This allows settings to be consistent, repeatable, and expandable through software.

---

# Digital Voltage Regulation

Output voltage adjustment is performed using an MCP4725 12-bit DAC.

Instead of physically changing a potentiometer, the microcontroller generates a precise reference voltage that controls the converter feedback loop.

This approach enables:

- Fine output adjustment
- Accurate calibration
- Software-defined voltage control
- Future preset storage functionality

---

# Measurement and Monitoring

A bench power supply is only useful if the user can see exactly what is happening at the output.

To achieve this, the design includes an INA260 power monitor.

The INA260 measures:

- Output voltage
- Output current
- Output power

These measurements are available digitally through I²C and can be displayed directly to the user.

This reduces complexity while improving overall measurement accuracy.

---

# User Interface

The user interface was designed to feel similar to a commercial bench power supply.

## Input Controls

Two EC11 rotary encoders are used for:

- Voltage adjustment
- Current limit adjustment
- Menu navigation

Rotary encoders were chosen because they allow precise control without requiring multiple buttons or large potentiometers.

---

## Display System

The display system uses:

- 3 × MAX7219 display drivers
- 3 × large seven-segment LED displays

The intended display arrangement is:

### Display 1
Output Voltage

### Display 2
Output Current

### Display 3
Additional information such as:

- Power
- Current limits
- Menu settings
- Calibration data

The large displays were selected for visibility and ease of use from across a workbench.

---

# Connectivity

USB support is provided through a CH340G USB-to-UART converter.

This opens possibilities for:

- Firmware updates
- Serial debugging
- Data logging
- Computer-based monitoring
- Future remote control functionality

While not essential for operation, USB greatly expands the potential capabilities of the power supply.

---

# Protection Features

Reliability and safety were important considerations throughout the design.

The PSU includes:

- TVS diodes for surge suppression
- Polyfuse protection
- Current monitoring
- Precision current sensing
- Input filtering
- Noise suppression through ferrite beads


---

# What I Learned

This project exposed me to several advanced engineering topics, including:

- High-power DC-DC converter design
- Switching power supply compensation
- Current sensing techniques
- Digital control of analog systems
- PCB layout for power electronics
- Mixed-signal design
- Microcontroller firmware integration


---

This is what my Schematics are: <img width="1081" height="742" alt="image" src="https://github.com/user-attachments/assets/c52d603f-7936-4427-9902-96648162e738" />
This is how my assembled PCB is supposed to look like:<img width="862" height="598" alt="image" src="https://github.com/user-attachments/assets/9f7bd9cf-4633-46ba-8413-e281c5948e68" />
My PCB 2 Schematics: <img width="1437" height="696" alt="image" src="https://github.com/user-attachments/assets/88844f6d-5393-414a-8b00-0967007d8f23" />
My second PCB design:<img width="753" height="788" alt="image" src="https://github.com/user-attachments/assets/1b66dba5-ca1f-4b54-b61b-e53a42a5703a" />
My second PCB assembled Look:<img width="695" height="737" alt="image" src="https://github.com/user-attachments/assets/fe9c78a5-756c-4320-888d-4db9882f942b" />
How my Case and the finished product is supposed to look:
<img width="780" height="800" alt="image" src="https://github.com/user-attachments/assets/9342a92f-a7f2-4732-b25c-41be29fbdc78" />
<img width="686" height="822" alt="image" src="https://github.com/user-attachments/assets/4ae548f6-94f7-435b-b121-8e6bd0e4b150" />
<img width="503" height="677" alt="image" src="https://github.com/user-attachments/assets/df9c3501-745c-4bb7-b33d-4da8079fb5f0" />

BOM:

# Bill of Materials (BOM)

| Designator | Value / Part Number | Footprint | LCSC Part Number |
|:---|:---|:---|:---|
| C26 | 2.2uF | 0805 | [C377773](https://www.lcsc.com/product-detail/C377773.html) |
| L2 | 8.2uH | IND-SMD_L7.0-W6.6_FXL0630 | [C167222](https://www.lcsc.com/product-detail/C167222.html) |
| C19 | 3.3nF | 0603 | [C1613](https://www.lcsc.com/product-detail/C1613.html) |
| R29 | 100K | 0402 | [C25741](https://www.lcsc.com/product-detail/C25741.html) |
| R30 | 13.7K | 0603 | [C22793](https://www.lcsc.com/product-detail/C22793.html) |
| C20 | 100pF | 0603 | [C14858](https://www.lcsc.com/product-detail/C14858.html) |
| C21 | 10nF | 0805 | [C1710](https://www.lcsc.com/product-detail/C1710.html) |
| R12 | 1.21K | 0805 | [C54531967](https://www.lcsc.com/product-detail/C54531967.html) |
| R14 | 0.01 | 1206 | [C7467248](https://www.lcsc.com/product-detail/C7467248.html) |
| C1, C12, C3, C33, C35, C37, C39, C5, C14, C16, C18, C2, C30, C25 | 100nF | 0805 | [C49678](https://www.lcsc.com/product-detail/C49678.html) |
| Q3, Q4 | BSC014N06NS | POWERVDFN-8_L6.2-W5.2-P1.27-LS6.0-BL | [C113391](https://www.lcsc.com/product-detail/C113391.html) |
| SW3 | RS601A-1020013BB | SW-TH_RS601A-1020013BB | [C5124216](https://www.lcsc.com/product-detail/C5124216.html) |
| R3, R4 | 22 | 0402 | [C25092](https://www.lcsc.com/product-detail/C25092.html) |
| U2 | CH340G | SOIC-16_3.9x9.9mm_P1.27mm | [C14267](https://www.lcsc.com/product-detail/C14267.html) |
| U7 | 2920L500/30GR | F2920 | [C19078763](https://www.lcsc.com/product-detail/C19078763.html) |
| C23, C24, C29 | 1uF | 0603 | [C15849](https://www.lcsc.com/product-detail/C15849.html) |
| R20, R21 | 17.4K | 0805 | [C54532036](https://www.lcsc.com/product-detail/C54532036.html) |
| C38 | 3.3uF | 0603 | [C51412](https://www.lcsc.com/product-detail/C51412.html) |
| R11 | 18K | 0805 | [C54532045](https://www.lcsc.com/product-detail/C54532045.html) |
| C28 | 150nF | 0603 | [C513735](https://www.lcsc.com/product-detail/C513735.html) |
| R16 | 0 | 1206 | [C17888](https://www.lcsc.com/product-detail/C17888.html) |
| U6 | LM51231QRGRRQ1 | VQFN-20_L3.5-W3.5-P0.50-BL-EP2.1 | [C6286802](https://www.lcsc.com/product-detail/C6286802.html) |
| C22 | 270pF | 0603 | [C1608](https://www.lcsc.com/product-detail/C1608.html) |
| C27 | 2.7nF | 0603 | [C1609](https://www.lcsc.com/product-detail/C1609.html) |
| R18 | 5m | 1206 | [C7419996](https://www.lcsc.com/product-detail/C7419996.html) |
| U4 | INA260 | TSSOP-16_4.4x5mm_P0.65mm | [C2155885](https://www.lcsc.com/product-detail/C2155885.html) |
| L3 | 6uH | IND-SMD_L6.7-W6.7_CDRH6D26HPNP-4R7PC | [C879413](https://www.lcsc.com/product-detail/C879413.html) |
| R10 | 12.4K | 0805 | [C2933297](https://www.lcsc.com/product-detail/C2933297.html) |
| R22 | 50K | 0805 | [C2828840](https://www.lcsc.com/product-detail/C2828840.html) |
| R17 | 3.74K | 0805 | [C2960937](https://www.lcsc.com/product-detail/C2960937.html) |
| U5 | LM5116MHX | HTSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL-EP | [C13755](https://www.lcsc.com/product-detail/C13755.html) |
| R13, R19, R28 | 100K | 0805 | [C149504](https://www.lcsc.com/product-detail/C149504.html) |
| R15, R24, R25, R26, R27, R31, R9 | 10K | 0805 | [C17414](https://www.lcsc.com/product-detail/C17414.html) |
| DC1 | DC-005-A200 | DC-IN-TH_DC-005-A200 | [C720557](https://www.lcsc.com/product-detail/C720557.html) |
| C11, C32, C34, C36, C4, C6 | 10uF | 0603 | [C19702](https://www.lcsc.com/product-detail/C19702.html) |
| R1, R2 | 5.1K | 0805 | [C27834](https://www.lcsc.com/product-detail/C27834.html) |
| R23 | 1K | 0805 | [C17513](https://www.lcsc.com/product-detail/C17513.html) |
| R5, R6 | 4.7K | 0805 | [C17673](https://www.lcsc.com/product-detail/C17673.html) |
| Y1 | 16MHz | Crystal_SMD_3225-4Pin_3.2x2.5mm | [C55155406](https://www.lcsc.com/product-detail/C55155406.html) |
| L1 | 10uH | IND-SMD_L5.2-W5.2_MCW-0530 | [C181721](https://www.lcsc.com/product-detail/C181721.html) |
| C13, C42, C43 | RVT470UF35V67RV0056 | CAP-SMD_BD10.0-L10.3-W10.3-LS11.0-FD | [C2836436](https://www.lcsc.com/product-detail/C2836436.html) |
| C10, C7, C8, C9 | 22pF | 0805 | [C1804](https://www.lcsc.com/product-detail/C1804.html) |
| R8 | 21K | 0805 | [C2933366](https://www.lcsc.com/product-detail/C2933366.html) |
| C41 | 47uF | 0603 | [C140782](https://www.lcsc.com/product-detail/C140782.html) |
| C31 | 15uF | 0805 | [C49296953](https://www.lcsc.com/product-detail/C49296953.html) |
| Y2 | 12MHz | Crystal_SMD_3225-4Pin_3.2x2.5mm | [C55155400](https://www.lcsc.com/product-detail/C55155400.html) |
| D1, D2 | SMBJ33A | SMB_L4.6-W3.6-LS5.3-RD | [C224019](https://www.lcsc.com/product-detail/C224019.html) |
| U10, U8, U9 | MAX7219M/TR | SOP-24_L15.4-W7.5-P1.27-LS10.4-BL | [C6705351](https://www.lcsc.com/product-detail/C6705351.html) |
| R7 | 102K | 0805 | [C2999517](https://www.lcsc.com/product-detail/C2999517.html) |
| C40 | 68pF | 0402 | [C14441](https://www.lcsc.com/product-detail/C14441.html) |

## Additional Component (Currently Out of Stock)

| Part Number | LCSC Part Number | Availability | Last Known Price |
|:---|:---|:---|---:|
| CMPD2003TRPBFREE | [C17378378](https://www.lcsc.com/product-detail/C17378378.html) | Not in stock right now | $0.50 |

*The CMPD2003TRPBFREE was last available for $0.50. This cost is not included in the current order total.*



---

## Custom Components Procured Separately

| Component | Quantity | Source | Product Link |
|------------|----------|---------|-------------|
| SI7850DP MOSFET | 4 | Robu.in | https://robu.in/product/si7850dp-xblw-60v-30a-34-7w-25m%CF%8910v15a-1-2v250ua-1-n-channel-dfn-8l5x6-mosfets-rohs/ |
| ATmega328-PU | 2 | Robu.in | https://robu.in/product/atmega328-pu-microchip-8-bit-microcontroller-avr-atmega-family-atmega328-series-microcontrollers-20-mhz-1-kb-32-kb/ |
| TPS54202DDCR | 2 | Robu.in | https://robu.in/product/tps54202ddcr-texas-instruments-step-down-type-adjustable-2a-4-5v28v-sot-23-6-dc-dc-converters-rohs/ |
| MCP4725A0T-E/CH | 2 | Robu.in | https://robu.in/product/mcp4725a0t-e-ch-microchip-tech-6us-i2c-2lsb-2-7v5-5v-12-sot-23-6-digital-to-analog-converters-dac-rohs/ |
|24V Adapter DC||1||Amazon||https://www.amazon.in/Shapure-Adapter-Purifier-Converter-Warranty/dp/B09B2QC5DG/ref=sr_1_3?crid=3QK3BS6AOUQGM&dib=eyJ2IjoiMSJ9.z5ReBGRa2kELup8lCjC9Z7aZuXaMR9FyGI59wlhLV9FMg2_YwJbg-YGzdv5CkLi6aMEvTBOCxrnhVwAJYl9CR0xRAVpL0OUx6rveTMBEYwV-mfzAP5N47bOksV7mx_d-q-OOJnq-4oGTEWsJdjWCeMDMi4jjhaLBmjWdgFatwtrf7cfvZgy4Otxe9zJH1EiS2ARtcMDir2YeDqLj4Z12yNAxxOiE48LgPSrV04CDX3I.cCkpyZVzpHKVdfWwwR1xSpiSNuYyTB53HvmkVU3qjbI&dib_tag=se&keywords=24V+dc+adapter&qid=1791563890&sprefix=24v+dc+adapt%2Caps%2C314&sr=8-3|

---

## Manufacturing Cost

| Item | Cost |
|:---|---:|
| PCB | $8.00 |
| PCBA | $164.05 |
| Shipping (E-Post) | $18.50 |
| **Grand Total** | **$190.55** |

---

## External Component Cost

| Source | Cost |
|---------|------:|
| Robu.in Components | $17.69 |
|Amazon.in||$4.6|

---


# Final Project Cost

| Cost Component | Total |
|----------------|--------:|
| JLCPCB Manufacturing (PCB + PCBA + Shipping) | $190.55 |
| Robu.in Components | $17.69 |
|Amazon.in||4.6$|
| **Total Project Cost** | **$212.84** |
