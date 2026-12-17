# Parts list

Read from the board's silkscreen and the parts themselves. Designators are the board's own; note that two different resistors are both marked **R25** (see [reverse-engineering.md](reverse-engineering.md)). Bench-test results for the parts that were checked are in [fault-finding.md](fault-finding.md).

## Semiconductors

| Ref | Part | Role |
|---|---|---|
| IC1 | UC3842 | current-mode PWM controller (motor drive) |
| T1 | 2N3440 | NPN 300 V, Darlington driver for T3 |
| T2 | 2N5416 | PNP 300 V, level shift to T1 |
| T3 | BUV46 | NPN power transistor, motor chopper (TO-220, at the bottom edge) |
| T4 | 2N5416 | PNP 300 V, SW+ supply switch |
| T5 | 2N3440 | NPN 300 V, PWM driver from UC3842 pin 6 |
| T6 | BC337 | NPN small-signal, spot-timer trip |
| T7 | 2N3440 | NPN 300 V, metal can at the left edge of the board |
| THY1 | TIC116M | SCR 600 V, contactor and gas-valve switch |

## Diodes

| Ref | Part | Type |
|---|---|---|
| D1 | PFR854 | fast-recovery rectifier, motor freewheel |
| D2 | BA159 | fast-recovery rectifier (1 A, 1000 V), T3 snubber |
| D3-D6 | 1N4004 | rectifier, coil-switch bridge |
| D7, D8 | 1N4004 | rectifier |
| D9 | BZX85C 24 V | zener 1.3 W, UC3842 VCC clamp |
| D10 | BZX55C 22 V | zener 0.5 W, speed clamp |
| D11-D14 | 1N4004 | rectifier, trigger-line rails and timer reset |
| D15 | BZX55C 3V3 | zener 0.5 W |
| D16 | 1N4004 | rectifier |

## Potentiometers

| Ref | Value | Role |
|---|---|---|
| P1 | 10 kΩ (panel) | wire speed |
| P2 | 10 kΩ (panel) | spot time |

The two large cans on the component side are the bodies of P1 and P2.

## Capacitors

| Ref | Value | Marking or note |
|---|---|---|
| C1 | 100 nF 160 V film (±5%) | ".1J160" |
| C2 | 100 nF 160 V film (±5%) | ".1J160" |
| C3 | 100 µF 63 V | electrolytic, SCR gate reservoir |
| C4 | 47 µF 100 V | electrolytic, G1 bus decoupling |
| C5 | 100 nF 63 V film (±5%) | ".1J63" |
| C6 | 47 µF 63 V | electrolytic, UC3842 VCC reservoir |
| C7 | 100 nF 63 V film | |
| C8 | 100 nF 63 V film | ".1µ K63" |
| C9 | 100 nF 63 V film | ".1µ K63", oscillator timing |
| C10 | not populated | |
| C11 | 47 µF 63 V | electrolytic, motor-voltage filter |
| C12 | 100 µF 63 V | electrolytic, spot timer |
| C13 | 47 µF 63 V | electrolytic |
| C14 | 47 µF 63 V | electrolytic |
| C15 | 100 µF 25 V | electrolytic |

## Resistors

| Ref | Value | Note |
|---|---|---|
| R1 | 680 Ω 1/4 W | current-sense divider |
| R2 | 1 kΩ 1/4 W | current-sense divider |
| R3 | 100 Ω 1/2 W | T3 snubber, below R4 |
| R4 | 0.47 Ω cement | motor-current shunt, between X1-4 and X1-1 |
| R5 | 22 Ω 1/2 W | D1 snubber, between D1 and R4 |
| R6 | 10 kΩ 1/4 W | |
| R7-R9 | 2.2 kΩ 1/2 W | SCR gate, in parallel |
| R10 | 100 Ω 1/4 W | |
| R11 | 10 Ω 1/4 W | |
| R12 | 100 Ω 1/4 W | |
| R13 | 1 kΩ 1/4 W | |
| R14 | 18 kΩ 1/4 W | |
| R15 | 820 Ω 1/2 W | |
| R16 | 560 Ω 1/4 W | |
| R17, R18 | 2.2 kΩ 1/2 W | UC3842 supply, in parallel |
| R19 | 220 kΩ 1/4 W | |
| R20 | 3.3 kΩ 1/4 W | |
| R21 | 15 kΩ 1/4 W | oscillator timing |
| R22 | 10 kΩ 1/4 W | |
| R23, R24, R26 | 2.2 kΩ 1/2 W | V+ load, in parallel with R25 |
| R25 | 2.2 kΩ 1/2 W | V+ load, in the R23-R26 group |
| R25 (second) | 15 kΩ 1/4 W | T4 emitter to base |
| R27 | 1.8 kΩ 1/4 W | |
| R28 | 10 kΩ 1/4 W | |
| R29 | 3.3 kΩ 1/4 W | |
| R30 | 5.6 kΩ 1/4 W | |

## Datasheets

| Part | Ref(s) | Datasheet |
|---|---|---|
| UC3842 (UC384x family) | IC1 | [Mouser PDF](https://www.mouser.com/datasheet/2/149/uc3843-309322.pdf) (covers UC3842/3/4/5) |
| BUV46 | T3 | [ST PDF](https://www.st.com/resource/en/datasheet/buv46.pdf) |
| 2N3439 / 2N3440 | T1, T5, T7 | [ST PDF](https://www.st.com/resource/en/datasheet/cd00000896.pdf) |
| 2N5416 | T2, T4 | [PDF](https://agelectronica.lat/pdfs/textos/2/2N5416_.PDF) |
| BC337 | T6 | [Mouser PDF](https://www.mouser.com/datasheet/2/149/BC337-193546.pdf) |
| TIC116M | THY1 | [reichelt PDF](https://cdn-reichelt.de/documents/datenblatt/A400/TIC116M_INCHANGE.PDF) |
