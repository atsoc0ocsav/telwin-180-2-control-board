# Circuit description

Every connection below was traced on the board. Where a paragraph says what a part *does*, that is inferred from the traced nets and the datasheets, and is marked as a hypothesis where it has not been measured. Component values are in [bom.md](bom.md). The block letters match the panels of the [schematic](images/control-board-schematic.png).

## Contents

- [Two supplies](#two-supplies)
- [A. Machine wiring to X1](#a-machine-wiring-to-x1)
- [B. Contactor and gas switch](#b-contactor-and-gas-switch)
- [C. UC3842 PWM controller](#c-uc3842-pwm-controller)
    - [UC3842 pin table](#uc3842-pin-table)
    - [Speed loop](#speed-loop)
- [D. Motor power stage](#d-motor-power-stage)
- [E. Trigger, SW+ switch and spot timer](#e-trigger-sw-switch-and-spot-timer)

## Two supplies

- **Control supply.** The 24 V AC secondary of the aux transformer TC1 reaches the board only through the thermostat ST1 (with the HL1 lamp across it) and the K1/YV1 coils, on X1-2 against X1-3. The board never sees a stiff 24 V AC source.
- **Motor supply.** The main welding rectifier G1 (X1-5 = +, X1-1 = −). It is live only once K1 has closed.

In the machine wiring, G1+ is also tied to the TC1 24 V hot, at the node shared by HL1 and ST1. Before K1 closes, G1+ therefore sits at the 24 V AC hot, and pressing the trigger SB puts that AC on X1-7. This link is in the machine harness, not on the board, and it is what powers the trigger input. It also means X1-1, X1-5 and the welding output ride on AC (see the warning in the [README](../README.md)).

## A. Machine wiring to X1

The X1 pinout is in the [README](../README.md#x1-connector). The motor current path is X1-5 (G1+) → T3 → X1-8 → M2 → X1-4 → R4 (0.47 Ω sense) → X1-1 (G1−). C4 (47 µF 100 V) sits across X1-5 / X1-1 and decouples the G1 bus at the board. On the Supermig, whose wiring diagram was used, an S1 microswitch sits in series with the motor between M2 − and X1-4; the Maxmig 180/2 does not have it.

## B. Contactor and gas switch

D3 to D6 form a bridge with the THY1 SCR (TIC116M) across its DC side. X1-3 feeds one AC input and X1-2 (the coil low side) the other; the D3/D6 cathodes go to the THY1 anode and the D4/D5 anodes to its cathode. When THY1 conducts, it switches the K1/YV1 coils full-wave. The SCR drops out at every zero crossing, so the gate is held on for as long as the trigger is pressed.

Gate drive: SW+ (the T4 collector) → D7 → R10 (100 Ω) → R7 ‖ R8 ‖ R9 (2.2 kΩ each, 733 Ω together) → THY1 gate. C3 (100 µF 63 V) from the R10 / R7-R9 junction to the THY1 cathode is a gate-drive reservoir that keeps the gate fed through each half cycle so the SCR re-fires.

Because the gate current comes from SW+, a contactor that closes on trigger proves that SW+ goes live, which is useful when fault-finding the motor side.

## C. UC3842 PWM controller

**Supply.** Pin 7 (VCC) is fed from SW+ through D8 and R17 ‖ R18 (2.2 kΩ each, 1.1 kΩ together), clamped by D9 (BZX85C 24 V, anode on X1-1) and decoupled by C6 (47 µF) with C7 (100 nF) in parallel. Datasheet thresholds: the UC3842 starts at 16 V (14.5 to 17.5 V), stops below 10 V (8.5 to 11.5 V), draws under 1 mA before starting and about 11 mA (17 mA max) running.

On a bench supply, 32 V on the D8 cathode against X1-1 gave 16.9 V on pin 7, so the IC drew about 14 mA through the 1.1 kΩ. Estimate from that: the controller starts with SW+ above about 18 V and keeps running only with SW+ above about 26 V, because below that VCC falls under the 10 V stop threshold. A sagging SW+ in the machine would therefore stop the motor drive while the contactor, which needs much less, still works.

**Ground.** Pin 5 is joined to X1-1 (G1−), so the controller is referenced to the motor bus, not to the control supply return X1-3.

### UC3842 pin table

| Pin | Function | Connects to | Derived |
|---|---|---|---|
| 1 COMP | error-amp output | C8, R19 | C8 (100 nF) ‖ R19 (220 kΩ) from COMP to FB: compensation |
| 2 FB | error-amp input, regulated to 2.5 V | C8, R19, D10 anode, R20 | R20 (3.3 kΩ) from the P1 wiper; D10 (22 V) cathode on MV |
| 3 ISENSE | current sense, 1.0 V limit | C5 (100 nF) to X1-1, R1 (680 Ω) to X1-1, R2 (1 kΩ) to X1-4 | divider across R4: peak limit about 1.0 V × 1680 / 680 / 0.47 Ω ≈ 5.3 A |
| 4 RT/CT | oscillator | C9 (Ct, 100 nF) to X1-1, R21 (Rt, 15 kΩ) to pin 8 | f ≈ 1.72 / (R21 × C9) ≈ 1.15 kHz, matching the 1.15 kHz measured on the bench |
| 5 GND | ground | P1 (one end), C11 −, C6 −, T5 emitter | joined to X1-1 (G1−) |
| 6 OUT | PWM output | R22 (10 kΩ) to the T5 base | drives the level shifter in block D |
| 7 VCC | supply | R17 ‖ R18 (from the D8 cathode), D9 cathode | C6 (47 µF) ‖ C7 (100 nF) to pin 5 |
| 8 VREF | 5.0 V reference | R21 | |

### Speed loop

X1-8 (motor +) → R16 (560 Ω) → node MV, filtered by C11 (47 µF to pin 5, time constant about 26 ms). P1 (10 kΩ) sits across C11, from MV to pin 5, and its wiper feeds FB through R20 (3.3 kΩ). The error amplifier holds FB at 2.5 V, so P1 sets the fraction of the filtered motor voltage that must equal 2.5 V: P1 sets the motor voltage, and so the wire speed. D10 (22 V zener, cathode on MV, anode on FB) clamps the filtered motor voltage at about 24.5 V.

Consequence for fault-finding: with the motor stopped, MV and FB sit near 0 V, so a running UC3842 drives full duty, and X1-8 should rise close to G1+ the moment the trigger is pressed.

## D. Motor power stage

- **Chopper.** T3 (BUV46) is a high-side switch: collector on X1-5 (G1+), emitter on X1-8 (motor +).
- **Drive chain.** UC3842 pin 6 → R22 (10 kΩ) → T5 (2N3440, emitter on pin 5). The T5 collector → R15 (820 Ω) → T2 (2N5416, PNP) base, with R14 (18 kΩ) pulling that base up to X1-5. When T5 conducts it pulls the T2 base down and T2 turns on. The T2 emitter is on X1-5; its collector → R11 (10 Ω) → T1 (2N3440) base. T1 (collector on X1-5, emitter on the T3 base) and T3 form a Darlington emitter follower, with R13 (1 kΩ, T1 base to emitter) and R12 (100 Ω, T3 base to emitter) as the turn-off resistors.
- **Freewheel.** D1 (PFR854, anode on X1-1, cathode on X1-8) returns the motor current round through the motor and X1-4 when T3 turns off.
- **RCD snubber across T3.** C2 (100 nF 160 V) runs from X1-8 to a node shared by R3 (100 Ω 1/2 W) and the D2 cathode (BA159); R3 and the D2 anode go to X1-5. When T3 turns off, C2 charges through D2 and slows the voltage rise; it discharges through R3 when T3 turns on.
- **RC snubber across D1.** C1 (100 nF 160 V) in series with R5 (22 Ω 1/2 W), from X1-1 to X1-8.
- **Current sense.** R4 (0.47 Ω cement) between X1-4 and X1-1, read by pin 3 through the R1/R2 divider.

## E. Trigger, SW+ switch and spot timer

This section is referenced to X1-3 (TC1 0 V), reached through wire link J2, not to G1−. Wire link J1 takes X1-7 (the trigger line) to the anodes of D11, D13 and D14.

- **Two rectified rails from the trigger line.** While the trigger is held, X1-7 carries 24 V AC. D14 charges a rail called V+ here, smoothed by C14 (47 µF) and loaded by R23 ‖ R24 ‖ R25 ‖ R26 (2.2 kΩ 1/2 W each, 550 Ω and 2 W together). D11 charges a second rail on C13 (47 µF).
- **SW+ switch.** T4 (2N5416, PNP) has its emitter on the C13 rail, its base on V+ and its collector on SW+. A second resistor marked R25 (15 kΩ, see [reverse-engineering.md](reverse-engineering.md)) runs from the T4 emitter to its base and holds T4 off until V+ falls about 0.6 V below the C13 rail.
- **T6 and T7.** R6 (10 kΩ) is the T7 base pull-down to 0 V. The D15 (3V3 zener) anode is on the T7 base and its cathode on the T6 collector and R28 (10 kΩ, from V+). T6 can hold T7 off by pulling the D15 cathode low; otherwise R28 lifts that node and D15 feeds the T7 base. The T6 and T7 emitters share a node with C15 (100 µF 25 V) and R29 (3.3 kΩ) to 0 V. The T7 collector → R30 (5.6 kΩ) → D16 cathode; the D16 anode is on V+.
- **Spot timer.** D13 → R27 (1.8 kΩ) → P2 (10 kΩ, wired as a variable resistor) → node TB, which holds the T6 base, C12 (100 µF, − on 0 V), the D12 anode (cathode on V+) and the front-panel TIMER switch to 0 V. While the trigger is held, C12 charges through R27 and P2. When it reaches the T6 turn-on level, T6 conducts, pulls the D15 cathode low and turns T7 off. With the TIMER switch closed, C12 is shorted and T6 stays off, so the machine welds continuously. D12 discharges C12 into V+ when the trigger is released, which resets the timer. Time constant (R27 + P2) × C12 = 0.18 to 1.18 s; the actual spot time also depends on the T6 trip level (estimate).

Still to work out (hypothesis, not measured): how T7 turning off ends the spot through V+ and T4. Every connection is traced, so this follows from the nets above; corrections are welcome.
