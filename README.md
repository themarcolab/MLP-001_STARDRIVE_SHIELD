<div align="center">

# ⚡ STARDRIVE SHIELD

**MLP-001 · A three-phase BLDC / PMSM motor-driver shield for STM32 Nucleo-64 boards**

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)
![Layers](https://img.shields.io/badge/PCB-4%20layers-2E7D32)
![Size](https://img.shields.io/badge/Size-98%20×%20101%20mm-555)
![Supply](https://img.shields.io/badge/Supply-24%20V-E53935)
![Revision](https://img.shields.io/badge/Rev-1.0-orange)
![Nucleo](https://img.shields.io/badge/STM32-NUCLEO--G474RE%20%7C%20NUCLEO--F446RE-03234B?logo=stmicroelectronics&logoColor=white)

<img src="TPD/Render/TOP.png" alt="Stardrive Shield – top render" width="48%"/>
<img src="TPD/Render/BOT.png" alt="Stardrive Shield – bottom render" width="48%"/>

*Designed by Marco Mascolini — [Marco's LAB](https://github.com/themarcolab)*

</div>

---

## Overview

**Stardrive Shield** plugs straight onto the Morpho connectors of an STM32 **Nucleo-64** board and turns it into a complete three-phase motor controller. It is built around the TI **DRV8323RS** smart gate driver, runs from a **24 V** battery, drives six 60 V N-channel MOSFETs, and gives the MCU everything it needs for field-oriented control (FOC) or six-step commutation: per-phase current and voltage sensing, Hall-sensor inputs, temperature inputs, a throttle, CAN-FD, SPI, I²C and an RGB status LED.

The board is pin-compatible with both the **NUCLEO-G474RE** and the **NUCLEO-F446RE**. Signals were routed to pins with the same (or equivalent) function on both boards, so only firmware configuration differs.

## Key features

| Area | Details |
|---|---|
| **Supply voltage** | **24 V** nominal battery input |
| **Gate driver** | TI **DRV8323RS** – 3× half-bridge gate driver, SPI-configurable, with integrated buck regulator and fault reporting (`nFAULT`, `ENABLE`) |
| **Power stage** | 6× Infineon **BSZ099N06LS5** (60 V, OptiMOS™ 5) in three half-bridges; reinforced copper on the motor-phase paths |
| **Current sensing** | 3× TI **INA241A3** precision current-sense amplifiers on **1 mΩ** in-phase shunts, bidirectional (mid-rail reference) |
| **Voltage sensing** | Per-phase voltage dividers (56 k / 3k3) for BEMF / sensorless estimation |
| **Bulk input** | 4× 220 µF / 63 V electrolytics + 4× 4.7 µF / 100 V ceramics per half-bridge, **SMAJ26A** TVS on the battery input |
| **On-board rails** | +5 V from the DRV8323 buck converter, +3.3 V from an **LD1117S33** LDO (powers the shield and can feed the Nucleo) |
| **Feedback** | 3-channel Hall sensor connector (3.3 V / 5 V selectable via solder jumper) + motor-temperature input |
| **Thermal** | 3× NTC temperature inputs (`TEMP1…3`) |
| **User input** | On-board potentiometer as throttle (`THROTTLE`) |
| **Communication** | CAN-FD via TI **TCAN3413** (120 Ω split termination), external SPI and I²C connectors |
| **Protection** | ESD/TVS protection on all external connectors (RClamp, PESD2CANFD) |
| **Status** | RGB LED driven by MOSFETs + power-good LED |
| **Test** | Test points on every gate and switch node |

## Block diagram

```
                        ┌───────────────────────────┐
   Battery  ──► TVS ──► │  Bulk caps  ──► +BATT     │
                        └─────────────┬─────────────┘
                                      │
          ┌───────────────────────────▼──────────────────────────┐
          │                  DRV8323RS gate driver               │
  SPI ◄──►│  SPI config · nFAULT · ENABLE · Buck (+5 V)          │
  PWM ───►│  INHx / INLx                                          │
          └──────┬─────────────────┬─────────────────┬────────────┘
                 │                 │                 │
          ┌──────▼─────┐    ┌──────▼─────┐    ┌──────▼─────┐
          │ Half-Bridge│    │ Half-Bridge│    │ Half-Bridge│
          │     A      │    │     B      │    │     C      │
          │ 2× MOSFET  │    │ 2× MOSFET  │    │ 2× MOSFET  │
          │ 1 mΩ shunt │    │ 1 mΩ shunt │    │ 1 mΩ shunt │
          │ INA241 + V │    │ INA241 + V │    │ INA241 + V │
          └──────┬─────┘    └──────┬─────┘    └──────┬─────┘
                 ▼                 ▼                 ▼
              Phase A           Phase B           Phase C   ──►  Motor

   Nucleo-64 (G474RE / F446RE)  ◄── Morpho ──►  CAN · SPI · I²C · Hall · Temp · Throttle · RGB
```

## MCU interface

All signals go through the two 2×19 Morpho headers. The main peripheral groups are:

| Signal group | Function |
|---|---|
| `TIM1` CH1/CH1N … CH3/CH3N | Complementary PWM to the DRV8323RS (6-PWM mode) |
| `SPI1` | DRV8323RS configuration and status |
| `SPI3` | External SPI connector (e.g. encoder) |
| `I2C1` | External I²C connector |
| `CAN1` (TX/RX) | CAN-FD transceiver |
| `HALL.1…3` | Hall sensor inputs |
| `CURR1…3` | Phase current (analog) |
| `PH_VOLT1…3` | Phase voltage (analog) |
| `TEMP1…3`, `MOT_TEMP` | Temperature inputs (analog) |
| `THROTTLE` | Potentiometer (analog) |
| `nFAULT`, `ENABLE` | Gate-driver fault and enable |
| `LED_R/G/B` | RGB status LED |

> **Check the schematic for the exact pin mapping** – the Nucleo Morpho page includes the G474 and F446 pinouts side by side.

### Board-specific notes

- **NUCLEO-G474RE:** `PB8` (I2C1_SCL) is also `BOOT0`. Program the option bytes `nSWBOOT0 = 0` and `nBOOT0 = 1` (the default on Nucleo boards, but not on a bare chip – verify with STM32CubeProgrammer) before using I²C, or leave **JP7** open.
- **SPI1_SCK** shares `PA5` with the Nucleo user LED (LD2). If this matters for your application, check the Nucleo solder bridges and disconnect the LED.
- **JP2** lets the shield's +3.3 V rail feed the Nucleo.

## Repository structure

```
MLP-001_STARDRIVE_SHIELD/
├── MLP-001_STARDRIVE_SHIELD.kicad_pro   # KiCad project
├── MLP-001_STARDRIVE_SHIELD.kicad_sch   # Root schematic
├── MLP-001_STARDRIVE_SHIELD.kicad_pcb   # PCB layout
├── main.kicad_sch                       # Architecture / hierarchy
├── block_diagram.kicad_sch
├── NucleoMortphoConnectors.kicad_sch    # Nucleo Morpho interface
├── WireBoard_Connectors.kicad_sch       # Power, CAN, Hall, SPI, I²C, temp, LED
├── Inverter.kicad_sch                   # DRV8323RS + power rails
├── Half_Bridge.kicad_sch                # One half-bridge (instanced 3×)
├── TPDjob.kicad_jobset                  # KiCad jobset that generates the TPD outputs
├── Templates/                           # Marco's LAB drawing sheet templates
└── TPD/                                 # Technical production data
    ├── PDF/                             # Schematic and PCB PDFs
    ├── Render/                          # 3D renders (top / bottom)
    └── Fab/                             # Gerbers, ODB++, STEP model
```

## Schematic sheets

1. Front page
2. Architecture
3. Nucleo Morpho connectors
4. Wire-board connectors
5. Inverter (DRV8323RS, buck, LDO)
   - 5.1 / 5.2 / 5.3 Half-Bridge A, B, C

📄 Full schematic: [`TPD/PDF/MLP-001_STARDRIVE_SHIELD_SCH.pdf`](TPD/PDF/MLP-001_STARDRIVE_SHIELD_SCH.pdf)
📄 PCB drawing: [`TPD/PDF/MLP-001_STARDRIVE_SHIELD.pdf`](TPD/PDF/MLP-001_STARDRIVE_SHIELD.pdf)

## PCB

| Parameter | Value |
|---|---|
| Supply voltage | 24 V nominal |
| Dimensions | 98.05 × 101.05 mm |
| Layers | 4 (signal / plane / plane / signal) |
| Board thickness | ~1.6 mm |
| Mounting | Nucleo-64 Morpho headers (2× 2×19) |

## Manufacturing

Ready-to-order files are in [`TPD/Fab`](TPD/Fab):

- `Gerbers.zip` – Gerber + drill files, ready for upload to most PCB fabs
- `ODB++.zip` – ODB++ package
- `MLP-001_STARDRIVE_SHIELD.STEP` – 3D model for mechanical integration

To regenerate every output, open the project in KiCad and run the **`TPDjob.kicad_jobset`** jobset.

## Getting started

1. **Clone** the repository
   ```bash
   git clone https://github.com/themarcolab/MLP-001_STARDRIVE_SHIELD.git
   ```
2. **Open** `MLP-001_STARDRIVE_SHIELD.kicad_pro` with KiCad (version 10 or newer).
3. **Order** the PCB with the files in `TPD/Fab`.
4. **Mount** the shield on a NUCLEO-G474RE or NUCLEO-F446RE.
5. **Configure** the MCU (TIM1 complementary PWM with dead time, SPI1 for the DRV8323RS, ADC for currents/voltages) – e.g. with STM32CubeMX or the ST Motor Control SDK.

> ⚠️ **Safety:** this board switches high currents. Always power it from a current-limited supply for first tests, check the DRV8323RS fault status over SPI, and never touch the power stage while it is energized.

## Status

- [x] Schematic – Rev 1.0
- [x] PCB layout
- [x] Production files
- [ ] Prototype assembly and bring-up
- [ ] Example firmware

## Author

**Marco Mascolini** — Marco's LAB
GitHub: [@themarcolab](https://github.com/themarcolab)

## License

No license has been specified yet. Until one is added, all rights are reserved by the author.

---

<div align="center"><sub>Made with ❤️ and KiCad at Marco's LAB</sub></div>
