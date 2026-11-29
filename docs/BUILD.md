# Build guide

About 4–6 hours for a first build. Each step ends with a **Check** box. Don't move on until it passes.

Before you start, get everything on the [parts and tools list](PARTS.md).

**How to read hole positions:** the board is the 7 × 9 cm single-sided perfboard, long side horizontal. Columns use the numbers **printed on the board (1–30)**. Rows are **A–X**, with row **A** along the edge *away* from the printed numbers. "B29" means row B, column 29. From the **parts side**, column 1 is on the **right**; from the copper side it is on the left, matching the print.

The board drawing with both sides and the numbered wire checklist is **[`wiring/one-board-layout.png`](../wiring/one-board-layout.png)**. Print it and tick the wires off as you go. (The older layout is kept in `legacy/wiring/` for reference only.)

---

## Step 0: prepare the modules

1. **Buck converter (DFR1015):** check that the **5V** output pad is the one bridged with solder. It is from the factory, so don't change it.
2. Solder a **short insulated lead (about 4 cm)** to each of the buck's **IN+, IN−, OUT+, OUT−** pads. If it has only one GND pad, use two leads from it (one for IN−, one for OUT−).
3. **MOSFET (HW-517):** break off **2 male pins** and solder them into its **PWM** and **GND** holes, long ends pointing **down**.

> **Check:** each buck lead is shiny and doesn't touch its neighbour.

---

## Step 1: sockets and screw terminals (parts side)

1. **12V IN terminal** (2-pin): pins in **B29** (+) and **D29** (−), screws facing the left edge.
2. **Radar terminal** (two 2-pin terminals clipped together): pins in **V13, V11, V9, V7** = **5V, GND, TX, RX**, screws facing the bottom edge.
3. **ESP32 sockets** (two 15-pin female strips): plug them onto the ESP32, then sit it on the board so the strips land in **columns 21 and 11, rows D to R**, with the **USB end down** (row X side). Solder all 30 pins with the ESP32 in place, then lift it out.
4. **MOSFET socket** (2-pin female): **M6** (PWM) and **M5** (GND).

> **Check:** the ESP32 VIN pin sits at **R21** and D23 sits at **D11**. Read its printed pin labels to confirm.

---

## Step 2: the 14 wires (copper side)

Turn the board over. Lay each wire on the copper side and solder it to the pad at each end. Where two wires meet, solder both to the same pad. No wire crosses another. Use insulated wire, and the thickest you have for wires 1, 4 and 5 (they carry the valve current).

| ☐ | # | colour | route | what |
|---|---|---|---|---|
| ☐ | 1 | red | B29 → B1 | 12V bus |
| ☐ | 2 | red | B27 → J27 | 12V to buck IN+ |
| ☐ | 3 | black | D29 → D30 → X30 | GND from 12V − down the edge |
| ☐ | 4 | black | X30 → X1 | GND bus |
| ☐ | 5 | black | X1 → F1 | GND up to the MOSFET VIN− lead |
| ☐ | 6 | black | J28 → J30 | buck IN− to GND |
| ☐ | 7 | black | Q21 → Q28 → X28 | ESP32 GND and buck OUT− to GND |
| ☐ | 8 | red | R27 → R21 | 5V to ESP32 VIN |
| ☐ | 9 | red | R27 → T27 → T13 → V13 | 5V to radar |
| ☐ | 10 | black | V11 → X11 | radar GND |
| ☐ | 11 | green | M11 → M9 → V9 | ESP32 RX2 ← radar TX |
| ☐ | 12 | blue | L11 → L7 → V7 | ESP32 TX2 → radar RX |
| ☐ | 13 | purple | D11 → D6 → M6 | D23 → MOSFET PWM |
| ☐ | 14 | black | M5 → X5 | MOSFET GND |

> **Check:** multimeter on beep. **B29 to D29 must not beep** (12V to GND). **V13 to V11 must not beep** (5V to GND). X1 to X30 beeps (GND bus joined).

---

## Step 3: buck and MOSFET leads

1. Stick the buck flat on the board with double-sided tape, over columns 23–30, rows K–Q (left of the ESP32 from the parts side).
2. Push its leads through and solder: **IN+ → J27**, **IN− → J28**, **OUT+ → R27**, **OUT− → R28**.
3. Solder a red lead (about 8 cm) into **B1** and a black lead into **F1**. These go to the MOSFET **VIN+** and **VIN−** screws in step 8.

> **Check:** OUT+ (R27) to OUT− (R28) must not beep.

---

## Step 4: double-check the copper side

Hold the board up to a light and look along every wire. No solder blobs between neighbouring pads, especially along the 12V bus (row B) and the GND bus (row X).

## Step 5: first power-up (board only)

1. Don't cut the plugpack lead yet. Plug its barrel plug into the barrel-to-screw adapter.
2. With **nothing plugged into any socket**, connect the adapter to 12V IN, + to +.
3. Switch on and measure **12V IN + to −: about 12V**. If it reads −12V, swap the wires.
4. Measure the radar terminal **5V (V13) to GND (V11): 4.9–5.1V**, and the ESP32 socket **VIN (R21) to GND (Q21)**: the same.
5. Switch off and plug in the **ESP32** and the **MOSFET**. Switch on.

> **Check:** the ESP32's red power LED is on and nothing gets warm. If anything gets hot, switch off straight away.

---

## Step 6: flash the firmware

Follow **[ESPHOME.md](ESPHOME.md)**, then come back here.

> **Check:** Home Assistant shows the **Pool Level** device, and the **Fill Valve** switch makes the MOSFET's LED come on and go off.

---

## Step 7: prepare the boxes

![Inside the main box](../mounting/main-box-inside.png)

