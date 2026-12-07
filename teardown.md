# Teardown steps

Photos are in [photos/](photos/), numbered in the order they were taken. Serial numbers, the modem IMEI and the QR codes on the factory stickers are blurred. Click any photo to open the full-size version.

The camera comes apart in this order:

1. Bottom cover
2. Battery pack, which comes off with the bottom cover
3. Antenna connector
4. Base, separated from the upper body
5. Upper main board
6. Camera ball, split into halves, then removed from its mount
7. Camera board
8. Lens, PIR sensor board, IR LED board and heatsink, off the camera board

**Pan** means turning left and right. **Tilt** means turning up and down. The camera has one motor for each.

## Step 1: Remove the bottom cover

The bottom cover is held on by **6 self-tapping M2x5 screws** around its edge. After you remove them, pry the cover off gently with a spudger. I found no clips.

The bottom label shows the product name (IP Camera), model (Reolink Go Ranger PT), charging voltage (5V DC), FCC ID 2A4AS-2303A and IC 28290-2303A. There's a brass threaded mounting insert in the center.

[![Step 1: bottom cover with its 6 screws and the product label](photos/thumbs/01-bottom-cover.jpg)](photos/01-bottom-cover.jpg)

The battery is mounted on the inside of the cover, so two cables still tie the cover to the camera body. Unplug both before you pull the cover away.

**7-pin white connector, all red wires.** This cable runs from the battery to the small board behind the USB port. That board is held in place by 2 screws.

[![The 7-pin red-wire connector on the USB port board](photos/thumbs/03-7pin-connector.jpg)](photos/03-7pin-connector.jpg)

**9-pin locking white connector, all black wires.** This cable runs up into the camera body. It's a locking connector, so release the latch before pulling.

[![The 9-pin black-wire locking connector beside the battery](photos/thumbs/04-9pin-connector.jpg)](photos/04-9pin-connector.jpg)

## Step 2: The battery pack

The battery pack stays attached to the inside of the bottom cover.

[![Battery pack mounted inside the bottom cover](photos/thumbs/02-battery-pack.jpg)](photos/02-battery-pack.jpg)

