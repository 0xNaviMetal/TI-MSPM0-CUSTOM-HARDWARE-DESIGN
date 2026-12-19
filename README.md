# TI-MSPM0-CUSTOM-HARDWARE-DESIGN

Custom PCB hardware design based on the Texas Instruments **MSPM0G3507** Arm Cortex-M0+ microcontroller, designed in KiCad following Phil's Lab's hardware design tutorial.

## Hardware Overview

| Subsystem | Component | Notes |
| --- | --- | --- |
| **MCU** | `MSPM0G3507SPTR` (`U5`) | Arm Cortex-M0+, `8MHz` crystal (`X1`) |
| **Power** | `SPX3819M5-L-3-3` (`U3`) | 3.3V LDO fed from USB-C (`J1`) |
| **USB ESD** | `USBLC6-2SC6` (`U2`) | USB 2.0 ESD protection |
| **USB-UART** | `CH340E` (`U4`) | USB-to-UART bridge with indicator LED (`D1`) |
| **Accelerometer** | `LIS2DH` (`U1`) | 3-axis accelerometer over I2C |
| **Debug** | `TC2030` (`J2`) | Tag-Connect ARM SWD header |

## 3D View

![3D PCB Render](ASSETS/4.png)

## Schematic

![Full Schematic](ASSETS/5.png)

## PCB Layout

### Combined Layers
![PCB Layout](ASSETS/2.png)

### Back & Signal Routing
![Back and Signal Routing](ASSETS/3.png)

### KiCad PCB Editor View
![KiCad PCB Editor](ASSETS/1.png)

## Repository Structure

```text
├── ASSETS/          # PCB renders, layout, and schematic screenshots
├── DATASHEETS/      # Component datasheets
├── FIRMWARE/        # Firmware source files
└── KICAD-FILES/     # KiCad project, schematic, PCB, BOM, and manufacturing outputs
    └── MFR/         # Gerbers, drill files, CPL, BOM, and MFR.zip
```

## Manufacturing & BOM

- **Gerbers, Drill, CPL & Archive:** `KICAD-FILES/MFR/` (`MFR.zip`, `*.gbr`, `*.drl`, `phils_mcu-all-pos.csv`, `phils_mcu.csv`)
- **BOM:** `KICAD-FILES/mspm0_mcu.csv`
- **Front Assembly PDF:** `KICAD-FILES/phils_mcu-Front.pdf`

## License

See [LICENSE](LICENSE).
