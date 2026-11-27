# Hackpad

A 4-key macropad I designed in **KiCad**: the schematic, the PCB layout and a full 3D model of the assembled board.

## Hardware

| Part | Qty | Notes |
|---|---|---|
| Seeed **XIAO RP2040** | 1 | Microcontroller, through-hole (DIP) footprint |
| Mechanical key switches | 4 | One per key, each wired straight to a GPIO pin (no matrix) |
| **SK6812 MINI** RGB LEDs | 2 | Addressable underglow |

## Files

| File | What it is |
|---|---|
| `Macropad.kicad_sch` | Schematic |
| `Macropad.kicad_pcb` | PCB layout |
| `Macropad.kicad_pro`, `Macropad.kicad_prl` | KiCad project files |
| `Hackpad_Full.step` | 3D model of the full assembly (opens in Fusion 360, FreeCAD, etc.) |

## Opening it

Install [KiCad](https://www.kicad.org/) 9 or newer and open `Macropad.kicad_pro`.
