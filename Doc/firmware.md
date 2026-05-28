# Firmware — GRBL HAL on STM32F103

## Overview

The plotter runs **grblHAL** — a portable, HAL-based rewrite of the classic GRBL CNC motion controller. The firmware is compiled for the STM32F103RET6 MCU on the HS-E210 control board.

- grblHAL project: https://github.com/grblHAL
- STM32F1 port: https://github.com/grblHAL/STM32F1xx

---

## Communication

Connect a **USB-serial adapter** (3.3 V logic level) to **J11** — this is the primary host interface (USART1, PA9 TX / PA10 RX). The USB port J5 has an FT232RL footprint but the chip is not fitted; use J11 instead.

| Interface | Connector | MCU Pins | Default Baud |
|-----------|-----------|----------|--------------|
| **Host serial (recommended)** | J11 | PA9 / PA10 | 115200 |
| Auxiliary UART | J12 | PC10 / PC11 | 115200 |
| SWD (programming/debug) | J10 | PA13 / PA14 | — |

Connect bCNC or any other GRBL sender to the J11 port.

---

## Key GRBL HAL Settings

These settings are stored in the external EEPROM (T24C08A, 1 KB) and the 8 MB SPI Flash (Winbond W25Q64). Use `$$` in any GRBL terminal to dump all current values.

The table below lists the **verified working values** read from the machine (visible in bCNC Controller panel).

### Verified Settings

| Parameter | Setting | Value | Notes |
|-----------|---------|-------|-------|
| `$0` | Step pulse time (µs) | 5 | |
| `$1` | Step idle delay (ms) | 255 | Motors stay energised until timeout |
| `$2` | Step port invert mask | 3 | Inverts X+Y step signals (bits 0+1) |
| `$3` | Direction port invert mask | 3 | Inverts X+Y direction signals |
| `$4` | Step enable invert | 0 (off) | |
| `$5` | Limit pins invert | 1 (on) | Endstops are active-LOW |
| `$6` | Probe pin invert | 1 (on) | |
| `$10` | Status report mask | 511 | |
| `$11` | Junction deviation (mm) | 0.01 | |
| `$12` | Arc tolerance (mm) | 0.002 | |
| `$13` | Report inches | 0 (off) | Metric |
| `$20` | Soft limits | 0 (off) | |
| `$21` | Hard limits | 1 (on) | |
| `$22` | Homing cycle | 1 (on) | |
| `$23` | Homing direction invert | 1 | |
| `$24` | Homing feed (mm/min) | 75 | Slow search |
| `$25` | Homing seek (mm/min) | 1500 | Fast approach |
| `$26` | Homing debounce (ms) | 250 | |
| `$27` | Homing pull-off (mm) | 1.0 | |
| `$30` | Max spindle speed (RPM) | 1000 | Maps to solenoid PWM max |
| `$31` | Min spindle speed (RPM) | 0 | |
| `$32` | Laser mode | 1 (on) | **Required** — enables M3/M5 pen control |
| `$100` | X steps/mm | 250 | |
| `$101` | Y steps/mm | 250 | |
| `$102` | Z steps/mm | 100 | Z = solenoid axis |
| `$110` | X max rate (mm/min) | 2000 | |
| `$111` | Y max rate (mm/min) | 2000 | |
| `$112` | Z max rate (mm/min) | 500 | |
| `$120` | X acceleration (mm/s²) | 2000 | |
| `$121` | Y acceleration (mm/s²) | 2000 | |
| `$122` | Z acceleration (mm/s²) | 10 | Low — solenoid response |
| `$130` | X max travel (mm) | 216 | |
| `$131` | Y max travel (mm) | 2000 | No Y endstop; set large |
| `$132` | Z max travel (mm) | 5 | Pen lift range |
| `$140` | X homing pull-off (mm) | 200 | |
| `$141` | Y homing pull-off (mm) | 200 | |
| `$142` | Z homing pull-off (mm) | 200 | |

### Steps Per Millimetre — Calibration

The current value of **250 steps/mm** on both X and Y is the verified working calibration. If the machine is reassembled or the belt/roller is changed:

1. Mark a reference point on the paper.
2. Command a known move: `G91 G0 X100` (100 mm relative).
3. Measure actual movement with calipers.
4. Calculate: `new_steps_mm = 250 × (100 / measured_mm)`.
5. Set with `$100=<value>` (X) or `$101=<value>` (Y).

---

## Pen Lift (Solenoid / Spindle Output)

GRBL HAL maps the **spindle enable** output to the solenoid driver. The firmware uses **M3/M5** (or a custom HAL mapping) to raise and lower the pen:

| G-code | Action |
|--------|--------|
| `M3 S1` | Pen down (solenoid energised, PB0 HIGH) |
| `M5` | Pen up (solenoid released, PB1 PWM off) |

Observed solenoid PWM duty cycle during plotting: **25–45 %** on the hold signal (PB1 / MJD127). This keeps the pen pressed down without overheating the solenoid coil.

See [bCNC_setup.md](bCNC_setup.md) for how to configure bCNC to emit these commands automatically.

---

## Flashing / Updating Firmware

### Requirements

- ST-Link v2 (or compatible SWD programmer)
- [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) or `openocd`
- Pre-built `.bin` / `.hex` from the grblHAL STM32F1xx releases, or build from source

### Procedure

1. Connect the ST-Link to **J10** (see [hardware.md — Programming/Debugging](hardware.md)).
2. Power the board from J1 (24 V required for the LDO to produce 3.3 V).
3. Flash with STM32CubeProgrammer:
   ```
   STM32_Programmer_CLI -c port=SWD -d grblHAL_STM32F1.bin 0x08000000 -v -rst
   ```
4. After flashing, send `$$` over serial to verify firmware is running and check settings.

### Bootloader (DFU via UART)

If SWD is not available, the STM32 built-in bootloader can be activated:

1. Set the **J15** jumper: bridge pin 1 (+3.3 V) to pin 2 (BOOT0).
2. Power cycle the board.
3. Use `stm32flash` or STM32CubeProgrammer with UART mode on **J11**.
4. After flashing, remove the J15 jumper and power cycle again.
