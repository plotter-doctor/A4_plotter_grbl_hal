# Hardware Documentation — A4 Pen Plotter

## Overview

A compact A4 pen plotter built around a purpose-designed PCB (HS-E210) running **grblHAL** on an STM32F103RET6. The pen carriage travels left-right (X axis) on two precision stainless steel guide rods. Paper is fed forward-backward (Y axis) by a motorised rubber roller. A 24 V solenoid lifts and lowers the pen (Z axis) for clean stroke transitions. The same PCB can serve as a feature-rich **STM32 development board** — see the [Development / Expansion](#development--expansion) section below.

Photos of the machine are in [`media/Photos/`](../media/Photos/).

---

## Machine Mechanics

### Frame

| Part | Description |
|------|-------------|
| Side plates | Machined aluminium side plates (left and right) |
| Guide rods | Two parallel stainless steel smooth rods (X-axis carriage rails) |
| Belt track | Aluminium extrusion profile carrying the X-axis timing belt |

### X Axis — Pen Carriage

| Part | Description |
|------|-------------|
| Drive | Toothed timing belt driven by a stepper motor on the left side plate |
| Motor | Small stepper motor (NEMA11/14) with belt tensioner (3 coil springs) |
| Carriage | 3D-printed white carriage sliding on two guide rods |
| Endstops | Left: mechanical endstop on left side plate; Right: mechanical endstop on right side plate |
| Travel | 210 mm (X axis width) |

### Y Axis — Paper Feed

| Part | Description |
|------|-------------|
| Drive | NEMA17 stepper motor (label: EL033-Y110B) with spring-loaded rubber roller |
| Mechanism | Rubber platen roller grips paper and advances it; paper size guides and alignment markings on the platen |
| Paper sensor | Optical sensor on the platen board detects paper presence (J9, PC5) |
| Paper guide | Labelled platen with A4/A5 size markers, "Forward Pulls" direction indicator, and alignment line |
| Travel | ≥ 297 mm (A4 length) |

### Z Axis — Pen Lift

| Part | Description |
|------|-------------|
| Actuator | 24 V open-frame solenoid (connected to J4 on control PCB) |
| Mechanism | Pivot/lever arm converts solenoid pull/push to vertical pen motion |
| Pen holder | Collet-style chuck accepting tools/pens with shaft diameter up to 11.5 mm |
| Pen storage | Two additional bores on the upper carriage body for spare pens |
| Control | Dual Darlington transistor driver: J4.1 = PB0 → MJD122 (ON), J4.2 = PB1 → MJD127 (PWM 25–45% duty cycle holds pen down) |

---

## Control PCB

**Board identification:**

| Field | Value |
|-------|-------|
| Silkscreen | HS-E210-V1.0 / HS-E210-V2.0 (see note) |
| PCB date (V1.0) | 2022-10-01 |
| PCB date (V2.0) | 2022-06-15 |
| Revision string | V1.3220916C-073 |

> The machine ships with a **V2.0** board (green PCB, visible in `media/Photos/20260525_094822.jpg`). The `HW_description.xlsx` file documents the V1.0 revision; connector assignments and component positions are identical between revisions.

### Power Supply

| Rail | Component | Notes |
|------|-----------|-------|
| +24 V input | J1 (2-pin) | Main supply; pin 1 = +24 V (square pad), pin 2 = GND |
| +5 V | U1 LM2596S-5.0 | Buck regulator |
| +3.3 V | U2 AMS1117-3.3 | Linear regulator; powers MCU and logic |

### Microcontroller

| Field | Value |
|-------|-------|
| Part | STM32F103RET6 (U10) |
| Package | LQFP-64 |
| Core | ARM Cortex-M3, 72 MHz |
| Flash | 512 KB internal + 8 MB external (Winbond W25Q64JVSIQ via SPI) |
| RAM | 64 KB |
| Crystal | 8 MHz (Y1) |
| EEPROM | 1 KB I²C (T24C08A, U9, addr = 000) — stores settings/calibration |
| Datasheet | https://www.st.com/resource/en/datasheet/stm32f103re.pdf |

### Stepper Motor Drivers

| Axis | RefDes | Part | Datasheet |
|------|--------|------|-----------|
| X (carriage) | UX1 | ON Semi LV8728MR | https://www.alldatasheet.com/datasheet-pdf/view/852248/ONSEMI/LV8728.html |
| Y (paper feed) | UY1 | ON Semi LV8728MR | same |

Both drivers share a common **~ENABLE** signal on **PD2** (inverted via MC74HC240A buffer U7).

Motor step/direction signals are also inverted through U7:

| Signal | MCU pin | Driver pin |
|--------|---------|-----------|
| X ~STEP | PB8 | UX1.21 |
| X ~DIR | PB9 | UX1.22 |
| Y ~STEP | PB7 | UY1.21 |
| Y ~DIR | PB6 | UY1.22 |

### Connectors

| Ref | Silkscreen | Pins | Function |
|-----|------------|------|----------|
| J1 | J1 | 2 | 24 V DC power input |
| J2 | — | 4 | 24 V accessory output (3 × open-collector NPN, PB13/14/15) |
| J3 | — | 4 | Duplicate of J2 |
| J4 | — | 2 | 24 V solenoid (pen lift: pin 1 = MJD122 NPN, pin 2 = MJD127 PNP) |
| J5 | — | 4 | USB port |
| J6 | — | 2 | 24 V single accessory output (PC7, NPN open-collector) |
| J7 | — | 16 | Universal expansion header (pads only, unpopulated) |
| J8 | J8 | 4 | Mechanical endstops (pin 1 = left/PC8, pin 3 = right/PC9) |
| J9 | J9 | 4 | Paper sensor opto (pin 1 = +5 V, pin 2 = PC5, pin 4 = GND) |
| J10 | J10 | 5 | SWD programming (GND / SWDIO PA13 / SWCLK PA14 / +5 V / +3.3 V) |
| J11 | J11 | 6 | **Host serial port** — UART1 at 115200 bps (pin 1 = +5 V, pin 2 = PA9 TX, pin 3 = PA10 RX, pin 5 = GND); connect a USB-serial adapter here |
| J12 | J12 | 4 | UART4 serial header (pin 1 = +3.3 V, pin 2 = PC10 TX, pin 3 = PC11 RX, pin 5 = GND) |
| J13 | — | 3 | ADC/DAC header (PA4, PA5) |
| J14 | — | 3 | Jumper input (PB12 — currently HIGH, +3.3 V) |
| J15 | — | 3 | BOOT0 jumper (currently LOW = normal boot) |
| J16 | — | 2 | External MCU reset (active LOW) |
| J17 | — | 3 | Unknown 3-pin connector (PC1) |
| XMOTOR1 | XMOTOR1 | 4 | X-axis stepper (coil 1+, coil 1−, coil 2+, coil 2−) |
| YMOTOR1 | YMOTOR1 | 4 | Y-axis stepper (same pinout) |

> Pin 1 is marked with a **square pad** on the PCB for all connectors.

### Other Components

| RefDes | Part | Function |
|--------|------|----------|
| U3 | FT232RL | USB-to-serial (not populated) |
| U4 | TPUSBLC6-2SC6 | USB ESD protection |
| U7 | MC74HC240A | Inverting bus buffer (motor signal inversion) |
| U9 | T24C08A | 1 KB I²C EEPROM (settings, currently empty) |
| Winbond | W25Q64JVSIQ | 8 MB SPI NOR Flash (config + plot data) |
| OC1, OC3 | EL2501 | Optocouplers (paper sensor inputs) |
| OC2, OC4 | LTV-354T | Optocouplers (endstop inputs) |
| Q1, Q3 | MJD127, MJD122 | Darlington transistor pair (solenoid driver) |
| D1–D4 | SS14 | Protection diodes |
| R120 | 0.12 Ω shunt | Motor current sense |
| LED1 | — | Power indicator (always on when powered) |
| LED2 | — | PC0 controlled LED |
| BZ1 | — | Buzzer (not populated) |

---

## Signal Summary

| Signal | MCU Pin | Direction | Notes |
|--------|---------|-----------|-------|
| X ~STEP | PB8 | OUT | X-axis step pulse (inverted via U7) |
| X ~DIR | PB9 | OUT | X-axis direction (inverted via U7) |
| Y ~STEP | PB7 | OUT | Y-axis step pulse (inverted via U7) |
| Y ~DIR | PB6 | OUT | Y-axis direction (inverted via U7) |
| ~ENABLE X+Y | PD2 | OUT | Shared enable (LOW = enabled, inverted via U7) |
| Solenoid ON | PB0 | OUT | Pen down — drives MJD122 NPN Darlington |
| Solenoid PWM | PB1 | OUT | Pen hold — PWM via MJD127 PNP Darlington (25–45% duty cycle observed) |
| Left endstop | PC8 | IN | X home; LOW = endstop triggered (via LTV-354T opto) |
| Right endstop | PC9 | IN | X limit; LOW = endstop triggered |
| Paper sensor | PC5 | IN | Paper detected = LOW; no paper = HIGH (via EL2501 opto) |
| UART1 TX | PA9 | OUT | USART1 TX → J11 pin 2 (host serial) |
| UART1 RX | PA10 | IN | USART1 RX ← J11 pin 3 |
| UART4 TX | PC10 | OUT | UART4 TX → J12 pin 2 |
| UART4 RX | PC11 | IN | UART4 RX ← J12 pin 3 |
| SPI Flash CS | PA15 | OUT | W25Q64 chip select |
| SPI Flash CLK | PB3 | OUT | SPI clock |
| SPI Flash MISO | PB4 | IN | SPI data out |
| SPI Flash MOSI | PB5 | OUT | SPI data in |
| I²C EEPROM SCL | PB10 | OUT | I²C2 SCL → T24C08A |
| I²C EEPROM SDA | PB11 | I/O | I²C2 SDA ↔ T24C08A |
| SWDIO | PA13 | I/O | SWD debug / programming (J10) |
| SWCLK | PA14 | IN | SWD clock (J10) |

---

## Programming / Debugging

Connect a 5-pin SWD debugger (ST-Link v2 or compatible) to **J10**:

| J10 Pin | Signal |
|---------|--------|
| 1 (top) | GND |
| 2 | SWDIO (PA13) |
| 3 | SWCLK (PA14) |
| 4 | +5 V |
| 5 | +3.3 V |

The **BOOT0** jumper (J15) is normally unset (LOW = boot from flash). To enter bootloader mode, set J15 to bridge pin 1 (+3.3 V) to pin 2 (BOOT0) before powering on, then remove it after flashing.

---

## Development / Expansion

The HS-E210 PCB exposes a rich set of peripherals that can be used independently of the plotter firmware — making it a capable STM32F103 development platform:

| Peripheral | Details |
|------------|---------|
| **SPI Flash** (Winbond W25Q64) | 8 MB external NOR flash on SPI1 (PA15 CS, PB3 CLK, PB4 MISO, PB5 MOSI) — ideal for data logging, asset storage, or firmware OTA |
| **I²C EEPROM** (T24C08A) | 1 KB on I²C2 (PB10 SCL, PB11 SDA) — non-volatile settings; rewritable |
| **Stepper drivers** (LV8728MR ×2) | Up to 1/32 microstepping, configurable current via PWM — drive any bipolar stepper up to 1.5 A |
| **High-current outputs** | 3 × NPN open-collector 24 V outputs (J2/J3, PB13–15) + 1 × single output (J6, PC7) — relay drivers, solenoids, LEDs |
| **Optocoupled inputs** | 4 isolated digital inputs (J8 endstops, J9 sensor) — noise-immune signal acquisition |
| **UARTs** | UART1 on J11, UART4 on J12 — two independent serial ports |
| **User LED** | PC0 → LED2; easy visual debug output |
| **ADC/DAC header** | J13 exposes PA4 (DAC1) and PA5 (DAC2/ADC) |
| **SWD debug port** | J10 — full ST-Link v2 compatible debug and flashing |
| **Boot mode** | J15 BOOT0 jumper — switch to built-in STM32 bootloader for UART flashing |

---

## External Links / Datasheets

| Component | Link |
|-----------|------|
| STM32F103RET6 | https://www.st.com/resource/en/datasheet/stm32f103re.pdf |
| LV8728MR stepper driver | https://www.alldatasheet.com/datasheet-pdf/view/852248/ONSEMI/LV8728.html |
| MC74HC240A buffer | https://www.onsemi.com/pdf/datasheet/mc74hc240a-d.pdf |
| TPUSBLC6-2SC6 ESD protection | https://datasheet.lcsc.com/lcsc/2108131930_TECH-PUBLIC-TPUSBLC6-2SC6_C558442.pdf |
| T24C08A EEPROM | http://www.pea360.com/product/pdf/T24C04A.pdf |
| W25Q64JVSIQ Flash | https://www.alldatasheet.com/datasheet-pdf/view/1243804/WINBOND/25Q64JVSIQ.html |
| LTV-354T optocoupler | https://www.tme.eu/Document/4b62254b1f0548216c8790961454b706/LTV-354T.pdf |
| MJD122 Darlington | https://www.alldatasheet.com/datasheet-pdf/view/172364/ONSEMI/MJD122G.html |
