# Smart Cat Feeder and Water Dispenser

**Status: In progress.** The design and firmware are drafted, and the test prints fit. Nothing has been assembled yet.

I'm building an automatic feeder and a separate water dispenser for our two cats. The feeder measures food by weight, and both units will report to Home Assistant.

<img src="images/design-feeder-and-water.png" width="720" alt="3D design of a sage green and cream cat feeder with two bowls, next to a matching water dispenser with one bowl">

*The 3D design, with the feeder on the left and the water dispenser on the right. This isn't a photo of a finished build.*

<img src="images/2026-12-29-petg-door-fit.jpg" width="480" alt="Sage green battery door fitted in a black test frame">

*The battery door in its test frame. See the [build log](BUILD-LOG.md) for the full story.*

> ⚠️ **Not ready to copy.** The firmware hasn't been tested on the finished devices, and the wiring and safety cut-offs haven't been proven. Please don't rely on this design to feed or water an animal.

## Why I'm building it

Many automatic feeders run a motor for a set time and assume the food came out. I want one that checks:

- how much food actually left the hopper
- whether it reached the right bowl
- whether something is jammed, empty, or missing

## Planned features

| Feeder | Water dispenser |
|---|---|
| Up to three meals a day, measured by weight | Refills the bowl when it's low or at set times |
| Two bowls, filled one at a time | Tracks the water in the tank and bowl |
| Skips a bowl that's missing or still full | Stops if it detects a leak or no water flow |
| Estimates how many days of food are left | Reminds me to change the water |

Both units are designed to:

- run on a backup battery if the power goes out
- send phone alerts for problems, low supplies, and cleaning
- turn on a soft light when a cat comes near

## The design

Select a picture to see it full size. "Designed to" marks features that still need testing.

### Feeder

![Labeled 3D design of the cat feeder, showing the locking lid, food hopper, motion sensor, two-way chute, two steel bowls, drip tray, and spill drain](images/design-feeder-labeled.png)

### Water dispenser

![Labeled 3D design of the water dispenser, showing the locking lid, water tank, motion sensor, spout, steel bowl, drip tray, spill drain, and weighted base](images/design-water-dispenser-labeled.png)

## How a meal should work

```mermaid
flowchart TD
    A[Meal time] --> B{Lid closed and<br/>scales working?}
    B -->|No| X[Stop and send an alert]
    B -->|Yes| C[Turn the gate toward the first bowl]
    C --> D[Run the feed screw and<br/>weigh the hopper]
    D --> E{Portion reached?}
    E -->|Yes| F[Check that the food<br/>reached the bowl]
    E -->|Food stops moving| G[Reverse and try again,<br/>up to three times]
    G --> D
    G -->|Still stuck| X
    F --> H[Repeat for the second bowl]
```

## Planned safety features

| Risk | How the design handles it |
|---|---|
| A hand or paw near the feed screw | Switches on the lid and chutes cut power to the motor directly, without relying on the software |
| Food jam | Reverses up to three times, then stops until someone clears the alert |
| Something pressing on the hopper | Stops the motor |
| Stuck motor relay | Checks for power at the motor when it should be off, then sends an alert |
| Water leak | Stops the pump until someone clears the alert |
| Pump that won't stop | Two separate cut-offs |
| Electrical short | Two fuses in each unit |
| Wi-Fi outage | The boards keep running instead of restarting |

Each of these still needs to be tested on the real hardware.

## Built with

- **Controller:** ESP32, one in each unit
- **Firmware:** ESPHome
- **Alerts and dashboard:** Home Assistant
- **Weighing:** load cells with HX711 amplifiers
- **Body:** 3D-printed PETG

## What's in this repo

| Path | Contents |
|---|---|
| [BUILD-LOG.md](BUILD-LOG.md) | Progress, problems, and decisions, by date |
| [firmware/](firmware) | Feeder, water dispenser, and bench test programs |
| [home-assistant/](home-assistant) | Phone alerts and dashboard card |
| [hardware/parts-list.md](hardware/parts-list.md) | Parts for both units |
| [hardware/pin-list.md](hardware/pin-list.md) | What each ESP32 pin does |
| [hardware/test-checklist.md](hardware/test-checklist.md) | Switch, battery, and motor tests, with pass and fail limits |

3D print files and a wiring diagram will be added after testing. Real passwords and keys belong in your own `secrets.yaml` file, which is never uploaded.

## Progress

- [x] Draft the design and firmware
- [x] Pass the first fit test in PLA
- [x] Pass the fit test in PETG
- [ ] Fix the PETG print quality
- [ ] Test the battery, switches, and motor
- [ ] Test the circuit on a breadboard
- [ ] Print and assemble both units
- [ ] Test every safety cut-off
- [ ] Measure portion accuracy over at least 10 meals
- [ ] Run it supervised before trusting it with the cats

## How I'm building it

**My part:** I set the goals, make the design decisions, and do the printing, fit checks, wiring, assembly, and testing.

**Claude's part:** Claude, an AI assistant, drafted much of the 3D design and firmware, and helps me plan tests and work through problems.
