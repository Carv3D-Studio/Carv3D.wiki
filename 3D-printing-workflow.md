**English** · [Deutsch](3D-printing-workflow-%28Deutsch%29)

From a finished model to a good print. Carv3D checks the model against **your** printer, so set that up first.

## 1. Tell Carv3D about your printer

**Maker → My printer …** stores the printer in the project: **Printer** (profiles of common manufacturers or **Custom printer**), **Material** (PLA, PETG, ABS, ASA, TPU 95A, PA6, PA12, PC, PLA-CF, PETG-CF or custom), print bed width and depth, maximum height, nozzle, layer height, **Shrinkage** and **Fit allowance**.

- **Fit allowance** is extra clearance for holes. 0.2 mm usually fits.
- **Shrinkage** makes holes larger. Leave it at 0 if unsure; it is an experience value, not a manufacturer figure.

![The My printer dialog](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-printer.en.webp)

## 2. Design for the printer

- Put functional details in with the **Maker hole** tool (**Shift + H**): screw holes, countersinks, heat-set insert pockets, nut and magnet pockets and real internal threads. Sizes come from hardware tables and your printer profile.
- Heat-set inserts are usually more reliable than printed threads below M6; a modeled thread starts at M6.
- Use **Draft** and rounded edges where they help printing. Use **Maker → Generators …** for a box with lid that prints without supports.

## 3. Check printability

**Maker → Check printability …** checks all bodies against your profile and explains each finding in plain words, often with a **Fix it** button:

- the part fits the **bed** and does not reach below it,
- the part does not **float** above the bed,
- **walls** are not thinner than your nozzle can print,
- **overhangs** and **bridges** are reported.

![A finding in the Printability dialog: the T-shaped part has overhangs under its plate](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-check.en.webp)

## 4. Preview and orient

**Maker → Print preview …** shows the part as it would print. The **Layer** slider steps through the layers, **Show overhangs** colours problem areas, and a line below gives the estimated filament weight and length, the overhang share and the number of bridges. **Best orientation** turns the parts so that as little support as possible is needed.

![The print preview bar: layer slider, overhangs shown in red, filament estimate and the slicer choice](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-preview.en.webp)

**Part too big for the bed?** **Maker → Split body …** cuts it in two, with optional alignment pins that get clearance so they fit when printed. [Splitting a body](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#515-splitting-a-body-with-alignment-pins)

## 5. Hand over to the slicer

In the print preview choose a slicer and press **Open in slicer**. The parts go as 3MF to PrusaSlicer, OrcaSlicer, Bambu Studio or Anycubic Slicer Next. **Save as file only** saves the 3MF instead. The file stays on your own computer.

The hand-over needs the start script of the beta package (keep its window open). If the slicer does not open, Carv3D saves the file: drag it into the slicer or open it there. You can always use **File → Export as 3MF …** or **Export as STL …** yourself. See [Saving and exporting](Saving-and-exporting).

## 6. Multi-colour prints

**Colors & materials …** (View menu) opens the colour library and the **Print colors (plan)**: bodies and colored faces grouped by colour, with estimated volume and filament in grams per colour. A multi-colour printer loads one filament per colour; without such a system the colour is display only. The surface choice (matt, gloss, metal, silk, translucent) only changes the on-screen look. **What is printed is the color.**

## Make fits work

1. Print a small test piece with the holes, pockets or threads you need.
2. If screws jam or wobble, change the **Fit allowance** in **My printer** and print again.
3. Test-print a thread before you rely on it.

## Manual

[Preparing for printing](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#12-preparing-for-printing) · [My printer](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#121-my-printer) · [Check printability](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#122-check-printability) · [Print preview and orientation](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#123-print-preview-and-orientation) · [Handing over to the slicer](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#124-handing-over-to-the-slicer)
