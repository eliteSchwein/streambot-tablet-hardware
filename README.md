# Streamding Board

Open [streamding-board.kicad_pro](streamding-board.kicad_pro) in KiCad 10 with the standard symbol and footprint libraries installed. Start at the [system overview](streamding-board.kicad_sch) and double-click a sheet to open it. The [22-page schematic PDF](outputs/streamding-board.pdf) follows the same order.

**Layout in progress.** The current outline is from the RP2350 reference board. Many footprints are staged outside it. Placement, routing, design checks and hardware validation remain open.

## Schematic guide

| Pages | Subsystem | Where to start |
| --- | --- | --- |
| 2–3 | Battery and PD control | [Pack protection and standby](schematics/power/battery_protection.kicad_sch) and [I²C multiplexer](schematics/power/charger_input.kicad_sch) |
| 4–6 | Controller and compute module | [RP2350A and button](schematics/control/rp2350.kicad_sch), [CM5 connectors](schematics/control/cm5.kicad_sch) and [lighting](schematics/control/cm5_lighting.kicad_sch) |
| 7–10 | Power path | [USB PD](schematics/power/usb_pd.kicad_sch), [input priority](schematics/power/pd_power_mux.kicad_sch), [charger](schematics/power/battery_charger.kicad_sch) and [5 V rails](schematics/power/power_rails.kicad_sch) |
| 11–12 | Steam Deck LCD | [Panel and touch](schematics/display/display_panel.kicad_sch) and [backlight](schematics/display/display_backlight.kicad_sch) |
| 13–14 | M.2 Key E | [Wi-Fi and Bluetooth](schematics/wireless/m2_wifi.kicad_sch) and [optional buses](schematics/wireless/m2_wifi_io.kicad_sch) |
| 15–18 | USB and video bridges | [USB hubs and supplies](schematics/usb/) and [bridge power](schematics/framework/framework_power.kicad_sch) |
| 19–22 | [Framework bays](schematics/framework/) | Bays 1–2 carry DisplayPort and USB 3. Bays 3–4 carry USB 3 and charging power. |

## Parts and bring-up

- [JLCPCB assembly BOM](outputs/streamding-board_JLCPCB_BOM.csv) uses the schematic’s MPN and LCSC Part # fields. R1 and R9 are marked DNP. The original workbook in [docs/legacy](docs/legacy/) is for reference only.
- [USB PD commissioning](docs/USB-PD-commissioning.md) covers controller programming, pack protection and power limits.
- [LCD integration](docs/TV070WXM-display.md) covers J24, the kernel driver and the [device-tree overlay](firmware/streamding-tv070wxm-overlay.dts).
- [Project libraries](libraries/) include the CM5 and power parts, plus the Raspberry Pi symbols and footprints recovered from the original RP2350A design. The project tables resolve them relative to this directory. See [LICENSE.txt](LICENSE.txt) for the reference design credit and terms.

## Local checks

Run these commands from the project root. Review the PCB report for J1 hole clearances, the U52 footprint difference, the dangling track and via, and unrouted connections.

```sh
kicad-cli sch erc -o outputs/erc.rpt streamding-board.kicad_sch
kicad-cli pcb drc --schematic-parity -o outputs/drc.rpt streamding-board.kicad_pcb
kicad-cli sch export pdf -o outputs/streamding-board.pdf streamding-board.kicad_sch
```
