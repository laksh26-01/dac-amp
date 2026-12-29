# DAC and amplifier

**Status: ongoing, in the design stage.** The main parts are chosen and three cases are drawn in 3D. The circuit board comes next.

This is a design for a pocket DAC (digital-to-analog converter) and headphone amplifier. It will play music over Bluetooth, over USB from a PC, or from a microSD card.

## How it works

1. The ESP32-S31 receives the music and sends it on as digital audio.
2. The CS43131 turns that into an analog signal and makes it strong enough for headphones.

## Main parts

| Job | Part |
| --- | --- |
| Main chip | ESP32-S31-WROOM-1 module (Bluetooth, USB and microSD) |
| DAC and headphone amplifier | Cirrus Logic CS43131 |
| Low-noise power for the audio | TI TPS7A20 |
| Main 3.3 V power | TI TPS63001 |
| Battery charger | TI BQ24072, set to about 400 mA |
| Battery gauge (optional) | MAX17048 |
| Screen | 0.91-inch OLED, 128 × 32 |
| Connections | USB-C, 3.5 mm headphone jack, microSD slot |

## Case ideas

| Case | Size | Headphone jack | Battery |
| --- | --- | --- | --- |
| Bar A | 22 × 19 × 118 mm | On the side | 14500 cell, about 800 mAh |
| Bar B | 22 × 19 × 117 mm | Inside the volume wheel | 14500 cell, about 800 mAh |
| Card | 86 × 54 × 8 mm | On the top edge | Flat 503450 LiPo, about 1000 mAh |

The cases are aluminium, with a plastic part over the antenna so Bluetooth can get out.

## Battery

- **Bars:** the cell sits in a cartridge that slides out, so a second one can be swapped in. One should last about 5 to 6 hours, and two about 10 to 12 hours.
- **Card:** the battery stays inside and should last about 6 to 8 hours.
- Every cell needs a built-in protection board.

The battery times are estimates and have not been measured yet.

## Next steps

- [ ] Test the ESP32-S31 on a development board: Bluetooth, USB audio and music from microSD
- [ ] Check that everything fits, and choose which case to build first
- [ ] Choose the sensor for the volume wheel
- [ ] Draw the circuit and the circuit board

The circuit diagram and photos will be added here as the project moves forward.
