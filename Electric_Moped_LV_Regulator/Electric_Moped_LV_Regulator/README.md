# Electric Moped LV Regulator (KiCad)

Low-voltage power and lighting board for a gas-to-electric moped conversion, designed for my Oregon State University ECE senior design capstone. It steps the 76 V Li-ion traction pack down to 12 V and 5 V rails and switches the moped's lights and horn from the handlebar controls.

![Block diagram](docs/images/block_diagram.png)

## Specifications

| | |
|---|---|
| Input | 76 V nominal Li-ion pack (about 84 V fully charged) |
| 12 V rail | Synchronous buck, current-mode control, set point 12.08 V |
| 5 V rail | 2 A synchronous buck from the 12 V rail, set point 4.96 V |
| Switched outputs | 6 high-side channels: headlight, horn, tail, brake, left and right turn |
| Input protection | 5 A / 125 VDC fuse, 90 V TVS diode |
| Connectors | Phoenix terminal block (pack), Molex Micro-Fit 3.0 (handlebar, accessories, display) |

## Design

**12 V power stage.** A UCC38C45 current-mode PWM controller drives two 150 V IPB075N15N3 MOSFETs through a UCC27712 half-bridge gate driver. Switch current is sensed with a 1:100 current transformer and an 8.2 Ω burden resistor, which limits peak current to about 12 A. A 74HC14 Schmitt-trigger stage with RC-diode networks generates the high-side and low-side gate signals with dead time.

**Bias supply.** An MJD47 transistor and 11 V Zener form a linear start-up supply from the pack. Once the 12 V rail is up, a Schottky diode bootstraps the controller supply from the output, so the linear stage turns off and stops dissipating power.

**Soft start.** A PNP transistor clamps the error-amplifier output at power-up and releases it as a capacitor charges from the controller's 5 V reference.

**5 V rail.** A TPS54202 synchronous buck powers the logic, the turn-signal flasher and the display.

**Output switching.** Three BTS7008-2EPA dual high-side switches drive the loads from the 12 V rail. Handlebar switch inputs are divided down and RC-filtered. Turn signals are gated by a TLC555 flasher (about 1.5 Hz, roughly 90 flashes per minute) through a 74HC08 AND gate.

## Files

| Path | Contents |
|---|---|
| `hardware/senior design.kicad_pro` | KiCad 9 project (open this) |
| `hardware/power_stage.kicad_sch` | Input protection, MOSFETs, inductor, current sense |
| `hardware/controller.kicad_sch` | PWM controller, dead-time logic, gate driver |
| `hardware/bias.kicad_sch` | Start-up and bootstrap supply |
| `hardware/buck_5v.kicad_sch` | 5 V regulator |
| `hardware/outputs.kicad_sch` | High-side switches, flasher, turn-signal logic |
| `hardware/connectors.kicad_sch` | Pack, handlebar, accessory and display connectors |
| `docs/schematic.pdf` | Full schematic, all sheets |

## My role

I designed the LV regulator board schematic in KiCad and wrote the Regulator and Battery block design documentation for our five-person team.

## Status

Schematic complete (Rev A). Next: PCB layout, board bring-up and testing.
