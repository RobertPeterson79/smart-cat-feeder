# Test checklist: switches, battery, and motor

Do these in order. Don't start a test until the one before it passes.

| Test | What you need | Can do it now? |
|---|---|---|
| 1. Magnetic switches | Multimeter, ruler | As soon as the switches arrive |
| 2. Battery with a bare ESP32 | Battery, ESP32, charger | As soon as they arrive |
| 3. Motor cut-off, motor unplugged | Finished breadboard circuit | After breadboard stages 1 to 6 |
| 4. Motor | The same circuit | After test 3 passes |
| 5. Battery with the full circuit | The same circuit | After test 4 passes |

## Safety rules

- **Stop and disconnect the power if anything gets hot, smells, or reads wrong.**
- **Unplugging the wall adapter isn't enough once the battery is connected.** The battery takes over. Turn the switch off, unplug the adapter, then unplug both battery leads.
- **Never power the ESP32 two ways at once.** Disconnect its 3V3 wire before using its own USB port.
- **Never run motor power through the breadboard.** Use lever connectors and 20 AWG wire.
- **Test the bare motor only.** No feed screw, and keep fingers, hair, and sleeves clear.
- Keep the cats out of the room.

---

## Test 1: Magnetic switches

No power needed. You need six that pass.

1. Set the multimeter to continuity (the beep setting).
2. Connect it to the switch's two wires.
3. Hold the magnet 10 mm away, lined up with the switch. It should beep.
4. Move the magnet slowly away. The beep should stop by 20 mm.

**Pass:** closed at 10 mm and open by 20 mm.
**Fail:** still closed past 20 mm. Don't use it, because the lid could be open wide enough for a hand while the motor still has power.

| Switch | Closed at 10 mm? | Opens at (mm) | Pass? |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 (spare) | | | |
| 8 (spare) | | | |
| 9 (spare) | | | |
| 10 (spare) | | | |

- [ ] Six switches passed and are labeled

---

## Test 2: Battery with a bare ESP32

This shows whether the ESP32 keeps running when the power goes out. Nothing else should be wired to it.

**Set up**

- [ ] Load `cat-bench-test.yaml` onto the feeder ESP32 from your computer
- [ ] Add **Cat Bench Test** to Home Assistant
- [ ] Unplug the ESP32 from the computer
- [ ] Connect the charger to the battery's **side** USB-C port. The top USB-C port turns off Always On
- [ ] Power the ESP32 from one of the battery's USB-A ports, using its own USB cable

**Test**

- [ ] Wait until it appears online in Home Assistant
- [ ] Press **Set start count to zero**
- [ ] Unplug the charger, wait a minute, and check **Starts counted**. Plug it back in and wait a minute
- [ ] Repeat until you've unplugged it 10 times

**Pass:** Starts counted stays at 0 all 10 times.
**Fail:** any restart. Don't buy the second battery. Note what **Reason for last start** says.

| Unplug | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Starts counted | | | | | | | | | | |

- [ ] The battery stayed cool

---

## Test 3: Motor cut-off, with the motor unplugged

This proves the switches cut the power **before** a motor is connected. Finish stages 1 to 6 of the breadboard plan first, with all six switches wired in series. Leave the battery out.

**Before turning on the power**

- [ ] The motor is unplugged
- [ ] 5 V and ground are not joined (no beep)
- [ ] MOTOR is not joined to USB+ or the 5 V rail (no beep)
- [ ] The capacitor's stripe goes to ground
- [ ] Both fuses are in place

**With the power on**

With the 3V3 wire disconnected, load `cat-feeder.yaml` over USB. Unplug the USB cable, reconnect the 3V3 wire, and turn on the power. Set the meter to DC volts, with red on MOTOR and black on ground.

If Guard test doesn't start, check that all six magnets are close, **Cleaning mode** is off, and there are no motor alerts. Don't clear an alert until you know what caused it.

- [ ] The 3.3 V supply reads 3.2 to 3.5 V
- [ ] MOTOR reads 0 V before you press anything
- [ ] Press **Guard test**. It runs for 3 minutes, and MOTOR should read about 5 V
- [ ] Move each magnet away in turn. MOTOR should drop to 0 V every time, then return to about 5 V

| Magnet moved away | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| MOTOR reads (V) | | | | | | |

- [ ] With MOTOR at about 5 V, turn off the power switch: 0 V
- [ ] After 5 minutes, the resettable fuse and 1 ohm resistor are not hot

**Pass:** 0 V every time any magnet is moved away.
**Fail:** more than 0.5 V when it should be 0 V. **Don't connect the motor.** Look for a wrong wire, a stuck switch, or a stuck relay.

---

## Test 4: Motor

**Set up, with the power off**

- [ ] Test 3 passed
- [ ] Clamp the bare motor down, with no feed screw attached
- [ ] Connect the motor's **red** wire to MOTOR, **brown or black** to ground, and **signal** to pin 18
- [ ] Disconnect the ESP32's 3V3 wire and load `cat-bench-test.yaml` over USB
- [ ] Unplug the USB cable, **then** reconnect the 3V3 wire and turn on the power

**Test**

- [ ] The motor stays still until you press something
- [ ] Press **Turn motor 3 seconds**. It turns, then stops completely
- [ ] Press **Reverse motor 3 seconds**. It turns the other way, then stops
- [ ] Press **Turn motor 3 seconds** again, and move a magnet away while it runs. It stops at once
- [ ] Repeat for all six magnets
- [ ] With a magnet away, press **Turn motor 3 seconds**. It doesn't move
- [ ] Starts counted hasn't gone up

| Magnet moved while running | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Stopped at once? | | | | | | |

- [ ] The motor, relay, and wires stayed cool

**Pass:** every magnet stops the motor, and the ESP32 never restarts.
**Fail:** any other result. If the motor creeps when it should be still, note which way it turns.

---

## Test 5: Battery with the full circuit

**Set up, with the power off**

- [ ] Test 4 passed
- [ ] Check + and – on both battery leads with the meter **before** plugging them in
- [ ] Connect the battery between the USB-C socket and the 3 A fuse, using its **side** USB-C port and a USB-A port

**Test**

- [ ] Turn on the power and press **Set start count to zero**
- [ ] Unplug the wall adapter 10 times, waiting a minute each time. Do at least 3 of them while the motor is turning
- [ ] With the adapter unplugged, USB+ reads 0 V

| Unplug | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Motor running? | | | | | | | | | | |
| Starts counted | | | | | | | | | | |

**Pass:** Starts counted stays at 0, and USB+ reads 0 V while unplugged.
**Fail:** a restart, or voltage at USB+. Stop and find the cause before going further.

---

## When you're finished

- [ ] Turn off the switch, unplug the adapter, and unplug both battery leads
- [ ] Remove **Cat Bench Test** from Home Assistant
- [ ] Load `cat-feeder.yaml` again over USB
- [ ] Take a photo of the working circuit as a reference for soldering
- [ ] Write a build log entry, including anything that failed

**These tests don't make the feeder safe to use yet.** Repeat test 3 on the finished feeder, and have someone qualified check the wiring before food goes in.
