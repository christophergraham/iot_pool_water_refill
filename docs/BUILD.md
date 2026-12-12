# Build guide

About 4–6 hours for a first build. Each step ends with a **Check** box. Don't move on until it passes.

Before you start, get everything on the [parts and tools list](PARTS.md).

**How to read hole positions:** the board is the 7 × 9 cm single-sided perfboard, long side horizontal. Columns use the numbers **printed on the board (1–30)**. Rows are **A–X**, with row **A** along the edge *away* from the printed numbers. "B29" means row B, column 29. From the **parts side**, column 1 is on the **right**; from the copper side it is on the left, matching the print.

The board drawing with both sides and the numbered wire checklist is **[`wiring/one-board-layout.png`](../wiring/one-board-layout.png)**. Print it and tick the wires off as you go. (The older layouts are kept in `legacy/wiring/` for reference only.)

---

## Step 0: prepare the modules

1. **Buck converter (WeAct 5V 5A, 7–30V in):** it has two header pins per terminal, with the long ends on the **logo side**. Leave the **3.3V / 9V / 12V** pads on the logo side **open** (no solder), so it gives its default 5V. Bridging the 12V pad would put 12V into the ESP32.
   - Logo side facing you: **IN on the right, OUT on the left**, **−** pair at the top, **+** pair at the bottom.
   - On the board it sits the other way up (inductor side up, pins down). Seen from that side, **IN is on the left**.
2. **MOSFET (HW-517):** break off **2 male pins** and solder them into its **PWM** and **GND** holes, long ends pointing **down**.

---

## Step 1: sockets and terminals (parts side)

Each module sits right next to the ESP32 pins it uses.

1. **ESP32 sockets:** plug two 15-pin female strips onto the ESP32 and sit it on the board in **columns 29 and 19, rows D to R**, **USB end down**. Solder all 30 pins, then lift the ESP32 out.
2. **MOSFET socket** (2-pin female): **D17** (PWM) and **E17** (GND). The MOSFET lies flat across the top of the board, turned so its J1 pins are at the ESP32 end.
3. **Radar terminal** (two 2-pin terminals clipped together, wire openings facing right): **L16 RX, N16 TX, P16 GND, R16 5V**.
4. **12V IN terminal** (2-pin, openings facing the right edge): **J1 (+)** and **L1 (−)**.
5. **Buck** (straight onto the board on its own pins, inductor side **up**, the **IN→OUT** arrow pointing **down** toward row R): **IN+ J12/J11, IN− J7/J6** along row J, and **OUT+ R12/R11, OUT− R7/R6** along row R. Push all 8 pins in before soldering any. If a strip has a spare pin hanging past the module's edge, it can go in its hole, but don't wire anything to it.

> **Check:** read the ESP32's printed labels: D23 sits at D19, TX2 at L19, RX2 at M19, GND at Q19 and VIN at R29.

---

## Step 2: the 9 copper-side wires

| ☐ | # | colour | route | what |
|---|---|---|---|---|
| ☐ | 1 | purple | D19 → D17 | D23 → MOSFET PWM |
| ☐ | 2 | blue | L19 → L16 | TX2 → radar RX |
| ☐ | 3 | green | M19 → M17 → N17 → N16 | RX2 ← radar TX |
| ☐ | 4 | black | Q19 → Q16 → P16 | ESP32 GND → radar GND |
| ☐ | 5 | red | R29 → S29 → S16 → R16 | ESP32 VIN → radar 5V |
| ☐ | 6 | red | R12 → R16 | buck OUT+ → radar 5V |
| ☐ | 7 | black | R7 → P7 → P16 | buck OUT− → radar GND |
| ☐ | 8 | red | J11 → I11 → I1 → J1 | buck IN+ → 12V + |
| ☐ | 9 | black | J6 → L6 → L1 | buck IN− → 12V − |

---

## Step 3: MOSFET leads

For each lead, push it through the nearest free hole and solder it to the named pad on the copper side.

| ☐ | lead | to |
|---|---|---|
| ☐ | E MOSFET VIN+ | 12V + (J1) |
| ☐ | F MOSFET VIN− | 12V − (L1) |

Leads E and F go from the MOSFET's VIN screws: tighten those (and the valve wires, step 8) with the MOSFET in your hand, then plug it in and tape it.

---

## Step 4: checks before power

> **Check (multimeter on beep):** 12V + to − must **not** beep. Radar 5V to GND must **not** beep. The MOSFET's **VIN− screw to its J1 GND pin must beep** (they are joined inside the module, which is how the ESP32's ground reaches it).

## Step 5: first power-up (board only)

1. Don't cut the plugpack lead yet. Plug its barrel plug into the barrel-to-screw adapter.
2. With **nothing plugged into any socket**, connect the adapter to 12V IN, + to +.
3. Switch on and measure **12V IN + to −: about 12V**. If it reads −12V, swap the wires.
4. Measure the radar terminal **5V (R16) to GND (P16): 4.9–5.1V**, and the ESP32 socket **VIN (R29) to GND (Q19)**: the same.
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
3. **MOSFET:** with the MOSFET **unplugged and in your hand**, screw in all four wires: lead E (from 12V +) to **VIN+**, lead F (from 12V −) to **VIN−**, and the two valve wires to **OUT+** and **OUT−**. Tightening off the board means no force goes through its two pins.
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
| ESP32 LED off | No 5V, or the buck is in backwards | Measure radar 5V (R16) to GND (P16). Check the buck is inductor side up, IN pins on row J |
| Buck LED off | No 12V, or the polarity is reversed | Measure 12V IN. Swap the wires if it reads −12V |
| **Distance** shows *unknown* | TX/RX swapped, or no 5V at the radar | Swap the green and blue wires at the radar terminal. Measure 5V at W12–W14 |
| **Distance** jumps around | Splashes, the wrong angle, or the lid blocking the signal | Check 45°. Bench-test through the lid. If needed, cut a lens hole and seal around it |
| Valve never opens | D23 wire, MOSFET socket, or wires 2 and 14 | Toggle **Fill Valve** and watch the MOSFET LED. Check the screws |
| MOSFET LED on but no click | Valve wiring | Check OUT+ to A and OUT− to B, and look for 12V at the tabs when it's on |
| 12V supply cuts out when the valve opens | Diode backwards (a short) | Unplug immediately and turn the diode around (stripe on A) |
| **Fill Lockout** turned on | Fill took longer than **Max Fill Time** | Look for a leak or a low tap pressure, then press **Reset Fill Lockout** |
| Water in the box | Leak around the coil cut-out or a gland | Re-seal the coil cut-out inside and out, tighten the glands, and check the drain hole is clear |
