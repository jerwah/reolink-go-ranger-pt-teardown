# Components

Markings are copied exactly as printed. When a part's function is a guess, it says so. Serial numbers and IMEIs are left out on purpose.

## Boards

| Board | Location | Photos | Markings |
|---|---|---|---|
| USB port board | Base, behind the USB port, held by 2 screws | [03](photos/03-7pin-connector.jpg), [05](photos/05-antenna-adhesive.jpg) | `CB-B 94V-0 E308301` |
| Upper main board (LTE and power) | Upper body, held by 2 screws | [16](photos/16-upper-main-modem-side.jpg), [17](photos/17-upper-main-switch-side.jpg) | Modem side: `L3G12 V100 2022-12-23`. Other side: `JX02 94V-0 E305654`. Sticker: `L3G12V100 EC25AFX-8MP 2024 06 22` |
| Camera board | Back half of the camera ball, held by 6 screws | [20](photos/20-cam-board.jpg), [28](photos/28-under-heatsink.jpg), [30](photos/30-camera-board-front.jpg) | `N60C06_V100 2023.02.23`, `CB-M 94V-0 E308301`. Sticker: `QY N60C06/V100 KEEN 2024 06 23` |
| PIR sensor board | Camera ball, in its own plastic holder | [31](photos/31-pir-board-front.jpg), [32](photos/32-pir-board-back.jpg) | `P1698D03 V110 2018-12-1x` (last digit hidden). Sticker: `YXD-V110 P1698D03_P824M 20240614` |
| IR LED board | Camera ball, a half-ring around the lens | [34](photos/34-ir-led-board.jpg), [35](photos/35-ir-led-board-back.jpg) | `XS-KEEN-LED-V100 20230525` |

The camera board sticker and the IR LED board both say **KEEN**. Reolink also sells a camera called the KEEN Ranger PT, and the two may share this board. That hasn't been confirmed.

`E308301` and `E305654` are UL file numbers. They identify the companies that made the bare circuit boards, not Reolink.

## Upper main board

### Modem side

See [photo 16](photos/16-upper-main-modem-side.jpg).

- **LTE modem:** Quectel EC25-AFXD module, marked `EC25AFXDGA-128-SGAS`, `FCC ID:XMR202008EC25AFXD` and `IC:10224A-022EC25AFXD`.
  - XMR is Quectel's FCC grantee code.
  - A patch of fabric tape is stuck over part of the module's top label.
- **Antenna connectors:** small snap-on coax connectors.
  - `J3` is the main antenna. Its grey coax runs to the threaded external antenna connector in the base.
  - `J6` (marked `DIV`) is the diversity (second) antenna. Its black coax is soldered to a flexible antenna strip marked `SD9-DIV-V3.0-LR`, stuck to the inside wall of the upper body ([photo 23](photos/23-upper-antenna-attach.jpg)).
  - Both coax cables are held down with red rubbery adhesive.
  - There's a footprint marked `GPS` with no connector fitted.
- **Connectors:**
  - The 9-pin connector (`J2`) takes the black-wire cable from the battery side.
  - A 5-pin connector takes the pan motor's 4-wire plug ([photo 11](photos/11-upper-main-4pin.jpg)).
- **Other parts:** two power inductors marked `2R2`, and a crystal (`Y1`). Some small parts near the modem are covered in red staking glue.

### Switch and ribbon side

See [photo 17](photos/17-upper-main-switch-side.jpg).

- **Slide switch:** probably the power switch listed in the user manual.
- **Ribbon connector:** a wide flat-cable connector. The ribbon is marked `E305439-JF VW-1 80°C 30V` and runs to the camera ball.
- **4-wire connector:** orange, brown, black and yellow wires. This goes to the tilt motor. The pan motor uses the 5-pin connector on the other side.
- **Electrolytic capacitor:** 100µF 25V, marked `PXMD`.
- **BAT1:** a small yellow-wrapped coin cell with solder tabs. It's probably a backup battery for the clock. That's a guess.

## Camera board

### Heatsink side

See [photo 20](photos/20-cam-board.jpg) (heatsink on) and [photos 28](photos/28-under-heatsink.jpg) and [29](photos/29-under-heatsink-dram.jpg) (heatsink off).

- **Heatsink:** a finned aluminium heatsink, sitting on grey thermal paste over the processor and the RAM.
- **Processor:** Novatek `NT98560BG`, marked `2402-AJ` and `M3G18800`. This is a Novatek camera system-on-chip that encodes H.264 and H.265 video. Novatek pitches it at 2 to 5 megapixel IP cameras.
- **RAM:** Nanya `NT5CC128M16JR-EK`, marked `2350` and `32134400EW L TW`. This is 2 Gbit (256 MB) of DDR3L, the 1.35V low-voltage kind.
- **Date codes:** `2402` on the processor and `2350` on the RAM look like year and week codes (2024 week 2 and 2023 week 50). The board sticker is dated 2024-06-23.
- **SIM and microSD slots:** the black rectangular block at the bottom of the board (6 o'clock in [photo 20](photos/20-cam-board.jpg), 4 o'clock in [photo 18](photos/18-dome-split.jpg)). The two card slots are stacked on top of each other.
- **Connectors:**
  - a 40-pin flat-cable connector (marked `40P`)
  - a 2-pin connector next to the flat-cable connector, for the speaker (twisted red and black wires, visible in [photo 18](photos/18-dome-split.jpg))
