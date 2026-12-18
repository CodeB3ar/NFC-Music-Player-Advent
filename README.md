# NFC Business Card PCB — "Christmas Music on Tap"

A snowman-shaped PCB business card made for the Hack Club Advent program. Tap it with a phone to share a URL to a Spotify playlist of Christmas music. An LED lights up while the phone is near, using power from the phone's NFC field. The card needs no battery.

![3D view of the card](images/3d-view.png)

## What it can do

- **Share a link on tap:** the NT3H2111W0FHKH chip is an NFC tag. Write a playlist link, your website, or your contact details to it with a phone.
- **Light up:** the chip harvests energy from the phone and turns on the LED.
- **Look fun:** the board is a snowman with two eyes and a mouth cut through it.

## Design choices

I made the board a snowman from two circles (116.12 × 80.08 mm) to match the Christmas and Advent theme. I put the 25 × 48 mm four-turn copper antenna on the front layer with the text inside the coil, so the text does not cross the antenna. I used a white solder mask, black silkscreen, and a script font for "Christmas Music on Tap", "@Hackclub", and "#Advent" to match a snowy card. I placed the small parts together on the left side, away from the antenna. I left the I2C and field-detect pins unconnected because the card only needs to share a link and light the LED. C1 sits across VCC and VSS to steady the power, and the LED and R1 sit between VCC and VSS so the LED lights from the harvested power. The board is 1.6 mm thick, two-layer FR4, which is standard and cheap at JLCPCB. It has only two vias, where the inner end of the coil crosses to the bottom layer.

## Images

![Schematic in KiCad](images/schematic.png)

![PCB layout in KiCad](images/pcb.png)

![Angled 3D view](images/3d-view-angle.png)

## Bill of Materials (BOM)

The JLCPCB export is in [`production/bom.csv`](production/bom.csv). The pick-and-place file is `production/positions.csv`, and the Gerbers are in `production/NFC_business_card_PCB.zip`.

| Designator | Footprint | Qty | Value | LCSC Part # |
| --- | --- | --- | --- | --- |
| U1 | XQFN-8, 1.6×1.6 mm | 1 | NT3H2111W0FHKH | C710403 |
| C1 | 0603 | 1 | 47 | — |
| R1 | 0603 | 1 | R | — |
| D1 | 0805 | 1 | LED | — |
| AE1 | Etched 25 × 48 mm antenna | 1 | NFC_Antenna_25x48mm | — |

AE1 is copper on the PCB, not a part to buy. `bom.csv` only has an LCSC part number for U1. If JLCPCB should assemble the whole card, add LCSC part numbers for C1, R1, and D1. Otherwise, choose "Do Not Place" for them and hand-solder them.

## Cost from JLCPCB

Prices on 18 December 2026, for 5 boards:

| Order | Price |
| --- | --- |
| PCB only (2-layer, 116.12 × 80.08 mm, 1.6 mm, white mask, LeadFree HASL) | **$9.80** |
| PCB only with default green mask and OSP finish | $8.50 |
| Shipping estimate shown on the quote page (UPS Express Saver DDP) | $24.82 |

The $9.80 is $4.00 engineering fee, $1.30 surface finish, and $4.50 for the boards. Shipping depends on your address, so pick a cheaper option if one is offered.

For assembly, Economic PCBA does not support a white solder mask. With Standard PCBA turned on (top side, edge rails added by JLCPCB), the quote page showed **$10.40** before part costs. Part costs appear only after you upload `bom.csv` and `positions.csv`.

## Files

- `NFC-business-card-PCB.kicad_sch` and `.kicad_pcb` — KiCad 10 project
- `libraries/` — custom symbol, footprint, and 3D model
- `production/` — Gerber zip, `bom.csv`, `positions.csv`, `designators.csv`, and `netlist.ipc`
- `images/` — schematic, PCB, and 3D views exported from KiCad 10
