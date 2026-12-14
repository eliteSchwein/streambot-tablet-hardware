# Steam Deck LCD on Streamding Board

J24 accepts the BOE TV070WXM-TV1-3GP1 display used in the original LCD Steam Deck. The carrier incorporates the HAT circuit, so connect the panel directly to J24 with the upstream 39-contact Molex 0150150239 FFC. Use the same cable contact orientation as the HAT. The schematic uses Hirose physical pin numbering. The HAT's flipped footprint numbers the panel contacts from the other end, so its contact 1 corresponds to Hirose pad 39 and its contact 39 to pad 1. Confirm this correspondence with a continuity check on the cable and connector before applying power. [Upstream HAT](https://github.com/ScandentLLC/tv070wxm-hat/) · [Upstream PCB](https://github.com/ScandentLLC/tv070wxm-hat/blob/master/tv070hat.kicad_pcb)

## Signals on Raspberry Pi Compute Module 5

| Carrier function | CM5 signal |
| --- | --- |
| Video | MIPI1 D0–D3 and clock, connected to DSI1 |
| Touch data and clock | SDA0 / SCL0, RP1 GPIO38 / GPIO39, I²C6 |
| Touch HID address and interrupt | `0x38`, GPIO16 active low |
| Touch reset | CAM_GPIO1 / RP1 GPIO35, driven high to release reset |
| LCD reset | GPIO13, active low |
| Backlight PWM | GPIO12, RP1 PWM0 channel 0 |
| Optional M.2 UART | UART2 on GPIO4–7, TX, RX, CTS, RTS |
| Optional M.2 I²C | I²C3 on GPIO14 / GPIO15, SDA / SCL |

The BH1750 and NeoPixel retain their previous connections. This mapping and overlay target Raspberry Pi CM5. ArmSoM pin multiplexing and its kernel configuration require separate verification. [CM5 data sheet](https://pip-assets.raspberrypi.com/categories/944-raspberry-pi-compute-module-5/documents/RP-008180-DS-8-cm5-datasheet.pdf)

## Linux

Build a Raspberry Pi kernel with the `boe,tv070wxm-tv1-3gp1` driver. The upstream project provides a patch for Raspberry Pi's `rpi-6.12.y` tree and uses `CONFIG_DRM_PANEL_BOE_TV070WXM=m`. Build the [carrier overlay](../firmware/streamding-tv070wxm-overlay.dts) against a CM5 base tree with exported symbols. Run the commands from the project root. [Upstream kernel patch](https://github.com/ScandentLLC/tv070wxm-hat/blob/master/linux-rpi-6.12.y-panel-boe-tv070wxm.patch)

```sh
dtc -@ -I dts -O dtb -o streamding-tv070wxm.dtbo firmware/streamding-tv070wxm-overlay.dts
sudo install -m 0644 streamding-tv070wxm.dtbo /boot/firmware/overlays/
```

Set these lines in `/boot/firmware/config.txt` alongside any board-specific settings.

```ini
display_auto_detect=0
dtoverlay=vc4-kms-v3d-pi5
dtoverlay=streamding-tv070wxm
```

The overlay requests a 270° panel orientation. If the desktop rotates the picture and touch independently, bind the touch device to the actual DSI output reported by the compositor.

## Layout and bring-up

U62 supplies the display from its dedicated 5 V / 2 A buck rail, `DISPLAY_5V`. U56 and U57 derive the 3.3 V and 1.8 V panel rails from it. Check voltage at the backlight driver and total system current with the display at full brightness and USB loads attached. U61 is the TPS92381, the four-channel version of the HAT's TPS92380. The fourth sink is grounded as specified for unused outputs. The current resistor sets 20 mA per populated string. Confirm stable startup, VLED and backlight switching behavior before connecting the LCD. [TPS9238x datasheet](https://www.ti.com/lit/ds/symlink/tps92381.pdf) · [JLCPCB TPS92381PWPR](https://jlcpcb.com/partdetail/TexasInstruments-TPS92381PWPR/C3191065)

Route the DSI pairs as 100 Ω differential traces over a continuous reference plane with the chosen fabrication stack-up. Keep the lanes short, balance each pair, match lane delay at the panel, and preserve the return path through the FFC ground contacts. Place the input and output capacitors near the driver, restrict the switch-node copper, and join the analog return through NT1 near the driver. New footprints are staged in the carrier PCB for placement and routing.

Circuit adapted from Scandent LLC's CC0 hardware. The separate device-tree overlay is GPL-2.0-only.
