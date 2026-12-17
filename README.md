# Telwin Maxmig 180/2 control board: reverse-engineered schematic and repair notes

A full reverse-engineered schematic, parts list and fault-finding guide for the wire-feed and spot-timer control board of the **Telwin Maxmig 180/2** MIG/MAG welder. Telwin does not publish a schematic for this board; the only published drawing is the machine wiring diagram, which shows the board as a black box (block A1, connector X1). Every connection on the board was traced by continuity and photo overlay, and every active part on the motor drive was bench-tested.

**Status:** schematic complete (every connection traced). The board came in with a dead wire feed, every part on the motor drive tested good, and the board appeared to work on the bench after reflowing the connector pins and the power-stage joints. The in-machine confirmation is still pending.

> [!WARNING]
> In the machine wiring the welding rectifier's positive output (G1+) is tied to the hot side of the 24 V AC control transformer. X1-1, X1-5 and the welding output therefore ride on AC. Measure with a meter or an isolated scope, and never clip an earthed scope ground to them.

## Contents

- [The board](#the-board)
    - [Photos](#photos)
    - [Schematic](#schematic)
    - [What it does](#what-it-does)
    - [X1 connector](#x1-connector)
- [The repair](#the-repair)
- [Documentation](#documentation)
- [Licence](#licence)

## The board

A single-sided board: there is no copper on the component side, and wire links (J1, J2 and others) carry the crossings. Everything runs from two supplies: the 24 V AC control transformer (TC1), reached only through the contactor and gas-valve coils, and the main welding rectifier (G1), which powers the wire-feed motor. The front-panel pots P1 (wire speed) and P2 (spot time) are mounted on the board.

The machine wiring diagram used for the X1 side is Telwin F20076B, found in the Telwin instructions for the Supermig 185/195 (9.0051-2-180900), as posted on the [mig-welding.co.uk forum](https://www.mig-welding.co.uk/forum/attachments/2019-11-05-09_56_25-instructions-for-models_-supermig185-195_9-0051-2-180900-supermig-pdf-webp.199029/). It is Telwin's drawing and is not reproduced here. The Supermig machine wiring is very close to the Maxmig 180/2's, with small differences: for example, the Supermig has an S1 microswitch in series with the wire-feed motor, which the Maxmig 180/2 does not. The schematic follows the Supermig diagram and marks S1 as Supermig only.

### Photos

<p align="center"><img src="docs/images/board-component-side.jpeg" alt="Component side of the control board: UC3842 at top right, the two panel pots at the top edge, the 8-way X1 connector at the bottom left, the BUV46 power transistor at the bottom centre and the metal-can transistors T1 to T7." width="520"></p>

<p align="center"><img src="docs/images/board-track-side.jpeg" alt="Track side of the same board, backlit so the copper shows dark against the green substrate." width="520"></p>

### Schematic

<p align="center"><a href="docs/images/control-board-schematic.png"><img src="docs/images/control-board-schematic.png" alt="Reverse-engineered schematic in five panels: A, machine wiring to X1; B, contactor and gas switch (SCR in a diode bridge); C, UC3842 PWM controller; D, motor power stage (BUV46 Darlington chopper with snubbers); E, trigger, SW+ supply switch and spot timer." width="760"></a></p>

Click the image for full size. The editable source is [docs/diagrams/control-board-schematic.drawio](docs/diagrams/control-board-schematic.drawio) (open it in [draw.io](https://www.drawio.com/)). Named flags are nets: every flag with the same name is the same node.

### What it does

The board takes the torch trigger, switches the main contactor (K1) and the gas valve (YV1), runs the wire-feed DC motor (M2) from a PWM chopper, and times the spot or stitch weld. In short:

- **Contactor and gas switch.** A TIC116M SCR across the DC side of a 1N4004 bridge switches the K1/YV1 coils full-wave from the 24 V AC supply.
- **Motor drive.** A UC3842 current-mode PWM controller, running at about 1.15 kHz, drives a BUV46 high-side chopper through a 2N3440/2N5416 level shifter and a 2N3440 Darlington driver. The motor runs from the welding rectifier, so it only has power once the contactor has closed.
- **Speed loop.** The filtered motor voltage, scaled by P1, feeds the UC3842 error amplifier, so P1 sets the motor voltage and therefore the wire speed.
- **Trigger and spot timer.** The trigger line, which carries 24 V AC while the trigger is held, charges two rectified rails that switch on the supply to the controller and the SCR gate (SW+). An RC timer set by P2 ends the spot unless the front-panel TIMER switch disables it.

[docs/circuit-description.md](docs/circuit-description.md) describes each block net by net, with the UC3842 pin table and the derived figures.

### X1 connector

| Pin | Connects to | Function |
|---|---|---|
| 1 | G1 − (welding rectifier) | motor bus negative and current-sense return |
| 2 | K1/YV1 coil low side | the board pulls it to 0 V to energise the contactor and gas valve |
| 3 | TC1 0 V | control supply return; not joined to X1-1 on the board |
| 4 | M2 − (through the S1 microswitch on the Supermig) | motor negative return |
| 5 | G1 + (welding rectifier) | motor bus positive (chopper input) |
| 6 | none | not connected |
| 7 | torch trigger SB (via X3); its other side is G1+ | start input: the trigger shorts X1-7 to G1+ |
| 8 | M2 + | PWM motor output |

## The repair

The machine fired the contactor and the gas valve on trigger, but the wire-feed motor did not run. The motor itself and the BUV46 tested good. Tracing the board and testing each part on the motor drive found no failed component: the UC3842 started and switched correctly on a bench supply, all transistors, diodes, resistors and the reservoir capacitors measured in range. The X1 pins, the current-sense resistor R4, the BUV46 and the bus capacitor C4 were reflowed, after which the board appeared to work. The working hypothesis is a cracked or cold joint, which is plausible on a machine that gets carried around.

[docs/fault-finding.md](docs/fault-finding.md) has the test results, the bench-test setup, including the connection that shorts a stiff AC supply, and an ordered check list for the same symptom.

## Documentation

| Page | Covers |
|---|---|
| [docs/circuit-description.md](docs/circuit-description.md) | Each functional block net by net, the UC3842 pin table, two supplies, derived figures (oscillator, current limit, speed clamp, spot time) |
| [docs/bom.md](docs/bom.md) | Full parts list with values and markings, and datasheet links |
| [docs/fault-finding.md](docs/fault-finding.md) | The "contactor and gas work, wire does not feed" symptom: what was tested, bench-test setup, in-machine readings and how to read them |
| [docs/reverse-engineering.md](docs/reverse-engineering.md) | How the board was traced from photos and continuity checks, and the traps found on the way |

## Licence

This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (full text in [LICENSE](LICENSE), summary in [NOTICE](NOTICE)).

- **Allowed:** use, copy, modify and share it for non-commercial purposes, including repairing your own or someone else's machine.
- **Required:** credit the author, and release adaptations under the same licence.
- **Not allowed without written permission:** commercial use, such as selling the schematic or a repair guide built on it.

Telwin, Maxmig and Supermig are names of their owner, used here only to identify the equipment. This is an independent reverse-engineering effort with no connection to Telwin. Work on welding equipment at your own risk.
