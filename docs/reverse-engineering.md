# How the board was traced

The schematic was built from two photos of the board, continuity checks with a meter, and the machine wiring diagram. This page records the method and the traps found on the way, since most of them apply to any old single-sided board.

## Contents

- [Method](#method)
    - [Photos](#photos)
    - [Aligning the two sides](#aligning-the-two-sides)
    - [Continuity checks](#continuity-checks)
- [Traps](#traps)

## Method

### Photos

The board is single-sided: wire links (J1, J2 and others) on the component side and no copper on top. That makes every connection visible in a photo of the track side.

- **Track side backlit.** A light behind the board makes the copper show dark against the substrate. The white halo around each pad is the solder-mask opening over bare substrate, not copper.
- **Component side front-lit,** square-on and filling the frame, to read designators and part markings.
- **Resolution matters.** Photos sent through a messaging app are often recompressed to 1600 × 1200. At that size a DIP pin pitch (2.54 mm) is about 26 px and thin tracks 4 to 6 px: enough to see the layout, not enough for reliable pin-level tracing. Use the original camera files.

### Aligning the two sides

The component-side photo was warped onto the track-side photo so each part sits over its own pads:

1. Pick four mounting holes visible in both photos (gridded crops help to read their pixel coordinates).
2. Fit an affine transform from those four point pairs by least squares (numpy `lstsq`); the residual was under 1 px.
3. Warp the component side onto the track side with the inverse transform (Pillow `Image.transform` with `AFFINE`) and blend at about 45% for an overlay.
4. Cut side-by-side gridded crops per region to trace each block.

Automatic hole detection (bright blobs) found too few holes on this board, so the four points were picked by hand.

### Continuity checks

The photo overlay gives the layout; the meter gives the truth. Each open question from the photos was turned into a probe pair (for example, "is X1-3 joined to X1-1?") and checked on the board. Every connection in the schematic was confirmed this way.

## Traps

- **Duplicated designators.** Two different resistors on this board are both marked R25: a 2.2 kΩ 1/2 W in the R23-R26 group, and a 15 kΩ 1/4 W from the T4 emitter to its base. It first showed up as one designator with two values, then as a part sitting on two nets that cannot both be true. When that happens, check whether the board carries two parts with the same marking before treating either reading as a mistake.
- **A link that is not on the board.** The trigger input needs power, and no board trace provides it. The link is in the machine harness: G1+ is wired to the 24 V AC hot of the control transformer. Only the whole-machine wiring diagram shows it, so read that diagram at full resolution when a board-level explanation is missing.
- **Pin reads from a compressed diagram are unreliable.** Reading connector pin functions off a compressed image of a wiring diagram (a forum screenshot, a manual page saved as webp) produced a wrong X1 pin assignment here: pin 7 was first read as motor +, when it is the trigger and pin 8 is motor +. Confirm every pin assignment on the hardware before powering anything on that basis.
- **IC pin counts.** A hand-traced pin list for the UC3842 was miscounted once. Before building a diagnosis on a pin map, check that each pin's parts fit that pin's datasheet function: RT/CT has the timing resistor to VREF and a capacitor to ground; ISENSE has the sense divider and a filter capacitor. Measurements taken on the wrong count need repeating.
- **Check each connection against the part's rating and role.** A 1.3 W zener reported on a high-impedance feedback node, or a 0.47 Ω cement resistor reported in a snubber, both turned out to be another part read in its place. A part that does not fit the node is worth a one-probe recheck.
- **X1-3 and X1-1 are separate grounds.** The control section is referenced to the transformer 0 V (X1-3) and the motor drive to G1− (X1-1). They are not joined on the board, so measure each block against its own reference.
