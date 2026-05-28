# A4 Pen Plotter — GRBL HAL

A compact, ready-to-use A4 pen plotter powered by **grblHAL** firmware on an STM32F103 microcontroller. The pen carriage rides left-right (X axis) on precision stainless steel guide rods while a motorised rubber roller feeds paper forward-backward (Y axis). A 24 V solenoid snaps the pen up and down (Z axis) for clean lift-off between strokes. Everything is driven by a purpose-built PCB (HS-E210) that doubles as a capable **STM32 development board**.

![Plotter plotting the GRBL logo](media/Photos/20260527_085656.jpg)

---

## Repository Contents

```
Doc/
  hardware.md       — Mechanical and electrical hardware description
  firmware.md       — GRBL HAL firmware: settings, flashing, calibration
  bCNC_setup.md     — bCNC sender setup and workflow
  HW_description.xlsx — Original MCU pin table and connector map (source data)

bCNC/               — bCNC configuration files (add your .bCNC config here)

media/
  Photos/           — Build and operation photos/videos
  Vector_gfx/       — DXF/SVG test files (GRBL logo for A4)
```

---

## Quick Start

1. **Power** the plotter from a 24 V DC supply on **J1** (2-pin, square pad = positive).
2. **Connect** a USB-serial adapter to **J11** (UART1 header) and open [bCNC](https://github.com/vlachoudis/bCNC) or any serial terminal at **115200 baud**.
3. **Home** the X axis: `$H` — carriage moves to the left endstop.
4. **Load paper** and set Y origin: advance the paper to the desired start position, then `G92 Y0`.
5. **Install a tool/pen** in the collet chuck (accepts shafts up to 11.5 mm diameter).
6. **Plot** — import an SVG or DXF in bCNC and press Run.

For details see:
- [Doc/hardware.md](Doc/hardware.md) — full hardware description
- [Doc/firmware.md](Doc/firmware.md) — firmware settings and flashing
- [Doc/bCNC_setup.md](Doc/bCNC_setup.md) — bCNC configuration

---

## Hardware Summary

| Item | Detail |
|------|--------|
| Control board | HS-E210-V2.0 (custom PCB) |
| MCU | STM32F103RET6 (ARM Cortex-M3, 72 MHz) |
| Firmware | grblHAL — https://github.com/grblHAL/STM32F1xx |
| X axis | Carriage on 2 × steel guide rods, timing belt, stepper motor |
| Y axis | Paper feed via rubber platen roller, NEMA17 stepper (EL033-Y110B) |
| Z axis | 24 V solenoid pen lift, Darlington driver (MJD122/MJD127) |
| Stepper drivers | ON Semi LV8728MR (up to 1/32 microstepping) |
| Power input | 24 V DC, ~2 A |
| Communication | USB J5 (FT232RL footprint), UART1 header J11 (115200 bps) |
| Working area | 210 × 297 mm (A4) |
| Tool/pen diameter | up to 11.5 mm (collet chuck) |

---

## Also a STM32 Development Board

The HS-E210 control PCB exposes a rich set of peripherals beyond plotting — making it a practical STM32F103 development platform:

| Feature | Detail |
|---------|--------|
| MCU | STM32F103RET6 — 72 MHz Cortex-M3, 512 KB flash, 64 KB RAM |
| SPI Flash | 8 MB Winbond W25Q64 — large external storage for data logging or assets |
| I²C EEPROM | 1 KB T24C08A — non-volatile settings storage |
| Stepper drivers | 2 × ON Semi LV8728MR — up to 1/32 microstepping, PWM current control |
| High-current outputs | 3 × NPN open-collector 24 V outputs (J2/J3) + 1 × single output (J6) |
| Solenoid driver | Darlington pair MJD122/MJD127 with PWM current control |
| Optocoupled inputs | 4 channels (2 × EL2501 + 2 × LTV-354T) |
| UART | 3 hardware UARTs broken out on headers |
| LEDs | Power LED + 1 user-controllable LED (PC0) |
| SWD debug port | J10 — works with any ST-Link v2 |
| Expansion header | J7 (16-pin, pads) + J13 ADC/DAC + J16 reset |
| Power | On-board 24 V → 5 V buck + 5 V → 3.3 V LDO |
