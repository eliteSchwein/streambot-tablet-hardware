# Streamding USB-C charging

J1 negotiates power over CC1/CC2 through the TPS25751D (U9). Its bidirectional high-voltage switch connects to the BQ25798 (U11). The charger feeds the protected 2S2P pack and supplies system power through the AP63205 5 V regulator. The BQ28Z610 (U6) monitors the two cell groups, balances them and controls the pack protection MOSFETs. The RP2350A can read U9 and U6 on I²C1. Its USB data pair goes to the CM5.

## Charge profile

| Setting | Initial value |
| --- | --- |
| USB-C PD sink | Up to 20 V / 3 A (60 W), with a 5 V fallback and lower-voltage fixed PDOs as available |
| Source role | Disabled in the initial image. The bidirectional path supports later OTG qualification. |
| Pack | Four Samsung INR21700-50E cells in 2S2P |
| Constant-voltage target | 8.34 V nominal (`VREG`, register 0x01). 8.34 V × 1.0065 ≈ 8.394 V at the BQ25798’s specified upper regulation tolerance for 2S. |
| Cell-group ceiling | 4.20 V per group, independently checked by U6 |
| Constant-current target | 4.00 A pack current at adequate input power and acceptable temperatures. Approximately 2.00 A per cell with balanced current sharing. |
| Charge termination | 0.20 A pack current (`ITERM`, register 0x09), based on the 98 mA per-cell standard-charge cutoff |
| Precharge | Start with 0.40 A pack current and verify the precharge threshold, safety timer and gauge recovery against the pack specification |
| Charge temperature | 0–45 °C cell surface, with charge current derating near the limits |

A 20 V contract is an input to the charger. At a 5 V or lower-power contract, the input-current limit reduces charge current, with system load taking priority. For a 3 A contract, start with a 2.85 A charger input-current limit to leave margin for regulation tolerance and controller overhead. Use the same margin principle for smaller contracts. [Samsung INR21700-50E specification](https://www.shorepowerinc.com/media/wysiwyg/files/samsung/datasheet/SAMSUNG-50E-21700-Datasheet.pdf) · [BQ25798 datasheet](https://www.ti.com/lit/ds/symlink/bq25798.pdf)

## Program the PD controller and pack gauge

1. In TI’s Application Customization Tool, select TPS25751D and BQ25798. Set fixed-PDO sink operation, prefer the 20 V fixed PDO, and cap the port request at 3 A. Set the charger values above, enable input-current limiting, disable BC1.2/HVDCP detection and verify the charger watchdog behavior. Map U9 GPIO0 to active-high `attachedassink` (event 75), with GPIO0 deasserted at reset. Set unused GPIOs to inputs and select the sink path through PPHV. ADCIN1/2 select SafeMode and I²C target address 0x20. Export **Generate Full Flash Binary** and program U10 at 7-bit address 0x50. [TI configuration tool](https://www.ti.com/tool/USBCPD-APPLICATION-CUSTOMIZATION-TOOL) · [TPS25751 technical reference](https://www.ti.com/lit/ug/slvucr8b/slvucr8b.pdf) · [TI reference design, section 3](https://www.ti.com/lit/ug/tiduey1c/tiduey1c.pdf)
2. Program and read back U10 before assembly, or use J13 with the board powered and no pack connected. For direct access, isolate U9 by opening R41/R42. J13 pins 1–4 are GND, SCL, SDA and 3.3 V reference from U9. Use 3.3 V open-drain signaling and treat the reference pin as a sense output. Refit R41/R42 after programming and power-cycle. Leave R52 open until charger configuration and reset behavior have been verified with a cell simulator.
3. In bqStudio, program U6 for 2S with two parallel 50E cells per group. Configure the matching chemistry ID, pack capacity and the 2 mΩ sense resistor, then calibrate both cell voltages, current and temperature. Enable balancing and verify cell overvoltage, undervoltage, overcurrent, short-circuit and temperature protection. Set the cell overvoltage protection conservatively enough to keep either group at or below 4.20 V after measurement tolerance. Set charge-temperature trips to enforce 0–45 °C including NTC measurement tolerance. Fit J10’s gauge thermistor and a separate Semitec 103AT-2 at J12 against the cells. U11’s reference TS divider provides an independent backup window of approximately 0–60 °C. U6 enforces the narrower Samsung temperature window. [BQ28Z610 datasheet](https://www.ti.com/lit/ds/symlink/bq28z610.pdf) · [BQ28Z610 technical reference](https://www.ti.com/lit/ug/sluua65e/sluua65e.pdf) · [Semitec 103AT-2](https://www.semitec-global.com/products/thermistor_at/)

## Verify on the bench

1. With R52 open and a programmable 2S cell simulator on J9, check J9 pin 1 (pack positive), pin 2 (group midpoint), and pin 3 (cell negative). Verify that the pack gauge reads each group correctly and Q1/Q2 isolate the pack on protection trips. Check that the charge-enable pin stays high with R52 open.
2. With the 5 V rail loaded, check PD orientation, 5 V fallback, 20 V negotiation, current throttling, and transition to battery power after unplugging. Read back `VREG`, `ICHG`, input limits and temperature settings from U11. Confirm their values through cold start, a PD hard reset, plug/unplug and watchdog expiration or recovery. Verify that charging stays disabled until the intended profile is active. Refit R52 for this test with the cell simulator after confirming the prior checks.
3. Verify current taper and termination, both thermistor paths, open and short sensor behavior, and charge cutoff when either cell group is high. Measure charger, inductor, receptacle, fuse, shunt and FET temperatures at 20 V input and 4 A pack charge with the expected system load. Start at reduced current until heat dissipation has been measured.
4. For a later dual-role image, set sink preference. Budget the initial 5 V source PDO from the AP63205 rail after local loads. For higher-voltage source PDOs, use U11 OTG via PPHV, size advertised current for the lowest allowed pack voltage and validate thermal behavior, the existing 5 A pack fuse, protection thresholds and cable role swaps. TI demonstrated 20 V source and sink using this IC pair. [TI reference design, figures 3-11 through 3-14](https://www.ti.com/lit/ug/tiduey1c/tiduey1c.pdf)

The production U10 binary and U6 data-flash image must be generated and validated for this hardware. New footprints are staged in the PCB. Route and thermally qualify the power paths and switching loops before fabrication. The TPS25751D footprint uses two separate exposed-pad nets and 0.30 mm thermal drills. Replicate the reference layout’s short VBUS/PPHV and converter loops, and review via-in-pad fill or other solder-wicking control with the assembler. Use `streamding-board_JLCPCB_BOM.csv` for current board assembly. The cell harness and its thermistors are off-board parts.
