# Reolink Go Ranger PT Teardown

A photo teardown of a dead Reolink Go Ranger PT, the 4G LTE pan/tilt camera with a battery and a solar panel. When this project started, I couldn't find any public teardown of this model, so this one documents how it comes apart, what's inside, and what failed. This also basically makes my other project, [reolink-fakertsp-to-blueiris](https://github.com/jerwah/reolink-fakertsp-to-blueiris), basically moot :-(

## The camera

| | |
|---|---|
| Product | Reolink Go Ranger PT (4G LTE, pan/tilt, battery + solar) |
| FCC ID | [2A4AS-2303A](https://fccid.io/2A4AS-2303A) |
| IC (Canada) | 28290-2303A |
| FCC model | 2303A ("IP Camera") |
| FCC grantee | EZTECH DIGITAL INC. (Reolink's US filing entity) |
| FCC grant date | 2023-06-14 |
| Cellular (per FCC filing) | LTE bands 2, 4, 5, 12, 13, 14, 66, 71, plus UMTS |
| Firmware | Current as of the end of November 2026 |

## How it died

It was in service for 16 months, powered by a Reolink Solar Panel 2 (6W). Symptoms:

- The camera powers on.
- The pan and tilt motors don't move at all.
- A hard reset gives no sound, even with the reset pin held in for more than 2 minutes.

## Contents

- [teardown.md](teardown.md): step-by-step disassembly with photos
- [components.md](components.md): boards, chips and modules found inside
- [photos/](photos/): full-resolution images, with smaller copies in [photos/thumbs/](photos/thumbs/) for the write-up

## Safety

- I'm not your mom. There's lithium batteries and they can go super-nova... don't be dumb and don't blame me if you're dumb. 

## Other references

- FCC filing (external photos, label location and user manual): https://fccid.io/2A4AS-2303A
- FCC internal photos: https://fccid.io/2A4AS-2303A/Internal-Photos/Internal-photos-6596710 (the filing has two internal photos documents; [the other one](https://fccid.io/2A4AS-2303A/Internal-Photos/Internal-photo-6596693) has the same photos but stops at figure 12, without the battery shown removed)
- Reolink support for the Go Ranger PT: https://support.reolink.com/

## License

The text and photos in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](LICENSE)). You're free to share and adapt them as long as you give credit. The license doesn't cover material linked from other sites, such as the FCC filing.

## Disclaimer

This is an independent teardown of a camera I own. It isn't affiliated with or endorsed by Reolink. Opening the camera voids any warranty. Follow these steps at your own risk.