- **Power inductor:** marked `4R7`.

### Sensor side

See [photo 30](photos/30-camera-board-front.jpg) and [photo 36](photos/36-ir-led-connections.jpg).

- **Image sensor:** a bare sensor in the middle of a gold-plated pad, under the lens holder. No markings are visible on it.
- **Flash memory:** Winbond `25Q256JVEQ` (W25Q256JV family), marked `2416`. This is 256 Mbit (32 MB) of SPI flash and likely holds the firmware.
- **Microphone:** soldered to the underside of the board, with a twisted red and black pair. It's at the top of [photo 36](photos/36-ir-led-connections.jpg).
- **Connectors:**
  - a 5-wire white cable to the PIR sensor board
  - a 10-wire black cable to the IR LED board
  - a 2-pin connector for the lens's IR-cut filter (twisted black and white pair, [photo 38](photos/38-lens-connection.jpg))
  - these are the "two tiny connectors" from [photo 21](photos/21-camera-connectors.jpg) that made the board hard to lift

## Lens

See [photo 37](photos/37-lens-assembly.jpg).

- A screw-in lens in a plastic holder with 2 screw ears.
- A twisted black and white pair comes out of the holder to a 2-pin plug. This is almost certainly the **IR-cut filter**: a small shutter that slides a filter in front of the sensor by day and out of the way at night, when the IR LEDs are on.

## PIR sensor board

See [photos 31 to 33](photos/31-pir-board-front.jpg).

- **PIR sensor:** a round metal can with a rectangular window. This is a pyroelectric infrared (PIR) motion sensor, the part that wakes the camera when something warm moves in front of it. It sits in a rubber ring in its own plastic holder ([photo 33](photos/33-pir-sensor-in-holder.jpg)).
- **Back of the board** ([photo 32](photos/32-pir-board-back.jpg)): connector `J2`, a part marked `F300` (`U2`), a transistor marked `A2H` (`Q1`), and a few resistors and capacitors. It's held to the holder by 2 screws.

## IR LED board

See [photos 34 and 35](photos/34-ir-led-board.jpg).

- **IR LEDs:** 8, marked `IR1` to `IR8`, in a half-ring around the lens. These light the scene at night.
- **Light sensor:** marked `CDS1`. This is the day/night sensor that decides when to switch to night mode. "CdS" normally means a cadmium sulphide photoresistor, but this part looks like a small chip with a visible die, and the board's connector carries I2C lines (`SDA`, `SDL`). So it may be a digital ambient light sensor. Not confirmed.
- **Status LED:** `LED1`, with pads marked `R` and `B`. Probably a red and blue status light.
- **Connector `J1`** (10 pins), labeled on the back: `NC`, `NC`, `R-`, `R+`, `B`, `R`, `SDL`, `GND`, `SDA`, `3.3V`. `R+` and `R-` are probably the IR LED supply. `B` and `R` probably drive the status LED. `SDL` is probably a misprint of `SCL`, the I2C clock line.

## Chips and modules

| Function | Marking | Board | Notes |
|---|---|---|---|
| 4G LTE modem | Quectel `EC25AFXDGA-128-SGAS` | Upper main | See above |
| Main processor | Novatek `NT98560BG` | Camera, under the heatsink | H.264/H.265 camera SoC |
| RAM | Nanya `NT5CC128M16JR-EK` | Camera, under the heatsink | 2 Gbit (256 MB) DDR3L |
| Flash | Winbond `25Q256JVEQ` | Camera, sensor side | 256 Mbit (32 MB) SPI NOR, firmware |
| Image sensor | No markings visible | Camera | Bare sensor |
| PIR sensor | Pyroelectric sensor in a metal can | PIR board | |
| Light sensor | `CDS1` | IR LED board | Possibly an I2C ambient light sensor |

## Battery

