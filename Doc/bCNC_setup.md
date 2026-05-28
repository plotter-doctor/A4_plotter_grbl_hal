# bCNC Setup Guide

## What is bCNC?

[bCNC](https://github.com/vlachoudis/bCNC) is a free, open-source GRBL sender and CAM tool. It runs on Linux, macOS, and Windows and handles SVG/DXF import, toolpath generation, and machine control in one application.

Configuration files for this machine are in the [`bCNC/`](../bCNC/) folder.

---

## Installation

```bash
pip install bCNC
# or from source:
git clone https://github.com/vlachoudis/bCNC.git
cd bCNC
pip install -r requirements.txt
python bCNC.py
```

Requirements: Python 3.8+, Tkinter.

---

## Connecting to the Plotter

1. Connect a USB-serial adapter (3.3 V logic) to **J11** and plug it into the PC.
2. In bCNC: **File → Open Port**

| Setting | Value |
|---------|-------|
| Port | `/dev/ttyUSB0` (Linux) or `COM3` etc. (Windows) |
| Baud rate | `115200` |

3. Click **Open** and verify the connection banner in the terminal pane (grblHAL version string).

---

## Machine Configuration in bCNC

Open **Edit → Preferences → CNC** and set:

| Parameter | Value |
|-----------|-------|
| Controller | `GRBL` |
| Units | `mm` |
| Safe Z | `2` mm (pen raised height) |
| Feed rate (cut) | `1500` mm/min (start conservatively) |
| Feed rate (rapid) | `3000` mm/min |
| Spindle speed | Not used (solenoid, not spindle) |

---

## Pen Lift — Laser Mode

bCNC does not have a dedicated Pen plugin. The pen solenoid is controlled through **GRBL laser mode** (`$32=1`), which is already enabled on this machine. In laser mode, GRBL maps `M3`/`M5` (spindle on/off) directly to the solenoid output.

When importing SVG or DXF files, bCNC generates Z-axis moves (Z raises and lowers between cuts). To convert these to pen-lift commands:

1. Open **Edit → Preferences → CNC** and set **Laser** checkbox **on** — this tells bCNC to emit `M3`/`M5` instead of Z moves.
2. Alternatively, leave Z moves in the G-code: because `$132 Z max travel = 5 mm` and `$122 Z acceleration = 10 mm/s²`, GRBL will still execute Z moves, and grblHAL maps Z-axis motion to the solenoid output on this board.

Either way, confirm the pen lifts by jogging: type `M3 S1000` in the terminal pane — pen should lower. Type `M5` — pen should raise.

---

## Importing and Plotting Files

### From SVG

1. **File → Import → SVG** — select your SVG file.
2. Verify the preview in the 3D view: the paths should fit within the A4 working area (210 × 297 mm).
3. Set origin: jog the carriage to the desired start position and click **Set WCS Origin** (or `G92 X0 Y0`).
4. Load paper and click **Run** (or press `Ctrl+R`).

### From DXF

1. **File → Import → DXF** — select your DXF file (e.g., `media/Vector_gfx/grbl_logo_final_a4.dxf`).
2. Proceed as for SVG above.

### From G-code

Pre-generated `.nc` or `.gcode` files can be opened directly with **File → Open**.

---

## Homing and Work Coordinates

The X-axis has two optical endstops:
- **Left endstop** (PC8): X home position (pen at left plate).
- **Right endstop** (PC9): X maximum limit.

There is **no Y-axis endstop**. The paper feed does not have an automatic home position — insert paper and set Y=0 manually before each plot.

### Homing sequence

1. Ensure paper is loaded and the pen is installed.
2. In bCNC terminal, type `$H` to run the homing cycle. The carriage moves left until it triggers the endstop, then backs off.
3. Set Y work origin manually: advance paper to the desired start position and type `G92 Y0`.

---

## Pen Holder Tips

- The collet chuck accepts pens/markers/knives with shaft diameters **up to 11.5 mm**.
- Standard fine-liner pens (0.1–0.5 mm tip, 4–5 mm body) work well.
- Pen pressure is controlled by the solenoid hold PWM (25–45 % duty cycle from the firmware). If lines are too faint or paper tears, the solenoid force can be tuned via GRBL spindle parameters in grblHAL.
- Two backup pen bores are available on the upper carriage body.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Carriage does not move | Motors disabled or steps/mm wrong | Check `$$` settings; verify J1 power |
| Lines are skewed / shifted | Steps/mm incorrect | Calibrate `$100` / `$101` |
| Pen does not lift | Solenoid not triggered | Test with `M3 S1000` / `M5` in terminal; check J4 wiring |
| Paper jams / tears | Feed rate too high or roller too tight | Lower `$111`; check Y motor spring tension |
| bCNC won't connect | Wrong port or baud rate | Check device manager / `ls /dev/ttyUSB*`; try 115200 and 38400 |
| ALARM:1 after homing | Endstop wiring / polarity | Verify J8 pinout; check `$5` (limit pin invert) |
