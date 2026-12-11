# ECU Interface PCB

KiCad PCB design for a reward-well/environmental setup controller for behavioral neuroscience experiments.

## Function

The board (100 x 100 mm) sits between a SpikeGadgets ECU and up to four [reward wells](https://github.com/NeuroACT-NCBS/Reward-well-PCB).

- **Controller:** a socketed Waveshare RP2350 CAN board (RZ1, Raspberry Pi Pico 2 compatible). GP8–GP12 are reserved for CAN.
- **ECU inputs:** six SMA inputs (J3, J5, J9, J10, J11, J15) with 10k pull-downs, buffered by a 74HC7014 Schmitt-trigger buffer (U3) at 3.3 V into Pico GP2–GP7. They are 3.3 V logic inputs: do not apply 5 V.
- **Reward wells:** two stacked USB-A connectors (J4, J8) give four ports, A–D. They are not USB data ports: each carries 5 V, the WS2812 data line for the well's lights, and the well's sound line.
  - Lights: Pico GPIO → 74AHCT125 level shifter (U1, 3.3 V to 5 V) → 330 Ω → WS2812 data.
  - Sound: Pico GPIO → AO3400A MOSFET (Q1–Q4), which pulls the sound line low to drive the well's buzzer or piezo.
- **Motors:** four TMC2209 SilentStepStick drivers (U4–U7) for reward-dispensing motors A–D on J6, J7, J13 and J14. Enable, direction and microstepping (jumpers JP1/JP2) are shared; each driver has its own STEP line.
- **Power:** 24 V in on J1/J2 (Molex Mini-Fit Jr), split into two branches, each with a resettable fuse and a TVS diode. One feeds an LM2596 buck regulator (U2) that makes 5 V for the wells, U1 and the Pico; the other feeds the motor drivers. The Pico is supplied through a Schottky diode (D3), so it can be flashed over its USB-C while the board is powered. There is no reverse-polarity protection. J12 breaks out the supply rails for probing.

The schematic carries design notes for each block.

## Requirements

- [KiCad](https://www.kicad.org/) 10.0+
- [NeuroACT-KiCad-libraries](https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries), installed as global libraries (see below)

## Setup

Clone this repository and the library repository:

```bash
git clone https://github.com/NeuroACT-NCBS/ECU-Interface-PCB.git
git clone https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries.git
```

Then add the library to KiCad as a global library:

1. In KiCad, open **Preferences → Manage Symbol Libraries**, choose the **Global Libraries** tab, and add `NeuroACT.kicad_sym` from the library clone with the nickname `NeuroACT`.
2. Open **Preferences → Manage Footprint Libraries**, choose the **Global Libraries** tab, and add the `NeuroACT.pretty` folder from the library clone with the nickname `NeuroACT`.
3. Open **Preferences → Configure Paths** and add a variable named `NEUROACT_LIBS` set to the library clone folder (the one containing `3D models/`). It is used to load the 3D models.
4. Restart KiCad and open `ECU-Interface-PCB.kicad_pro`.

See the [library README](https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries#installation-as-a-global-library) for details and for editing the global library tables directly.

## KiCad Plugins

- **Fabrication Toolkit** — for generating production Gerber files
- **Round Tracks** — configured via `.round-tracks-config`

## Manufacturing

Gerber and drill files are not kept in the repository. Export them into `prototypes/`, which git ignores:

1. In the PCB editor, open **File → Plot**. Choose Gerber and the layers F.Cu, B.Cu, F.Mask, B.Mask, F.Silkscreen, B.Silkscreen, F.Paste, B.Paste and Edge.Cuts. Tick **Check zone fills before plotting**, **Subtract soldermask from silkscreen** and **Use Protel filename extensions**.
2. Click **Generate Drill Files**: Excellon, millimetres, PTH and NPTH in one file.
3. Zip the Gerber files and the `.drl` file as `ECU-Interface-PCB-gerbers.zip` and upload that to the fab.

The tracks are rounded with Round Tracks and have teardrops (**Edit → Add Teardrops**). After any rerouting, run Round Tracks and then Add Teardrops again, and check DRC before plotting: rounding can pull a curve into a nearby pad.

`BOM.txt` lists the parts, plus the sockets and module that are ordered separately.

## License

CERN Open Hardware Licence Version 2 — see [LICENSE](LICENSE)
