# Build log

**Current stage:** the design and firmware are drafted, the fit tests passed in PLA and PETG, and parts are on order. Nothing has been assembled, and the firmware has not been tested on the finished devices.

Newest entries go at the top. I use Claude, an AI assistant, for much of the design and code. I make the decisions and do the printing, building, and testing.

---

## December 29, 2026: PETG fits, but the print quality needs work

**What I worked on:** Repeating the fit test in sage green PETG, with two versions of the joint: plain sides and lightly textured sides. I also printed two lid latches.

**What happened:**

- **The fit passed.** The PETG door and joint pieces fit well with the black PLA test pieces.
- **I prefer the textured sides.** They hide the layer lines.
- **The prints have flaws:** gaps at one corner of the door, small holes in the top of the textured piece, fine strings, and pits and rough edges on the latches.

<img src="images/2026-12-29-petg-door-fit.jpg" width="480" alt="Sage green PETG battery door fitted in the black PLA test frame">

*The PETG door in the PLA frame.*

<img src="images/2026-12-29-petg-textures.jpg" width="320" alt="Two sage green joint pieces, one with plain sides and one with textured sides">

*Plain sides on the left, textured sides on the right.*

<img src="images/2026-12-29-petg-corner-gaps.jpg" width="380" alt="Close-up of the door corner with diagonal gaps in the plastic">

*The gaps at the top corner of the door. They start where the thick block behind the door ends and only a thin wall continues.*

<img src="images/2026-12-29-petg-latch.jpg" width="380" alt="Close-up of a lid latch with small pits and a rough edge">

*A lid latch with small pits and a rough edge.*

**Likely cause:** Not enough plastic coming out in places. The holes and strings together suggest damp filament. I didn't dry the spool first, and I don't have a filament dryer. A partly blocked nozzle or a low temperature could look similar, so this isn't confirmed yet.

**What I decided:**

- Keep the design's sizes and the textured finish.
- Treat these latches as test pieces only. They stop a cat from pulling the lid off, so the real ones need to be solid.
- Wait for a new printer before printing the large parts. It's on backorder until late January.
- Repeat this fit test on the new printer, because each printer comes out slightly different.

---
## December 27, 2026: Resistors sorted

**What I worked on:** Checking which resistors I still needed.

**What happened:** My resistor kit covers all the ordinary values: 100 ohm, 220 ohm, 1k, 10k, and 15k. It doesn't cover the two 1 ohm, 1 watt resistors, which limit the surge when the power comes on.

**What changed:** The design called for fusible resistors, but I couldn't find any with quick shipping. The datasheet showed that a fusible one probably wouldn't blow on a 5 V circuit anyway. I ordered flameproof ones that aren't fusible, so the two fuses in each unit must provide the protection.

**Lesson:** Check what a safety part really does before relying on it.

---

## December 26, 2026: First fit test in PLA

**What I worked on:** Test-printing the battery door, its frame, and a ridge-and-groove joint before using any PETG.

**What happened:**

- The door slid freely, and the joint pushed together by hand with a slight wiggle.
- I noticed a gap near the bottom of the door that grew from about 0.3 mm to 0.8 mm, and what looked like warping near the top.
- Gently squeezing the sides of the frame closed the gap. A ruler showed that the door was straight.

**What I learned:** The gap came from the test piece, not the design. The frame was cut from a larger part, so its sides could spread apart.

**What changed:** No size changes. I liked the rough texture left by the printer bed, so the visible tops will be printed face down where possible. I also chose thinner layers to make the lines on the sides less visible.

<img src="images/2026-12-26-door-gap.jpg" width="420" alt="Black 3D-printed battery door in its test frame, with a gap on the right side that widens toward the bottom">

*The battery door in its test frame. The gap runs down the right side and gets wider toward the bottom.*

<img src="images/2026-12-26-joint-fit.jpg" width="320" alt="Two black 3D-printed joint pieces fitted together, one with a rough top and one with a smoother top">

*The joint pieces fitted together. The left one was printed face down, which gave it the rough texture I liked.*

---

## December 25, 2026: Design and firmware drafted

**What I worked on:** The first complete design for a feeder and a separate water dispenser, plus firmware for both.

**Main decisions:**

- Measure food by weight, not by how long the motor runs.
- Feed two bowls, one at a time, with a gate that directs the food.
- Keep running on a backup battery if the power goes out.
- Cut power to the motor whenever the lid or chutes are open.

---

## Next steps

- [x] Print the PETG test: battery door and two versions of the groove
- [ ] Find a safe way to dry the PETG, then check whether the gaps and strings improve
- [ ] Repeat the fit test on the new printer
- [ ] Reprint the lid latches
- [ ] Measure the water tank, bowls, and motor disc against the design
- [ ] Test the backup battery by unplugging its charger 10 times without the ESP32 restarting
- [ ] Check the magnetic switches: closed at 10 mm, open by 20 mm
- [ ] Load the bench test program onto a bare ESP32
- [ ] Build the circuit on a breadboard

---

## Template for new entries

```text
## Date: Title

**What I worked on:**

**What happened:**

**What changed:**

**What I learned:**

**Photos:**
```
