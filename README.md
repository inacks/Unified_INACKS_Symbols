# INACKS symbol library for KiCad

KiCad symbols of the [INACKS](https://www.inacks.com) chips and modules, with the footprints and the 3D models of the modules.

---

## Contents

| Symbol | Product |
|---|---|
| IS3710 | I2C DMX512 Receiver |
| IS3715 | I2C DMX512 Controller |
| IS3720 | I2C RDM Responder |
| IS3725 | I2C RDM Controller |
| IS3750 | I2C Addressable LED Controller |
| IS3751 | DMX to Addressable LED Converter |
| IS3752 | Multiple I2C Addressable LED Controller |
| IS4310 | I2C Modbus RTU Slave |
| IS4320 | I2C Modbus RTU Master |
| IS4350 | I2C Modbus TCP/IP Server |
| IS4350-M1 | I2C Modbus TCP/IP Server module |
| IS4412-M1 | 2-wire 4-20 mA Current Loop Transmitter module |
| IS4413-M1 | I2C 4-20 mA Current Loop Transmitter module |
| IS4420-M1 | I2C 4-20 mA Current Loop Receiver module |

- `Unified_INACKS_Symbols.kicad_sym`: the symbols.
- `Unified_INACKS_Footprints.pretty`: the footprints of the modules (the -M1 products). The chips use the standard footprints of KiCad.
- `3D Models`: the 3D models of the IS4350-M1, IS4413-M1 and IS4420-M1.

---

## How to Install It

The library needs **KiCad 10** or later.

1. Download this repository: **Code**, **Download ZIP**. Unzip it and rename the folder to `Unified_INACKS_Symbols`.
2. In KiCad, open **Preferences**, **Manage Symbol Libraries** and add `Unified_INACKS_Symbols.kicad_sym`.
3. Only for the modules: open **Preferences**, **Manage Footprint Libraries** and add the folder `Unified_INACKS_Footprints.pretty` with the nickname `Unified_INACKS_Footprints`, because the symbols use this name.
4. Only for the 3D models: open **Preferences**, **Configure Paths** and add `LIB_UNIFIED` with the folder that contains `Unified_INACKS_Symbols`.

---

## More Info

- [INACKS website](https://www.inacks.com): datasheets and purchase
