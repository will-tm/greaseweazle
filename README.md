<div align="center">

# Greaseweazle V4.1

**A 46 × 29 mm two-layer USB-C board for reading and writing floppy disks at the raw flux level.**

<img src="assets/pcb-iso.png" alt="Greaseweazle board with the keyed floppy header at the back, USB-C on the right and four-pin drive power connector at the front" width="640">

</div>

This layout is based on the Greaseweazle V4.1 fabrication files and George R. M.’s schematic in `GW_V41_231112.zip`. Open [GW.kicad_pro](GW.kicad_pro) in KiCad 10. The project includes the symbol and footprint libraries and [STEP models](GW.3dshapes) for J1, J3 and J4. Install KiCad’s standard 3D libraries for the other components.

## Assembly

- Use 1.6 mm FR-4, 1 oz copper and green solder mask. Components mount on both sides.
- Fit an 8 MHz crystal at Y1.
- Leave position 5 empty on the [J1 floppy header](https://datasheet.lcsc.com/datasheet/pdf/e4b3b702547318c5e76936ba3785cb23.pdf) for the cable key. Allow 2.4 mm of overhang on each side of the PCB for the 50.8 mm housing.
- J3 takes an [HRO TYPE-C-31-M-12 USB-C receptacle](https://datasheet.lcsc.com/datasheet/pdf/9e56b777c022540fcce7c7f67825f55e.pdf).
- J4 is the [A2540WR-04P1 right-angle floppy drive power connector](https://datasheet.lcsc.com/datasheet/pdf/abf1afe1fa67d2fd4981e499554f7a84.pdf). Its pins have a 2.50 mm pitch. The PCB has 1.00 mm holes on 2.54 mm centers.

When updating the PCB from the schematic, leave out fiducials FID1–FID3 and mounting holes MK1–MK4.

For firmware, host tools and drive setup, see the [Greaseweazle wiki](https://github.com/keirf/greaseweazle/wiki).

## Releases

Push a new tag such as `v0.1.0` on a commit in `main` to publish a [GitHub release](https://github.com/will-tm/greaseweazle/releases) with a Gerber ZIP containing separate plated and non-plated drill files.
