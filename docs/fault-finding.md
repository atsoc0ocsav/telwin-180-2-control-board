# Fault-finding: contactor and gas work, wire does not feed

The symptom on this board: on trigger, the contactor K1 and the gas valve YV1 both fire, but the wire-feed motor M2 does not run. This page records what was tested, how to power the board on the bench without damaging anything, and an ordered check list for the machine.

> [!WARNING]
> G1+ is tied to the 24 V AC hot in the machine wiring, so X1-1, X1-5 and the welding output ride on AC. Take every in-machine reading with a meter or an isolated scope, never with an earthed scope ground.

## Contents

- [What the symptom already proves](#what-the-symptom-already-proves)
- [Bench results](#bench-results)
- [Powering the board on the bench](#powering-the-board-on-the-bench)
- [In-machine check list](#in-machine-check-list)
- [Outcome of this repair](#outcome-of-this-repair)

## What the symptom already proves

A contactor and gas valve that fire on trigger prove the trigger input, the SCR coil switch and the SW+ supply that feeds its gate (see [circuit-description.md](circuit-description.md#b-contactor-and-gas-switch)). The fault is then in the UC3842 motor-drive stage, the motor wiring, or a supply that is good enough for the SCR gate but too low for the UC3842. The UC3842 needs SW+ above about 26 V to keep running, far more than the gate needs.

## Bench results

Every part on the motor drive passed. In-circuit checks can mask faults, so treat these as "not obviously broken" rather than as proof.

| Part | Result |
|---|---|
| UC3842 (IC1) | 32 V on the D8 cathode against X1-1: pin 7 16.9 V, pin 8 (VREF) 4.96 V, pin 4 a 1.15 kHz ramp from 1.0 to 2.7 V, pin 6 a 1.15 kHz output near 100% duty at about 15 V |
| BUV46 (T3) | tested good out of circuit |
| T1 (2N3440) | hFE 106, Vbe 658 mV at 6.2 mA |
| T2 (2N5416) | hFE 50, Vbe 697 mV at 6.0 mA (datasheet hFE 30 to 120) |
| T5 (2N3440) | hFE 115, Vbe 647 mV at 6.2 mA |
| C6 (47 µF) | 48.07 µF, ESR 0.13 Ω, Vloss 0.5% |
| C9 (100 nF) | 100 nF (the 0.71 Ω ESR reading means nothing on a 100 nF film part) |
| C13 (47 µF) | 47.80 µF, Vloss 0.4% |
| C14 (47 µF) | 47.41 µF, Vloss 0.6% (ESR read 0.00 Ω, the tester's floor, which means low ESR) |
| R1-R30 | all in range |
| D1-D16 | all read OK on diode test in circuit |
| P1, P2 | 10 kΩ |
| Wire-feed motor M2 | tested good |

A diode test does not verify a zener voltage, so D9 (24 V), D10 (22 V) and D15 (3V3) would need checking out of circuit if later implicated. The UC3842 frequency matches the RT/CT formula, 1.72 / (15 kΩ × 100 nF) = 1.15 kHz, which also clears R21 and C9 in circuit.

## Powering the board on the bench

Testing in the machine avoids all of this. On the bench, three inputs are needed:

1. **Coil side.** 24 V AC into X1-2 through a series load, with 0 V on X1-3. The load can be the real K1/YV1 coils, a 24 V lamp or a relay coil. Never connect a stiff 24 V AC source straight across X1-2 / X1-3: on trigger the SCR shorts it.
2. **Motor bus.** A current-limited DC supply on X1-5 (+) and X1-1 (−), about 24 to 36 V.
3. **Trigger.** Short X1-7 to X1-5, as the torch trigger does.

To test only the UC3842 and its drive chain, a DC supply on the D8 cathode against X1-1 is enough (32 V was used here).

## In-machine check list

1. Refit the board and pull the trigger. A reflow may already have cured an intermittent joint; if the wire feeds, stop.
2. Power off: check the X1-4 and X1-8 wires to the motor for continuity. On a Supermig, also check the S1 microswitch in the X1-4 return to M2 −.
3. Power on, trigger held, every reading against X1-1: X1-5 (motor supply present), UC3842 pin 7 (a steady 16 to 24 V is expected), X1-8.
4. Read the result:
    - **X1-8 close to X1-5:** the board drives the motor. The fault is off the board: the motor wiring or the connector (or S1, on a Supermig).
    - **X1-8 low, pin 7 fine:** the drive chain stops the signal. Walk back the T3 base, T1 base, T2 collector, T2 base (well below X1-5 while T5 conducts), T5 collector and pin 6, and find where it stops. Every part there tested good at low voltage, so look for a cracked track or a dry joint at that stage.
    - **Pin 7 below about 10 V or jumping:** SW+ is too low in the machine. Measure SW+ at the T4 collector, then C13 and the TC1 24 V under load.

## Outcome of this repair

No failed part was found. The X1 pins, R4, T3 and C4 looked good but were reflowed anyway, and after that the board appeared to work on the bench. The working hypothesis is a cracked or cold joint, cured by the reflow; vibration is a plausible cause on a machine that is moved around a lot. The in-machine test is pending, and this page will be updated with its result.
