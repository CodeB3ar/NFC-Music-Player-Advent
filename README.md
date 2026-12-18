# NFC Business Card PCB — "Christmas Music on Tap"

A snowman-shaped PCB business card made for the Hack Club Advent program. Tap the card with a phone and it shares a URL to a Spotify playlist of the best Christmas tunes. A small LED on the card lights up while the phone is near, using power harvested from the phone's NFC field.

![3D view of the finished card](images/3d-view.png)

## What it can do

- **Share a link on tap:** the NT3H2111W0FHKH chip is an NFC Forum Type 2 tag (NTAG I2C plus 1K). You can write any URL to it with a phone app, such as a playlist link, your website, or your contact details.
- **Light up when tapped:** the chip harvests energy from the phone's NFC field and uses it to drive the LED, so the card needs no battery.
- **Work as a keepsake:** the board is shaped like a snowman, with two eyes and a small mouth cut through the board.

## Design choices

I made the board a snowman from two overlapping circles (about 116.12 mm × 80.08 mm) instead of a normal rectangle, so the card fits the Christmas and Hack Club Advent theme and is fun to keep. I put the antenna as a 25 mm × 48 mm, four-turn copper coil on the front layer in the middle of the body, with the silkscreen text inside the coil, because the antenna needs a clear area and the text should not cross the coil. I used a white solder mask with a black silkscreen and a script font ("Last Christmas") for the text "Christmas Music on Tap", "@Hackclub", and "#Advent", to match a snowy Christmas card. I placed the chip, LED, resistor, and capacitor together on the left side of the body, away from the antenna, so the parts stay compact and the small XQFN-8 chip is easy to route. I left the I2C pins (SDA, SCL) and the field-detect pin (FD) unconnected because the card only needs to store a URL and light the LED, so those pins are not used. The LED and its resistor sit between VCC/VOUT and VSS, so the LED turns on when the harvested voltage is high enough, and C1 sits across VCC and VSS to smooth the harvested supply. The board is a 1.6 mm, two-layer FR4 board, which is the standard thickness and the cheapest option from JLCPCB. Only two vias are needed, to let the inner end of the antenna coil cross to the bottom layer and back.

## Schematic

![Schematic in KiCad](images/schematic.png)

## PCB layout

![PCB layout in KiCad](images/pcb.png)

## 3D views

![3D view of the front](images/3d-view.png)

![Angled 3D view](images/3d-view-angle.png)

## Bill of Materials (BOM)

The JLCPCB BOM export is in [`production/bom.csv`](production/bom.csv). The pick-and-place file is `production/positions.csv`, and the Gerbers are in `production/NFC_business_card_PCB.zip`.

| Designator | Footprint | Qty | Value | LCSC Part # | Notes |
| --- | --- | --- | --- | --- | --- |
| U1 | NXP SOT902-3 XQFN-8 1.6×1.6 mm, 0.5 mm pitch | 1 | NT3H2111W0FHKH | C710403 | NFC tag with energy harvesting |
| C1 | 0603 | 1 | 47 | — | Supply capacitor across VCC and VSS |
| R1 | 0603 | 1 | R | — | Series resistor for the LED |
| D1 | 0805 | 1 | LED | — | Lights up from harvested power |
| AE1 | Etched NFC antenna, 25 × 48 mm | 1 | NFC_Antenna_25x48mm | — | Copper antenna on the PCB, not a part to buy |

`bom.csv` only has an LCSC part number for U1. C1, R1, and D1 have no LCSC part number yet, so add one for each (for example the parts you want to use) if you want JLCPCB to assemble the whole card. Otherwise, choose "Do Not Place" for them in the JLCPCB BOM tool and hand-solder them.

## How much it costs from JLCPCB

Prices from the JLCPCB quote page on 18 December 2026, in USD, for 5 boards:

| Order | Price |
| --- | --- |
| PCB only (2-layer, 116.12 × 80.08 mm, 1.6 mm, white solder mask, black silkscreen, LeadFree HASL) | **$9.80** |
| PCB only with the default green solder mask and OSP finish | $8.50 |
| Shipping estimate shown on the quote page (UPS Express Saver DDP) | $24.82 |

PCB-only breakdown: engineering fee $4.00, LeadFree HASL surface finish $1.30, board $4.50. The shipping estimate depends on your address; pick a cheaper shipping method if one is offered.

PCB assembly: JLCPCB's Economic PCBA service is not available with a white solder mask, so the quote uses **Standard PCBA**. With Standard PCBA turned on (top side, edge rails added by JLCPCB), the quote page showed a base price of **$10.40** before component costs. The final assembly price depends on the parts that JLCPCB matches from the BOM, and components are only added to the quote after you upload `bom.csv` and `positions.csv`.

## Repository contents

- `NFC-business-card-PCB.kicad_sch` — KiCad 10 schematic
- `NFC-business-card-PCB.kicad_pcb` — KiCad 10 PCB layout
- `libraries/` — custom symbol, footprint, and 3D model for the NFC chip and antenna
- `production/` — Gerber zip, `bom.csv`, `positions.csv`, `designators.csv`, and `netlist.ipc`
- `images/` — exported views of the schematic, PCB, and 3D model

The schematic, PCB, and 3D images were exported directly from KiCad 10 with `kicad-cli` (SVG to PNG for the schematic and PCB, 3D render for the board).