- The two screws at the ends of the battery label don't appear to hold anything.
- The battery case appears to be ultrasonically (sonic) welded shut, so the pack isn't serviceable. If the pack is bad, you'd have to replace the whole thing or maybe dremel it out carefully (You're braver than me if you try - I am not a lawyer if you dremel in, you explode at your own risk).

See [components.md](components.md#battery) for the full battery label.

## Step 3: Free the antenna connector

The external antenna connector is a threaded bulkhead connector. It's held to the base by a **hex nut and washer**. Its thin grey coax cable is stuck down in a channel with a **red rubbery adhesive**.

[![Red rubbery adhesive holding the antenna cable in its channel](photos/thumbs/05-antenna-adhesive.jpg)](photos/05-antenna-adhesive.jpg)

1. Remove the hex nut and washer from the outside.
2. Push the connector into the body.
3. Scrape the red adhesive off the cable with a pick or small screwdriver until the cable is free. Go slowly, since the coax is thin.

[![Antenna connector pushed inside, adhesive being scraped off the cable](photos/thumbs/06-antenna-mount-removed.jpg)](photos/06-antenna-mount-removed.jpg)

## Step 4: Separate the base from the upper body

The antenna cable and the 9-pin cable both run up through the **center hole** into the upper body. They both fit through the hole, but only one at a time. Feed the antenna connector through first, then the 9-pin plug, or the other way around.

[![Center hole, with the 9-pin cable and grey antenna cable passing through and the 3 ring screws](photos/thumbs/07-through-to-dome.jpg)](photos/07-through-to-dome.jpg)

Remove the **3 screws and the center ring** to separate the base from the upper body.

The **base** holds a large gear ring that stays still. The pan motor in the upper body drives a small gear against this ring, which turns the whole upper body left and right.

[![Base, showing the fixed gear ring the pan motor drives against](photos/thumbs/08-base.jpg)](photos/08-base.jpg)

The bottom of the upper body is a ring that carries the **pan motor**, a 20BYJ26 stepper:

[![Upper body base ring with the pan stepper motor](photos/thumbs/09-upper-base-ring.jpg)](photos/09-upper-base-ring.jpg)

With the ring off, you can get to the **upper main board** inside the upper body:

[![Upper body opened, showing the upper main board](photos/thumbs/10-upper-main.jpg)](photos/10-upper-main.jpg)

## Step 5: Remove the upper main board

The upper main board is held on by **2 screws**. Before lifting it, disconnect the cables below.

[![Upper main board in place, with the J3 and J6 antenna cables, the 9-pin cable coming in, and the pan motor plug already removed](photos/thumbs/12-upper-main-in-place-a.jpg)](photos/12-upper-main-in-place-a.jpg)

The photo above shows the board in place:

- The pan motor plug has already been removed from its connector at the top of the board.
- The other end of the 9-pin cable comes in on the left.
- The two antenna coax cables both run across the modem. Each one is stuck down with the same red rubbery adhesive as in step 3.

### The pan motor connector

The pan motor's connector has **5 pins, but the plug only has 4 wires**. The cable runs down to the pan stepper motor.

[![Pan motor connector on the upper main board](photos/thumbs/11-upper-main-4pin.jpg)](photos/11-upper-main-4pin.jpg)

### The flat ribbon cable

The ribbon's other end runs up into the camera ball (see step 6).

[![Flat ribbon cable on the other side of the upper main board](photos/thumbs/14-upper-ribbon.jpg)](photos/14-upper-ribbon.jpg)

### The two antenna cables

Both cables use small snap-on coax connectors.

- **`J3` (grey coax):** goes to the threaded external antenna connector in the base (step 3).
- **`J6` (black coax):** goes up to a flexible antenna strip stuck to the inside wall of the upper body. The coax is soldered to the strip, so unplug it at `J6` instead.

[![Black J6 coax soldered to the flexible antenna strip marked SD9-DIV-V3.0-LR](photos/thumbs/23-upper-antenna-attach.jpg)](photos/23-upper-antenna-attach.jpg)

Another angle of the board in place: [13](photos/13-upper-main-in-place-b.jpg).

Once it's out, the board has the LTE modem on one side and the power switch and ribbon connector on the other:

[![Upper main board, modem side](photos/thumbs/16-upper-main-modem-side.jpg)](photos/16-upper-main-modem-side.jpg)

[![Upper main board, switch and ribbon side](photos/thumbs/17-upper-main-switch-side.jpg)](photos/17-upper-main-switch-side.jpg)

## Step 6: Open the camera ball and remove it

Split the ball **before** removing its mount. The ball won't come out of the mount in one piece.

### Split the ball

**4 screws** hold the two halves of the camera ball together. The front half holds the tilt motor and the speaker. The back half holds the camera board.

[![Camera ball split open: tilt motor in the front half, camera board in the back half](photos/thumbs/18-dome-split.jpg)](photos/18-dome-split.jpg)

The screws are partly held in place by the **rubber gasket** between the halves. Take care not to tear or stretch the gasket, since it's what keeps water out.

[![Close-up of the rubber gasket and a screw boss](photos/thumbs/19-dome-gasket.jpg)](photos/19-dome-gasket.jpg)

### Remove the ball mount

With the upper main board out, you can see the black mount that holds the camera ball. It's held in by **6 screws**, circled in red below.

[![The ball mount's 6 screws, circled in red](photos/thumbs/24-ball-mount-6-screws.jpg)](photos/24-ball-mount-6-screws.jpg)

[![The ball mount after removal](photos/thumbs/25-ball-mount-removed.jpg)](photos/25-ball-mount-removed.jpg)

### The motor half

The motor half holds the tilt motor and the speaker:

- The speaker sits in a rubber boot.
- The tilt motor wires and the speaker's twisted red and black pair run out through the **hollow pivot** on the side of the ball. A rubber grommet seals the pivot.

[![Motor half of the ball, with the speaker in its rubber boot and wires running through the hollow pivot](photos/thumbs/26-motor-half-with-speaker.jpg)](photos/26-motor-half-with-speaker.jpg)

The **tilt motor** is a 24BYJ28 stepper held by **2 screws**:

[![Tilt stepper motor, 24BYJ28](photos/thumbs/27-tilt-motor.jpg)](photos/27-tilt-motor.jpg)

## Step 7: Camera board and sensor

The camera board is held by **6 screws**. The black rectangular block at the bottom of the board is the SIM and microSD holder: the two slots are stacked.

[![Camera board in the back half of the ball](photos/thumbs/20-cam-board.jpg)](photos/20-cam-board.jpg)

Two **tiny connectors** underneath the board make it very hard to lift far enough to see the image sensor.

[![The two small connectors under the camera board](photos/thumbs/21-camera-connectors.jpg)](photos/21-camera-connectors.jpg)

[![Image sensor visible through the lens mount, with the board lifted partway](photos/thumbs/22-camera-sensor.jpg)](photos/22-camera-sensor.jpg)

## Step 8: Strip the camera board

With the board fully out, everything in the front of the ball is plugged into it: the lens, the PIR sensor board and the IR LED board.

### The sensor side

[![Camera board, sensor side, with the PIR board cable plugged in](photos/thumbs/30-camera-board-front.jpg)](photos/30-camera-board-front.jpg)

[![Camera board with the IR LED board's 10-wire cable and the lens's 2-wire cable](photos/thumbs/36-ir-led-connections.jpg)](photos/36-ir-led-connections.jpg)

- The bare image sensor sits on the gold-plated pad in the middle.
- The chip at the top right is the Winbond flash that holds the firmware.
- The white 5-wire cable goes to the PIR sensor board, and the black 10-wire cable to the IR LED board.
- The twisted red and black pair at the top of the second photo is the microphone, soldered to the underside of the board.

### The lens

The lens unplugs from a 2-pin connector. Its twisted black and white pair almost certainly drives the IR-cut filter, which swaps between day and night mode.

[![Lens in its holder, with the IR-cut filter cable](photos/thumbs/37-lens-assembly.jpg)](photos/37-lens-assembly.jpg)

[![Lens cable plugged into the camera board](photos/thumbs/38-lens-connection.jpg)](photos/38-lens-connection.jpg)

### The PIR sensor board

The PIR (motion) sensor is the round metal can with the rectangular window. Its board is held in a plastic holder by 2 screws.

[![PIR sensor in its plastic holder](photos/thumbs/33-pir-sensor-in-holder.jpg)](photos/33-pir-sensor-in-holder.jpg)

[![PIR board, sensor side](photos/thumbs/31-pir-board-front.jpg)](photos/31-pir-board-front.jpg)

[![PIR board, component side, in the holder](photos/thumbs/32-pir-board-back.jpg)](photos/32-pir-board-back.jpg)

### The IR LED board

A half-ring of 8 infrared LEDs sits around the lens. The same board carries the day/night light sensor (`CDS1`) and the status LED (`LED1`).

[![IR LED board, LED side](photos/thumbs/34-ir-led-board.jpg)](photos/34-ir-led-board.jpg)

[![IR LED board, back, with its labeled connector](photos/thumbs/35-ir-led-board-back.jpg)](photos/35-ir-led-board-back.jpg)

### Under the heatsink

The heatsink lifts off the other side of the board. Under the grey thermal paste are the **Novatek NT98560** processor and the **Nanya** DDR3L RAM.

[![Novatek NT98560BG processor and Nanya RAM, heatsink removed](photos/thumbs/28-under-heatsink.jpg)](photos/28-under-heatsink.jpg)

[![Close-up of the Nanya RAM](photos/thumbs/29-under-heatsink-dram.jpg)](photos/29-under-heatsink-dram.jpg)

See [components.md](components.md#camera-board) for every marking.

## Reassembly

This camera was already dead, so it was never put back together. If you're repairing one, these are the things to watch for:

- the red adhesive on the antenna cables
- the order the two cables go through the center hole (step 4)
- the rubber gasket in the camera ball (step 6)
