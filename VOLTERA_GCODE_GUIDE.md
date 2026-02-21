# Voltera V-One: Custom Marlin Firmware – G-Code Reference & Drill Guide

> **Purpose:** This document explains how the customized Marlin firmware on the Voltera V-One works, lists every available command, and describes how to convert standard CNC drill G-code into Voltera-compatible commands.

---

## Table of Contents

1. [Connection & Basics](#1-connection--basics)
2. [Command Families Overview](#2-command-families-overview)
3. [G-Commands (Standard-ish G-Code)](#3-g-commands)
4. [M-Commands (Machine / Configuration)](#4-m-commands)
5. [V-Commands (Voltera Smart Commands)](#5-v-commands)
6. [D-Commands (Diagnostics / Debug)](#6-d-commands)
7. [I-Commands (Internal / Calibration)](#7-i-commands)
8. [Coordinate System & Axis Limits](#8-coordinate-system--axis-limits)
9. [Tool System](#9-tool-system)
10. [Drill Operation Workflow](#10-drill-operation-workflow)
11. [Standard G-Code → Voltera Mapping](#11-standard-g-code--voltera-mapping)
12. [Python Converter Usage](#12-python-converter-usage)

---

## 1. Connection & Basics

| Parameter   | Value                         |
|-------------|-------------------------------|
| Baud rate   | **250000**                    |
| Serial port | USB serial (e.g. `/dev/tty.usbserial-V1_...`) |
| Protocol    | Line-based ASCII, each line is one command |
| Response    | `ok` on success, `error:` on failure |

After connecting, the firmware outputs startup information (firmware version, serial number, endstop status) and then prints `ready`.

---

## 2. Command Families Overview

The firmware supports **5 command families**:

| Prefix | Name        | Purpose                                                     |
|--------|-------------|-------------------------------------------------------------|
| `G`    | G-Code      | Basic movement (G0/G1), arcs (G2/G3), homing (G28), coordinates (G90/G91/G92) |
| `M`    | M-Code      | Motors, temperature, configuration, EEPROM, LEDs            |
| `V`    | V-Code      | **Voltera smart commands** – auto-home, auto-calibrate, tool management, drill control |
| `D`    | D-Code      | Diagnostics, debugging, pin sampling                        |
| `I`    | I-Code      | Internal calibration & burn-in                              |

**Key insight:** G-commands are "dumb" – they do NOT auto-home or auto-calibrate. V-commands are "smart" – they automatically home, calibrate the tool, etc. if needed. **For drill operations, always use V-commands.**

---

## 3. G-Commands

| Command | Description                                          | Example                          |
|---------|------------------------------------------------------|----------------------------------|
| `G0` / `G1` | Linear move to position (X, Y, Z, E) at feedrate F (mm/min) | `G1 X10 Y20 Z3 F3000`         |
| `G2`    | Clockwise arc (I, J = center offset)                | `G2 X10 Y10 I5 J0 F1000`       |
| `G3`    | Counter-clockwise arc                                | `G3 X10 Y10 I5 J0 F1000`       |
| `G4`    | Dwell / pause                                        | `G4 S2` (2 seconds) or `G4 P500` (500ms) |
| `G28`   | Home axes (Z goes to top, then XY)                   | `G28` or `G28 X Y`             |
| `G90`   | Set absolute coordinate mode                         | `G90`                            |
| `G91`   | Set relative coordinate mode                         | `G91`                            |
| `G92`   | Set current position to given values                 | `G92 X0 Y0 Z0`                  |

> **Warning:** G0/G1 do NOT check if the machine is homed. Use V-commands for safe operation.

---

## 4. M-Commands

### Utilities
| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `M400`  | Wait for all moves to finish (synchronize)           | `M400`                        |
| `M93`   | Manually control RGB LEDs                            | `M93 R255 G0 B0` (red)       |

### Temperature
| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `M105`  | Read current bed temperature                         | `M105`                        |
| `M140`  | Set bed target temperature                           | `M140 S60`                    |
| `M141`  | Append to heating profile                            | `M141 T200 D60`               |
| `M142`  | Stop heating, discard profile                        | `M142`                        |
| `M190`  | Wait for bed to reach temperature                    | `M190 S60`                    |

### Status
| Command | Description                                          |
|---------|------------------------------------------------------|
| `M114`  | Output current position, buffer, homing state        |
| `M115`  | Output firmware version                              |
| `M119`  | Output all endstop/limit switch states               |
| `M125`  | Output probe status                                  |

### Motors
| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `M17`   | Enable (power on) all stepper motors                 | `M17`                         |
| `M18`   | Disable motors (or set inactivity timeout)           | `M18` or `M18 S60`           |

### Configuration / EEPROM
| Command | Description                                          |
|---------|------------------------------------------------------|
| `M92`   | Set axis steps per unit                              |
| `M112`  | Quick stop (emergency)                               |
| `M201`  | Set max acceleration                                 |
| `M203`  | Set max feedrate                                     |
| `M204`  | Set default acceleration                             |
| `M205`  | Advanced settings (jerk, segment time, etc.)         |
| `M500`  | Write configuration to EEPROM                        |
| `M501`  | Read (reset) configuration from EEPROM               |
| `M502`  | Revert to factory defaults                           |
| `M503`  | Print current configuration                          |

---

## 5. V-Commands

### Movement (Smart – auto-homes/calibrates if needed)

| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `V0`    | Output movement status                               | `V0`                          |
| `V1`    | Absolute move (X, Y, Z absolute; E relative)        | `V1 X50 Y60 Z3 F6000`        |
| `V2`    | Relative move                                        | `V2 X5 Y-3 Z1 F3000`         |
| `V3`    | Move until limit switch triggers                     | `V3 Z` (raise to top) or `V3 -Z` (lower to bottom) |
| `V5`    | Raise, home XY, reset tool preparations              | `V5`                          |

### Location (Smart Positioning)

| Command | Description                                          |
|---------|------------------------------------------------------|
| `V51`   | Raise to soft max (does not hit endstop)             |
| `V52`   | Raise to soft max then go to X=0, Y=0 (park)        |
| `V53`   | Go to z-switch position                              |
| `V54`   | Go to xy-positioner                                  |

### Tool Management

| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `V100`  | Output tool status (type, version, prepared, speeds) | `V100`                        |
| `V101`  | Attach/detach tool                                   | See below                     |
| `V101 P`| Attach **Probe**                                     | `V101 P`                      |
| `V101 R`| Attach **Drill**                                     | `V101 R`                      |
| `V101 D`| Attach **Dispenser**                                 | `V101 D`                      |
| `V101`  | Detach tool (set to None)                            | `V101`                        |
| `V101 D2`| Attach **Smart Dispenser**                          | `V101 D2`                     |

> Add `F` to force-attach (disable auto-detection): `V101 RF`

### Dispenser
| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `V102`  | Set dispense height                                  | `V102 Z0.140`                 |

### Probe
| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `V4`    | Probe at current XY position                         | `V4 R1`                       |
| `V201`  | Enable/disable height safety                         | `V201 E1` / `V201 E0`        |
| `V211`  | Probe hole with diameter D at X,Y                    | `V211 D1.0 X10 Y20`          |

### Drill ⚡

| Command | Description                                          | Example                       |
|---------|------------------------------------------------------|-------------------------------|
| `V110`  | **Set drill rotation speed** (0-100%)                | `V110 R100` (full speed)      |
| `V110 R0` | **Stop drill**                                     | `V110 R0`                     |

> **Important:** `V110` requires the drill to be attached (`V101 R` first or auto-detected). The R value is a **percentage** (0–100). Values > 100 produce an error.

---

## 6. D-Commands (Diagnostics)

| Command | Description                                          |
|---------|------------------------------------------------------|
| `D1`    | Toggle debug logging on/off                          |
| `D2`    | Output detailed machine status                       |
| `D3`    | Toggle voltage logging                               |
| `D5`    | Stop/resume stepper (`D5 E0` = stop, `D5 E1` = resume) |
| `D101`  | Force tool prepare-to-move                           |
| `D102`  | Run homing sequence                                  |
| `D106`  | Sample pin values                                    |

---

## 7. I-Commands (Internal)

| Command | Description                                          |
|---------|------------------------------------------------------|
| `I1`    | Reset calibration positions to defaults              |
| `I2`    | Calibrate z-switch and xy-positioner positions       |
| `I3`    | Run burn-in sequence                                 |

---

## 8. Coordinate System & Axis Limits

| Axis | Min   | Max   | Unit | Notes                                |
|------|-------|-------|------|--------------------------------------|
| X    | 0     | 128   | mm   | Right endstop = home (X min)         |
| Y    | 0     | 157   | mm   | Back endstop = home (Y min)          |
| Z    | -6    | 22    | mm   | Top endstop = Z max; Z-switch = Z min |
| E    | —     | 20    | mm   | Extruder axis (relative by default)  |

**After homing:** X=0, Y=0 are the homed positions. Z is homed to top (~22 mm) and calibrated via the z-switch.

**Feedrates:** Specified in **mm/min** for G-code, and also in mm/min for V-commands (the `F` parameter). Max XY speed ≈ 5700 mm/min (95 mm/s). Max Z speed ≈ 200 mm/min.

---

## 9. Tool System

The Voltera V-One has an automatic tool detection system. The firmware recognizes:

| Tool             | Attach Command | Description                           |
|------------------|----------------|---------------------------------------|
| **None**         | `V101`         | No tool, default state                |
| **Probe**        | `V101 P`       | For measuring, probing PCBs           |
| **Drill**        | `V101 R`       | Rotary drill for through-hole drilling|
| **Dispenser**    | `V101 D`       | For dispensing solder paste / ink      |
| **Smart Dispenser** | `V101 D2`   | Advanced dispenser                    |

When a V-command involving movement is issued, the firmware automatically:
1. Detects which tool is attached (via the p-top pin voltage)
2. Homes all axes if not already homed
3. Calibrates the tool position using the xy-positioner and z-switch
4. Then executes the movement

---

## 10. Drill Operation Workflow

This is the recommended step-by-step procedure for drilling with the Voltera V-One:

### Prerequisites
- Mount the drill tool on the V-One
- Connect via serial at 250000 baud

### Step-by-step

```
; 1. Home and prepare (the V-command will auto-home/calibrate)
;    Simply issuing a V1 move will trigger the full preparation sequence.
;    OR explicitly home:
V5

; 2. The drill should be auto-detected. Verify:
V100

; 3. Move to a safe height above the work
V1 Z5 F200

; 4. Move to the first drill position (XY)
V1 X50 Y60 F6000

; 5. Start the drill at full speed
V110 R100

; 6. Wait for moves to complete
M400

; 7. Slowly descend to drilling depth
V1 Z-0.8 F20

; 8. Wait for drill to complete
M400

; 9. Retract to safe height
V1 Z3 F200

; 10. Move to next hole position
V1 X55 Y60 F6000

; 11. Drill again (repeat steps 7-9)
V1 Z-0.8 F20
M400
V1 Z3 F200

; 12. When done: stop the drill
V110 R0

; 13. Park the machine
V52
```

### Key Parameters to Tune

| Parameter                | Suggested Value | Notes                                    |
|--------------------------|----------------|------------------------------------------|
| Drill speed              | `R100` (100%)  | Maximum RPM                              |
| XY travel feedrate       | `F6000`        | Fast XY travel (100 mm/s)               |
| Z approach (fast)        | `F200`         | Approach to near surface                 |
| Z plunge (drilling)      | `F20`          | Slow plunge into material                |
| Safe Z height            | `Z3` to `Z5`  | Clearance above workpiece               |
| Drill depth              | `Z-0.5` to `Z-2` | Depends on PCB thickness & setup      |

### Important Notes

- **Z=0 is roughly the surface** after homing/calibration. Negative Z values go into the material.
- The actual Z=0 depends on the tool calibration. The firmware measures the distance between z-max and z-switch during preparation.
- Always use `M400` after a drilling move to ensure the move completes before continuing.
- The firmware has endstop protection – if a limit switch triggers unexpectedly, the move is aborted.

---

## 11. Standard G-Code → Voltera Mapping

Here is how common standard CNC G-code commands map to Voltera commands:

| Standard G-Code          | Voltera Equivalent         | Notes                                |
|--------------------------|---------------------------|--------------------------------------|
| `G90`                    | *(supported natively)*     | Absolute mode works in G-commands    |
| `G91`                    | *(supported natively)*     | Relative mode works in G-commands    |
| `G28`                    | `V5`                       | Home all axes (V5 is safer)          |
| `G0 X.. Y..`            | `V1 X.. Y.. F6000`        | Rapid XY travel                      |
| `G0 Z..`                | `V1 Z.. F200`             | Rapid Z travel                       |
| `G1 X.. Y.. Z.. F..`    | `V1 X.. Y.. Z.. F..`      | Linear interpolation move            |
| `S5000 M3` (spindle on)  | `V110 R100`               | Start drill at 100%                  |
| `M5` (spindle off)       | `V110 R0`                 | Stop drill                           |
| `M3 S..` (spindle speed) | `V110 R..`                | Map S(0-max) → R(0-100)             |
| `T3 M6` (tool change)    | *(ignored or V101 R)*      | Drill assumed already mounted        |
| `M7` / `M8` (coolant)    | *(ignored)*                | No coolant system                    |
| `M9` (coolant off)       | *(ignored)*                | No coolant system                    |
| `G54` (work offset)      | `G92 X.. Y..`              | Set work coordinate origin           |
| `M30` (program end)      | `V110 R0` + `V52`          | Stop drill + park                    |
| `G17` (XY plane)         | *(default, ignored)*       | Always XY plane                      |
| `G21` (metric)           | *(default, always mm)*     | Always millimeters                   |

---

## 12. Python Converter Usage

A Python converter script (`voltera_gcode_converter.py`) is provided in this repository. It reads standard CNC drill G-code (e.g. from Fusion 360, FlatCAM, KiCad) and outputs Voltera-compatible V-code.

### Usage

```bash
python3 voltera_gcode_converter.py input.gcode -o output_voltera.gcode
```

### Options

| Flag               | Description                                    | Default     |
|--------------------|------------------------------------------------|-------------|
| `-o`, `--output`   | Output file path                               | stdout      |
| `--safe-z`         | Safe Z height for travel moves (mm)            | `3.0`       |
| `--drill-depth`    | Z depth for drilling (mm, negative = into PCB) | `-2.0`      |
| `--xy-feed`        | XY rapid travel feedrate (mm/min)              | `6000`      |
| `--z-approach-feed`| Z fast approach feedrate (mm/min)              | `200`       |
| `--z-plunge-feed`  | Z drilling plunge feedrate (mm/min)            | `60`        |
| `--drill-speed`    | Drill rotation speed (0-100%)                  | `100`       |
| `--x-offset`       | X offset to shift all coordinates (mm)         | `0.0`       |
| `--y-offset`       | Y offset to shift all coordinates (mm)         | `0.0`       |

### Example

```bash
# Convert the 30x30 grid PCB drill file with offsets to center on the bed
python3 voltera_gcode_converter.py 30x30grid_pcb.gcode \
    -o drill_voltera.gcode \
    --x-offset 50 --y-offset 60 \
    --drill-depth -1.5 \
    --safe-z 3
```

This will generate a file that:
1. Homes and prepares the machine
2. Starts the drill
3. Drills each hole with safe Z retract between holes
4. Stops the drill
5. Parks the machine

---

## Appendix: Quick-Start Cheat Sheet

```
; Connect at 250000 baud, then:

; Check firmware version
M115

; Check endstop status
M119

; Check what tool is attached
V100

; Home everything (smart)
V5

; Start the drill
V110 R100

; Move to position and drill
V1 X50 Y60 Z3 F6000
V1 Z-1.5 F30
M400
V1 Z3 F200

; Stop drill and park
V110 R0
V52
```
