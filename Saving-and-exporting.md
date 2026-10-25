**English** · [Deutsch](Saving-and-exporting-%28Deutsch%29)

What to save, what to export, and what you can bring in.

## The short rule

**Save the `.carv` project. Export for everything else.** The `.carv` file is your editable master. Mesh exports (STL, 3MF) are not intended as masters, so keep the project file even after you have exported.

## Projects (`.carv`)

- **File → Save project** writes an editable `.carv` file with exact geometry, body names, colours, sketches, paths, construction planes, appearances and the printer profile. Your browser puts the file in its download folder.
- **File → Open project …** opens a `.carv` file, or drag it onto the window. Opening replaces the current document.
- Older project files keep opening in newer versions. A project from a newer version asks you to update the app.

## Automatic backup

Carv3D saves your work automatically in the browser's storage. After a crash or an accidentally closed tab the next start asks **Restore your work?**, with the time and the number of bodies. **Restore** continues there, **Start fresh** begins anew.

This backup lives only in that browser. It does **not** replace saving the project as a file. Data loss cannot be excluded in an early beta: keep `.carv` files and an extra copy in STEP or 3MF for important work.

## Export

**File → Export as STL …**, **Export as 3MF …** and **Export as STEP …** (and the **Export STL** button) write all **visible** bodies. Hidden bodies are not exported.

| Format | Use it for |
| --- | --- |
| **3MF** | Preferred for current slicers: millimetres, Z up, with colours and body names. Multi-colour files carry one colour per body and per colored face. |
| **STL** | The most widely understood mesh format (binary, Z up). |
| **STEP** | Exact solid geometry for other CAD programs. Mesh bodies cannot be exported as STEP. |

Colours in 3MF: for slicers of the same family (Bambu Studio, OrcaSlicer, Anycubic Slicer Next) the file also carries the filament number per object. The result was confirmed on screen in Anycubic Slicer Next only. Check the colours in your slicer before a multi-colour print. Details: [Colors and materials](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#8-colors-and-materials).

## Import

**File → Import model (STL, OBJ, 3MF, STEP, SVG, DXF) …**, or drag a file onto the window.

| Format | What you get |
| --- | --- |
| **STEP** (`.step`, `.stp`) | Every solid becomes an exact body; holes and fillets stay smooth. Units are converted to mm. Up to 50 bodies. |
| **STL**, **OBJ** | A closed mesh becomes a body you can drill, round and combine. Up to 60,000 triangles per part. |
| **3MF** | Every part on the plate becomes its own body with position and unit. Same limit. |
| **DXF** (ASCII) | A **sketch** on the base plane: circles, ellipses and lines or arcs that join into closed outlines. Shapes inside shapes become holes. |
| **SVG** | Filled shapes are extruded into a body, 3 mm high and 60 mm wide, centred on the bed. |

Meshes must be closed. An open or faulty mesh is refused with a hint; repair it in your slicer first. Dense meshes take a long time to read.

## After the beta period

Editing in the beta is time limited: **30 days from your first start** (extendable on request), for personally invited early testers through **31 March 2027**. After that your build still opens and saves projects and exports STEP, STL and 3MF. Editing continues after an extension, with a current beta or with a licensed release.

## More

[Files: projects, import and export](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#13-files-projects-import-and-export) in the manual · [3D printing workflow](3D-printing-workflow) · [Troubleshooting](Troubleshooting)
