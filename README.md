# ESP32 Bluetooth Car – Carrier PCB (v1)

A small 2-layer board that replaces the breadboard wiring in my ESP32 Bluetooth robot car. The ESP32 dev board, the L298N motor driver and an LM2596 buck converter all plug into it, so the car stops falling apart every time a jumper wire comes loose.

<p align="center">
  <img src="docs/images/render-iso.png" alt="3D render of the board" width="420">
</p>

> **Status:** boards and parts ordered (December 2026), waiting for delivery. Nothing has been tested on real hardware yet. See [Progress](#progress).

## What the board does

- Holds an **ESP32 DOIT DevKit (30-pin)** in two 1×15 sockets, so the dev board can be pulled out and reused.
- Takes power from **2× 18650 cells** (about 6 to 8.4 V) and splits it two ways:
  - to the **L298N module**, which drives the two DC motors and also powers the ESP32 through its own 5 V regulator,
  - to an **LM2596 buck converter** set to 5.0 V, which only powers the gripper servo.
- Routes the six motor control signals and the servo signal from the ESP32 to their connectors.

**Why does the servo get its own 5 V?** A servo pulls big current spikes when it starts or stalls. If it shares 5 V with the ESP32, the voltage dips and the ESP32 resets at random. So the servo has its own buck converter, plus a 470 µF capacitor right next to its connector.

## How power flows

```mermaid
flowchart LR
    BAT["2x 18650<br/>6-8.4 V"] --> SW["Power switch"] --> J4["J4<br/>battery input"]
    J4 -->|+BATT| L298N["L298N module<br/>motor driver + 5 V regulator"]
    J4 -->|+BATT| LM["LM2596<br/>buck to 5.0 V"]
    L298N -->|+5V| ESP["ESP32 DevKit"]
    L298N --> MOT["Motor A + Motor B"]
    LM -->|+5V_SERVO| SERVO["Gripper servo"]
    ESP -->|ENA, IN1-IN4, ENB| L298N
    ESP -->|SERVO_SIG| SERVO
```

The power switch sits in the battery wire, off the board.

## ESP32 pinout

| ESP32 pin | Signal | Goes to |
|---|---|---|
| D32 | ENA | L298N, motor A speed (PWM) |
| D33 | IN1 | L298N, motor A direction |
| D25 | IN2 | L298N, motor A direction |
| D26 | IN3 | L298N, motor B direction |
| D27 | IN4 | L298N, motor B direction |
| D13 | ENB | L298N, motor B speed (PWM) |
| D18 | SERVO_SIG | Gripper servo |
| VIN | +5V | 5 V from the L298N regulator |
| GND | GND | Common ground |

I stayed away from the input-only pins (34–39), the boot strapping pins (0, 2, 5, 12, 15), the USB serial pins (TX0/RX0) and D14, which toggles during boot. That way nothing moves on its own while the ESP32 starts up.

## Connectors

| Ref | Part | What plugs in |
|---|---|---|
| J1, J2 | 1×15 female header | ESP32 DevKit, left and right rows |
| J3 | 4 pads with header-pin legs | LM2596 module: IN+, IN−, OUT+, OUT− |
| J4 | 2-pin screw terminal, 5.08 mm | Battery: +BATT, GND |
| J5 | 3-pin screw terminal, 5.08 mm | L298N power block: +BATT in, GND, 5 V out |
| J6 | 1×6 male header | L298N logic: ENA, IN1, IN2, IN3, IN4, ENB |
| J7 | 1×3 male header | Servo: signal, +5 V, GND |
| C1 | 470 µF 16 V electrolytic | Buffer for the servo rail |

## Board specs

| | |
|---|---|
| Size | 40 × 100 mm, 2 layers, 1.6 mm FR-4 |
| Traces | 1.0 mm for battery and servo power, 0.5 mm for the 5 V logic rail, 0.2 mm for signals |
| Ground | Ground pour on both sides, with thermal reliefs on the pads |
| Antenna | No copper pour under the ESP32's PCB antenna |
| Mounting | 3 × M3 holes (3.2 mm) |
| Checks | ERC and DRC clean |

## Pictures

| Top | Bottom |
|:---:|:---:|
| <img src="docs/images/render-top.png" alt="Top side" width="260"> | <img src="docs/images/render-bottom.png" alt="Bottom side" width="260"> |

The renders only show the connectors. The DevKit, L298N and LM2596 modules plug in on top.

**Schematic:** [PDF](docs/schematic.pdf)

![Schematic](docs/images/schematic.png)

**3D model:** open [`3d/esp32-bt-car-pcb.stl`](3d/esp32-bt-car-pcb.stl) on GitHub to spin the board around in your browser. The [STEP file](3d/esp32-bt-car-pcb.step) is for CAD tools like Fusion 360, for designing a mount or case.

## What's in this repo

```
hardware/      KiCad 10 project (schematic, PCB, custom LM2596 footprint)
fabrication/   Gerber + drill files (zip) and BOM with LCSC part numbers
3d/            STL and STEP models of the board
docs/          Schematic PDF and images
```

Open `hardware/PCB Mobil V1.kicad_pro` in KiCad 10 or newer. ("Mobil" is Indonesian for car.)

## Ordering and building

1. Upload `fabrication/esp32-bt-car-pcb-gerbers.zip` to JLCPCB: 2 layers, 1.6 mm, everything else default.
2. Upload `fabrication/bom.xlsx` to the LCSC BOM tool. Minimum order quantities will round some parts up.
3. Solder the lowest parts first, then the headers, the screw terminals and the capacitor (long leg = +).
4. For J3, snap 4 pins off the 1×40 header strip and use them as legs for the LM2596 module.
5. Before connecting the battery, check with a multimeter that +BATT and GND are not shorted.
6. Set the LM2596 output to 5.0 V **before** plugging in the servo.
7. Keep the 5V-EN jumper on the L298N, so its regulator keeps powering the ESP32.

## Bill of materials

| Ref | Qty | Part | LCSC |
|---|---|---|---|
| C1 | 1 | 470 µF 16 V electrolytic, 8 × 11.5 mm | C432444 |
| J1, J2 | 2 | Female header 1×15, 2.54 mm | C2932676 |
| J3 | 1 | Male header 1×40, 2.54 mm (4 pins used) | C2337 |
| J4 | 1 | Screw terminal 2-pin, 5.08 mm | C8465 |
| J5 | 1 | Screw terminal 3-pin, 5.08 mm | C72334 |
| J6 | 1 | Male header 1×6, 2.54 mm | C37208 |
| J7 | 1 | Male header 1×3, 2.54 mm | C49257 |

Also needed, reused from the breadboard version: ESP32 DOIT DevKit, L298N module, LM2596 module, servo, 2× 18650 holder and a power switch. Plus M3 screws and standoffs, and six female-to-female jumper wires for J6.

## Progress

- [x] Schematic (ERC clean)
- [x] Layout (DRC clean)
- [x] Gerbers and BOM exported, boards and parts ordered (11 Dec 2026)
- [ ] Boards arrive
- [ ] Solder and test (no shorts, servo rail at 5.0 V)
- [ ] Move the car from breadboard to PCB and test motors, servo and Bluetooth
- [ ] Photos and demo video

## What I learned

- A carrier board is a good first PCB: keep the hard parts on ready-made modules and let the board just replace the wires.
- Motors and servos need their own power path, away from the microcontroller.
- Net classes make power traces come out wide automatically, so you can't forget them.
- Printing the layout 1:1 on paper and laying the real modules on it catches footprint mistakes before you pay for boards.
- Keep copper away from the ESP32's antenna.

## Next

Version 2 drops the DevKit: an ESP32 module soldered straight onto my own board, with USB, the regulator and the boot circuit done by me. That idea grew into a separate project, a Bluetooth speaker.

---

Designed in KiCad 10 by Faiz Haydar Akmal, Electrical & Electronic Engineering student at NTU Singapore.
