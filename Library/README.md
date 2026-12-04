# Library

The parts that are not in KiCad's own libraries, with their 3D models. The project's library
tables (`sym-lib-table`, `fp-lib-table`) point here, and the board takes the 3D models from
`3D_Models/`.

These files are not covered by the board's CERN-OHL-P-2.0 licence; each keeps its own:

| File | Part | Source | Licence |
|---|---|---|---|
| `Symbols/XT60PW-M.kicad_sym` | AMASS XT60PW-M | [SnapMagic Search](https://www.snapeda.com/parts/XT60PW-M/AMASS/view-part/) (formerly SnapEDA) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Footprints/AMASS_XT60PW-M.kicad_mod` | AMASS XT60PW-M | [SnapMagic Search](https://www.snapeda.com/parts/XT60PW-M/AMASS/view-part/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `3D_Models/XT60PW-M--3DModel-STEP-269445.STEP` | AMASS XT60PW-M | [SnapMagic Search](https://www.snapeda.com/parts/XT60PW-M/AMASS/view-part/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Symbols/USB4105-GF-A-120.kicad_sym` | GCT USB4105-GF-A-120 | [SnapMagic Search](https://www.snapeda.com/parts/USB4105-GF-A-120/Global+Connector+Technology/view-part/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Footprints/GCT_USB4105-GF-A-120.kicad_mod` | GCT USB4105-GF-A-120 | [SnapMagic Search](https://www.snapeda.com/parts/USB4105-GF-A-120/Global+Connector+Technology/view-part/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `3D_Models/USB4105-GF-A-120.step` | GCT USB4105-GF-A-120 | [SnapMagic Search](https://www.snapeda.com/parts/USB4105-GF-A-120/Global+Connector+Technology/view-part/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Symbols/TL3305AF260QG.kicad_sym` | E-Switch TL3305AF260QG | [SnapMagic Search](https://www.snapeda.com/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Footprints/SW_TL3305AF260QG.kicad_mod` | E-Switch TL3305AF260QG | [SnapMagic Search](https://www.snapeda.com/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `3D_Models/TL3305AF260QG.step` | E-Switch TL3305AF260QG | [SnapMagic Search](https://www.snapeda.com/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Footprints/TRIM_TC33X-2-203E.kicad_mod` | Bourns TC33X-2-203E | [SnapMagic Search](https://www.snapeda.com/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `3D_Models/TC33X-2-203E.step` | Bourns TC33X-2-203E | [SnapMagic Search](https://www.snapeda.com/) | CC BY-SA 4.0 with the Design Exception 1.0 |
| `Symbols/TMC2209-LA.kicad_sym` | Analog Devices TMC2209-LA-T | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `Footprints/TMC2209_QFN28_5X5_3X8_EPAD_TRI.kicad_mod` | Analog Devices TMC2209-LA-T | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `3D_Models/TMC_2209_QFN28_5X5_3X8_EPAD_TRI.step` | Analog Devices TMC2209-LA-T | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `Symbols/SMBJ5.0A-TR.kicad_sym` | ST SMBJ5.0A-TR | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `Footprints/SMB_STM.kicad_mod` | ST SMBJ5.0A-TR | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `3D_Models/SMB_STM.step` | ST SMBJ5.0A-TR | [Ultra Librarian](https://www.ultralibrarian.com/) | Ultra Librarian End User Subscription Agreement |
| `Footprints/Molex_PicoBlade_53047-0310_1x03_P1.25mm_Vertical.kicad_mod` | Molex PicoBlade 53047-0310 | KiCad library, `Connector_Molex`, with its own 3D model path | CC BY-SA 4.0 with the KiCad libraries exception |
| `3D_Models/Molex_PicoBlade_1x03.STEP` | Molex PicoBlade 53047-0310 | Molex, from the [product page](https://www.molex.com/en-us/products/part-detail/530470310) | Copyright Molex |
| `Footprints/MountingHole_3.2mm.kicad_mod` | M3 mounting hole | KiCad library, `MountingHole:MountingHole_3.2mm_M3`, renamed | CC BY-SA 4.0 with the KiCad libraries exception |
| `Footprints/ESP32-C3-WROOM-02_custom.kicad_mod` | Espressif ESP32-C3-WROOM-02 | KiCad library, `RF_Module:ESP32-C3-WROOM-02`, modified for this board | CC BY-SA 4.0 with the KiCad libraries exception |

The licences:

- SnapMagic Search: <https://www.snapeda.com/about/terms/> and
  <https://support.snapmagic.com/en/articles/2957814-what-is-the-license-for-symbols-and-footprints>
- Ultra Librarian: its End User Subscription Agreement, shown when registering at
  <https://app.ultralibrarian.com/Account/Register>
- KiCad libraries: <https://www.kicad.org/libraries/license/>
- CC BY-SA 4.0: <https://creativecommons.org/licenses/by-sa/4.0/>

## What is not published

Only the library files the board uses are published. The files of other parts and the
manufacturers' datasheets are not.