The battery is a sealed pack mounted inside the bottom cover. See [teardown step 2](teardown.md#step-2-the-battery-pack).

| | |
|---|---|
| Model | Battery-Li15 |
| Rating | 3.6V, 21.24Wh |
| Nominal capacity | 6000mAh |
| Minimum capacity | 5900mAh |
| Charging voltage | 5V~9V |
| Cell code | 1INR19/66-2 |
| Other markings | LARGE, plus a serial number (blurred in the photo) |
| Connector | 7-pin white connector, all red wires (to the USB port board) |
| Construction | Case appears ultrasonically welded shut; not serviceable |
| Measured voltage (dead unit) | Not measured |
| Charging test | With only the battery, bottom cover and USB board connected, a USB charger lit the charge LED. A USB meter showed 4.6V at 0.6A, so the pack was taking charge. The overnight result wasn't recorded, since the seized pan motor had already been found. |

The label's 5V~9V charging voltage, together with the pack charging straight from the USB board, suggests the charge controller is inside the battery pack. Not confirmed, since the pack is sealed.

**Cell code:** this is the IEC 61960 format, which decodes as follows:

- **1:** one cell in series
- **INR:** cylindrical Li-ion cell with a nickel-based cathode
- **19/66:** up to 19 mm in diameter and 66 mm tall
- **-2:** two cells in parallel

That's the size of an 18650 cell, so the pack is most likely two roughly 3000mAh 18650 cells in parallel. This hasn't been confirmed, since the pack is sealed. The 21.24Wh rating is 3.6V times the 5900mAh minimum capacity.

## Motors

| Motor | Location | Markings | Photo |
|---|---|---|---|
| Pan | Base ring of the upper body. It drives against the fixed gear ring in the base. | `20BYJ26 -30-085 5V NO:240601 HAISHENG CHANGZHOU CHINA`. 4 wires (yellow, orange, brown, black) to a 5-pin connector on the upper main board. | [09](photos/09-upper-base-ring.jpg), [08](photos/08-base.jpg), [11](photos/11-upper-main-4pin.jpg) |
| Tilt | Motor half of the camera ball, held by 2 screws | `HS 24BYJ28 -30-1534 5V DC 1/64 NO:240601`. 4 wires (orange, brown, black, yellow) through the ball's hollow pivot to a 4-pin connector on the switch side of the upper main board. | [27](photos/27-tilt-motor.jpg), [26](photos/26-motor-half-with-speaker.jpg) |

Both are small geared stepper motors. The number before "BYJ" is the motor's diameter in millimeters: the pan motor is 20 mm and the tilt motor is 24 mm. `5V` is the rated voltage, and `1/64` on the tilt motor is its gear ratio. Both labels carry the same `NO:240601` code, and the HS logo on the tilt motor matches the Haisheng name printed on the pan motor.

## Antennas

| Antenna | Type | Board connector | Photo |
|---|---|---|---|
| Main | External, on a threaded bulkhead connector in the base. Grey coax. | `J3` | [05](photos/05-antenna-adhesive.jpg), [06](photos/06-antenna-mount-removed.jpg) |
| Diversity | Flexible strip `SD9-DIV-V3.0-LR`, stuck inside the upper body. Black coax, soldered at the strip end. | `J6` (`DIV`) | [23](photos/23-upper-antenna-attach.jpg) |

## Other parts

- **Speaker:** a rectangular speaker in a rubber boot, in the motor half of the camera ball. Its wiring is a twisted red and black pair that runs out through the ball's hollow pivot and plugs into the 2-pin connector on the camera board, next to the flat cable. See [photo 26](photos/26-motor-half-with-speaker.jpg) and [photo 18](photos/18-dome-split.jpg).
- **Microphone:** soldered to the underside of the camera board. See [Camera board](#sensor-side).
- **SIM and microSD slots:** stacked, on the camera board in the camera ball. See [Camera board](#heatsink-side).

## Failure findings

**Suspected cause: the pan motor's gearbox has seized.**

The pan motor ([photo 09](photos/09-upper-base-ring.jpg)) is extremely hard to turn by hand, even when it's completely separated from the camera. The tilt motor ([photo 27](photos/27-tilt-motor.jpg)), tested the same way, turns easily. Because the pan motor is stiff even when it's off the camera, the gear ring in the base isn't the cause.

The pan motor's coils measured fine:

| Wire pair | Resistance |
|---|---|
| Orange to black | 28.6 Ω |
| Brown to yellow | 28.6 Ω |
| Orange to brown | Open |
| Orange to yellow | Open |
| Brown to black | Open |
| Black to yellow | Open |

That is what a healthy 4-wire stepper looks like:

- The orange and black wires are one coil, and the brown and yellow wires are the other.
- The two coils read exactly the same.
- No coil is broken, and the two coils aren't shorted to each other.

So the motor is electrically fine, and the fault is mechanical, inside its gearbox.

How this fits the symptoms:

- A seized pan motor explains why the camera powers on but won't move. That's at least true for pan. The tilt motor turns freely, so why tilt didn't move isn't explained yet.
- It could also explain the flat battery, if the camera kept trying to drive a motor that couldn't turn. This is a theory.

Some caveats:

- **The two motors aren't the same model.** The pan motor is a 20 mm 20BYJ26 and the tilt motor is a 24 mm 24BYJ28, and their gear ratios may differ. Some difference in how hard they turn by hand is normal. "Extremely hard" against "easy" is more than that would explain.
- **The motor doesn't explain the silent reset.** A hard reset gave no sound, and that has no obvious link to a bad motor. Something on the boards may also be at fault.