The **valve body stays outside** the box, clamped upright to the box's right side. Only the **coil** comes into the box, through a sealed cut-out. No water goes inside the box.

1. Print **[drilling-template.pdf](../mounting/drilling-template.pdf)** at **100% / Actual size**, and measure the 50 mm bar to confirm the scale.
2. Hold the valve against the box's right side, upright with **flow going up** and the coil facing the box. Mark the coil's outline. The template's 30 × 30 mm square is only a guide, so **cut to suit your coil**.
3. Tape the template on and centre-punch each cross, then:
   - **Bottom face:** drill the 3 mm drain and two 12.5 mm holes for the PG7 glands (12V and radar).
   - **Right face:** drill the corners of the coil cut-out, cut between them and file it to a snug fit. Drill the two P-clip screw holes.
   - **Radar box:** drill one 12.5 mm hole for its PG7 gland.
4. Fit the glands. Sit the perfboard in the box clear of the coil, mark its 4 corner holes on the base, drill them 3 mm and fit the 4 standoffs.
5. Pull the coil's retaining clip off if it has one, push the coil through the cut-out and clamp the valve body to the outside with the two P-clips. Seal around the coil **inside and out** with neutral-cure silicone.
6. Fit the inlet fitting to the **bottom** of the valve and the hose tail to the **top**, with thread tape on both.

---

## Step 8: wire the valve and the radar

![Valve and diode](images/valve-diode.png)

1. Inside the box, solder the **1N4001 across the coil's two tabs**, with the **stripe on A**.
2. MOSFET **OUT+** → tab **A**, MOSFET **OUT−** → tab **B**. Heatshrink both.
3. **MOSFET:** with the MOSFET **unplugged and in your hand**, screw in all four wires: the red lead from **B1** to **VIN+**, the black lead from **F1** to **VIN−**, and the two valve wires to **OUT+** and **OUT−**. Tightening off the board means no force goes through its two pins.
4. Stick a strip of **outdoor double-sided mounting tape** across the whole underside of the MOSFET, plug it into its socket and press it down firmly. The tape carries the module, the pins only carry the signal. To remove it later, unplug the pins and lever it off gently with a flat screwdriver.
5. **Radar:** in the radar box, connect the radar's 5V, GND, TX and RX to the 4-core cable and write down which colour is which. Feed the cable through both glands, then connect it to the board's radar terminal. The terminal is labelled with the **radar's** pin names, so match them name to name: radar TX → **TX**, radar RX → **RX**. (The board crosses them over to the ESP32 for you.)
6. Mount the radar with its lens **flat against the inside of the lid**. There's no hole for the lens, because the radar reads through the plastic.
7. **Power lead:** unplug the plugpack. Cut its DC lead **about 10 cm from the small barrel plug**. Slide heatshrink on, feed the long end in through the 12V gland, and rejoin it to the barrel-plug piece **stripe to stripe** (the striped wire is +). Solder, shrink, plug the barrel into the adapter and tighten the gland.

> **Check:** with the multimeter, confirm 12V IN still shows about **+12V** after rejoining. Measure the radar **TX** terminal to GND: it should be **3.3V or less**. If it reads about 5V, unplug and ask before going further, as the ESP32's pins are 3.3V only. In Home Assistant, **Distance** shows a steady number when the radar box points at the floor.

---

## Step 9: mount it

![Mounting](../mounting/mounting.png)

1. Screw the main box to the wall through the four holes in its base, under the lid screws.
2. Cut a **45°** end on the timber offcut and screw it to the wall about **20 mm below** the main box.
3. Fix the radar box's flange to the sloped face with the **lid facing the pool**. Lay your phone on the lid and use a level app to confirm **45°**.
4. Give both cables a **drip loop**: they should dip below the glands before going up.
5. Connect the tap hose to the **bottom** of the valve. From the **top** of the valve, run the hose **up beside the box**, then turn it **90° out from the wall** with an elbow so it sprays into the pool from about **1 m up**. Fix it so it can never fall into the water. That air gap is your backflow protection.
6. Plug the plugpack into a **covered or weatherproof** power point.
7. Fit the lids. Snug the screws evenly so the seals compress.

---

## Step 10: set up and test

1. Follow **"Set the fill levels"** in [ESPHOME.md](ESPHOME.md).
2. Turn **Fill Valve** on by hand. Water flows. Turn it off.
3. Turn **Auto Top-Up** on and watch the first automatic fill from start to finish.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| ESP32 LED off | No 5V on the bus, or the buck is in backwards | Measure the 5V bus. Check the buck socket orientation |
| Buck LED off | No 12V, or the polarity is reversed | Measure 12V IN. Swap the wires if it reads −12V |
| **Distance** shows *unknown* | TX/RX swapped, or no 5V at the radar | Swap the green and blue wires at the radar terminal. Measure 5V at W12–W14 |
| **Distance** jumps around | Splashes, the wrong angle, or the lid blocking the signal | Check 45°. Bench-test through the lid. If needed, cut a lens hole and seal around it |
| Valve never opens | D23 wire, MOSFET socket, or wires 2 and 14 | Toggle **Fill Valve** and watch the MOSFET LED. Check the screws |
| MOSFET LED on but no click | Valve wiring | Check OUT+ to A and OUT− to B, and look for 12V at the tabs when it's on |
| 12V supply cuts out when the valve opens | Diode backwards (a short) | Unplug immediately and turn the diode around (stripe on A) |
| **Fill Lockout** turned on | Fill took longer than **Max Fill Time** | Look for a leak or a low tap pressure, then press **Reset Fill Lockout** |
| Water in the box | Leak around the coil cut-out or a gland | Re-seal the coil cut-out inside and out, tighten the glands, and check the drain hole is clear |
