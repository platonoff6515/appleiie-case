# Apple IIe — 3D-printable case

[Русская версия](README.ru.md)

A replica of the **Apple IIe** case for the original 820-0064-B (NTSC) motherboard and a keyboard with MX switches ([apple2e-keyboard](https://github.com/platonoff6515/apple2e-keyboard)). Outside it follows the original. Inside it is redesigned: one large bottom tub, while the keyboard module and the cover over the boards come off without screws and are held by magnets.

![Assembled with keyboard](docs/fit_assembled.jpg)

> **Status: in development, not yet printed.** The models have been fit-checked in CAD (motherboard, keyboard, power supply), but the case has not been physically assembled. Read "Limitations" before printing.

## Parts

| Part | File | Size, mm | What it is |
|---|---|---|---|
| Tub | [`stl/tub.stl`](stl/tub.stl) | 387 × 451 × 103 | bottom and all walls below the parting line; crossbar between the module and the cover; rear panel as on the original; standoffs for the motherboard and power supply; keyboard supports; magnet ledges |
| Keyboard module | [`stl/keyboard_module.stl`](stl/keyboard_module.stl) | 380 × 144 × 41 | bezel around the keys, RESET opening, LED boss to the left of Open Apple; the keyboard mounts to it |
| Top cover | [`stl/top_cover.stl`](stl/top_cover.stl) | 374 × 281 × 27 | top with the vent grille and recessed panel; lifts off for access to the expansion slots |
| Rear wall plugs | [`stl/plugs/`](stl/plugs) | — | 12 plugs for the connector openings in 6 files: the name gives the opening numbers and the quantity to print (`plug_01-02-03-04_x4.stl` means 4 pcs) |

[`stl/assembly_preview.stl`](stl/assembly_preview.stl) is all three parts assembled, for viewing only.

![Disassembled](docs/disassembled_front_right.jpg)

| | |
|---|---|
| ![Front left](docs/front_left.jpg) | ![Rear](docs/rear.jpg) |
| ![Top](docs/top.jpg) | ![Tub](docs/tub.jpg) |

![Left side](docs/left_side_ortho.jpg)

## Split for Ender-5 Max (400 × 400 × 400)

Only the tub does not fit on this bed, so it is split in two: [`stl/ender5max/tub_1.stl`](stl/ender5max/tub_1.stl) (front, 387 × 237 × 101) and [`stl/ender5max/tub_2.stl`](stl/ender5max/tub_2.stl) (rear, 387 × 219 × 103). The keyboard module and the top cover print in one piece.

The joint is a tongue and groove plus 14 glued pins cut from 1.75 mm filament; the wall is thickened to 6.2 mm on the inside along the seam. For printing and assembly see [`stl/ender5max/README.md`](stl/ender5max/README.md). The joint has not been test-printed yet: check the fit (0.15 mm clearance) first.

![Tub in two parts](docs/split_tub.jpg)

## Split for a 200 × 200 × 200 build volume

12 pieces in [`stl/200/`](stl/200): tub — 6, keyboard module — 2, top cover — 4. Same joint: tongue and groove plus glued pins from 1.75 mm filament. For printing and assembly see [`stl/200/README.md`](stl/200/README.md).

![Pieces for a 200 mm bed](docs/split_200.jpg)

Not test-printed yet. Note:
- the widest piece is 197.5 mm — check the real printable area of your printer; there is no room for a skirt or brim;
- the joint between the keyboard module halves is the weakest: because of the key opening it is only two narrow strips and 2 pins.

## How it goes together

- **Keyboard module and top cover** rest on the tub along the line where the rounded edge turns into the wall, so the seam is barely visible from outside. They are held by 15 pairs of 6 × 2 mm neodymium magnets in the tub ledges and under the shell, and located by Ø3 mm pins, two per part.
- **Keyboard** is fastened to the module from below with four M3 screws into M3 × 5.7 heat-set inserts (Ø4.1 hole). Tilt is 12°, as on the original. The module comes off together with the keyboard. The keyboard connector (26-pin IDC) is on the underside of its board, so the ribbon cable goes straight down to the motherboard.
- **Supports under the middle of the keyboard.** Two posts rise from the tub floor with 3M Bumpon SJ5302 rubber feet (Ø7.9 × 2.2) glued on top. The board rests on them while typing and does not flex.
- **Motherboard** is mounted as in the original: 4 screws at the rear edge, while at the front and middle it rests on 6 supports where the original has plastic clips. Support positions come from Apple's drawing of the base.
- **Power.** A Mean Well RT-65 supply sits to the left of the motherboard; the rear wall takes an AC-014 inlet (C14 with fuse and switch).

| | |
|---|---|
| ![Tub with internals](docs/fit_open.jpg) | ![Module with keyboard](docs/fit_keyboard_module.jpg) |
| ![Module from below](docs/fit_keyboard_module_below.jpg) | ![Keyboard supports](docs/kb_supports.jpg) |
| ![LED boss](docs/led_block.jpg) | ![RESET](docs/reset.jpg) |

## Rear wall

The 12 expansion openings follow Apple's base drawing 805-0556-B: D-sub and octagonal openings, all with screw slots. There is also a cutout for the motherboard connectors (video, cassette, game I/O) and an opening for the power inlet. Openings are closed with snap-in plugs, as on the original. The plugs are already laid face down for printing.

![Rear wall](docs/rear_ortho.jpg)

| | |
|---|---|
| ![Openings without plugs](docs/rear_slots.jpg) | ![DB-25 plug](docs/plug.jpg) |

## What you need

| Item | Qty |
|---|---|
| Neodymium magnets 6 × 2 mm | 30 |
| Ø3 mm pins (e.g. pieces of filament) | 4 |
| M3 × 5.7 heat-set threaded inserts (Ø4.6 outer) | 4 |
| M3 screws | 4 |
| 3M Bumpon SJ5302 rubber feet | 2 |
| Mean Well RT-65 power supply and AC-014 inlet | 1 each |

## Limitations

- **The parts are larger than a typical printer bed.** The tub is 387 × 451 mm; the module and cover do not fit on 250 × 250 either. Splits are provided for 400 × 400 (Ender-5 Max) and 200 × 200 × 200.
- **Rear openings** are taken from the drawing of the European version of the base, and their height was set from a photo with ±2 mm accuracy. Check them against a real motherboard and connectors before printing.
- **Vent slots** on the sides go all the way through; the original has ventilation in their place.

## Origin and license

The outer shape is based on the [Apple IIe](https://www.thingiverse.com/thing:1713038) 3D model by **Charles Mangin**, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The model was split into parts and extended with mounts, standoffs and a rear wall.

The files in this repository are a derivative work under the same **CC BY-SA 4.0** license: you may use, modify and sell them as long as you credit the authors (Charles Mangin and this project) and keep the license. Apple and Apple IIe are trademarks of Apple Inc. This project is not affiliated with Apple.
