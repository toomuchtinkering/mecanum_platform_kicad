# Mecanum platform: controller board (KiCad)

The KiCad design of the controller board of a small mecanum-wheel robot. One board carries an
ESP32-C3 and four TMC2209 stepper motor drivers. It replaced the stack of the second prototype: an
Arduino Mega, a shield, four plug-in motor drivers and a Bluetooth module.

This is revision 2.1, the board on the robot.

![The controller board, revision 2.1, in KiCad's 3D view](docs/board_rev2.1.png)

[![One Board for Everything](https://img.youtube.com/vi/D8ALRND-1RY/maxresdefault.jpg)](https://youtu.be/D8ALRND-1RY)

**Video:** [One Board for Everything](https://youtu.be/D8ALRND-1RY) on YouTube, the third video of a series on
this robot: how the board is laid out, the power supply, the ESP32-C3, the motor drivers, soldering it,
and what changed between the revisions.

## The board

- 99 × 59 mm, four copper layers: a solid ground plane, a layer for the supply voltages, and signals
  on the two outer layers. All parts are on the top side, so the board can be soldered on a hot
  plate in one go.
- Power: a three-cell lithium battery on an XT60 connector, the main switch on a second XT60, and a
  third XT60 marked "Power Out". Two small linear regulators (TLV767, 2 × 2 mm) make 5 V and then
  3.3 V. The board also runs from USB-C, and a small circuit switches the USB supply off when the
  battery is connected.
- Controller: an ESP32-C3-WROOM-02 module with its own antenna. All 15 of its usable pins are taken.
- USB: a CP2102N USB-to-serial chip. Two transistors reset the ESP32 and start its download mode,
  so new firmware goes on without pressing the buttons.
- Motor drivers: four TMC2209 on one serial line, addresses 0 to 3. The firmware sets the motor
  current and the microsteps and reads back each driver's status. A trimmer per driver sets the
  current as a fallback.
- CAN: a TJA1051 transceiver. It is tested, but the robot's firmware does not use it yet.

## Opening it

KiCad 10 or newer. Open `MotionSystemController.kicad_pro`. The schematic has four sheets:
`MotionSystemController.kicad_sch` (the top sheet), `ESP32-C3_WROOM-02.kicad_sch`,
`stepper_motor_controller.kicad_sch` and `CAN_Bus.kicad_sch`.

Parts that are not in KiCad's own libraries are in `Library/`, with their 3D models. They come
from SnapMagic Search, Ultra Librarian, Molex and KiCad's library, and keep their own licences,
which [Library/README.md](Library/README.md) lists.

## Production

`production/rev2.1/` holds the files revision 2.1 was ordered with: Gerbers and drill files in a
zip, the bill of materials, the placement file and the IPC netlist, written by the Fabrication
Toolkit plugin. [production/README.md](production/README.md) lists the order settings.

## Revisions

There were three revisions. The changes were small fixes.

- **Rev 01:** the first board. When the ESP32-C3 starts, it reads a few of its pins to decide
  whether to run the firmware or to wait for new firmware. One of these pins is also the step pin
  of motor 4, and the driver pulls it low, so the chip could not start its download mode properly.
  A pull-up resistor soldered on by hand fixed it.
- **Rev 02:** the pull-up resistor is on the board.
- **Rev 2.1:** each configuration pin of the USB-C connector has its own resistor. In Rev 02 both
  pins shared one.

The design and production files here are those of revision 2.1.

## The rest of the robot

The printed parts and the assemblies of the robot are a FreeCAD model in
<https://github.com/toomuchtinkering/mecanum_platform_cad>.

## Licence

The board design is licensed under the CERN Open Hardware Licence Version 2 - Permissive
(CERN-OHL-P-2.0), see [LICENSE](LICENSE). The files in `Library/` keep their own licences, which
[Library/README.md](Library/README.md) lists.
