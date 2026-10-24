**English** · [Deutsch](Troubleshooting-%28Deutsch%29)

Carv3D explains most problems in a notice with the reason and a hint. This page covers the ones that come up most. **Undo** (**Ctrl + Z**) always returns you to the last good state.

## A tool is greyed out

The context bar greys out actions that do not fit the selection and names the reason when you point at them. Typical cases: **Shell** needs flat faces, **Sketch** needs a flat face or a plane (no sketching on curved faces), **Fillet** needs an edge that is not already round, mesh bodies have no single faces for face tools.

## A new body overlaps another one

New bodies from the menu appear at the origin and can overlap existing ones. Move the new body right after creating it (**G** or the handle).

## Union, Subtract or Intersect does nothing

The bodies must overlap. Select the body to change first, start the tool and click the second body. For **Subtract**, the body selected first is the one that is cut. The second body is used up.

## Extrude gives an unexpected height

In the beta the profile is first pulled out by 20 mm, and a value you type is added to that. Type −4 to end at 16 mm. The status line tells you whether the result is a new body, a union or a cut.

## A fillet or chamfer does not fit

If the size does not fit, Carv3D reduces it and says so, or asks for a smaller value. Edges that are already round cannot be rounded again. Round off edges **after** moving them, not before.

## The hole tool cuts nothing

If the place you chose contains no material (inside an existing hole or in the hollow of a shell), nothing is cut and a message says so. On very curved faces the tool may refuse and suggest a flatter spot, a greater depth or a smaller part. A modeled internal thread needs a **flat face**; on a curved wall use a self-tapping core hole or a heat-set insert. Typing distances to the edge works on flat faces only.

## A thread is slow

A modeled thread takes a few seconds to compute and makes the body heavier. That is expected.

## Screws jam or wobble

Hole sizes come from the hardware tables and **My printer** (fit allowance and shrinkage). Make one test print and adjust the **Fit allowance**.

## The part is below the bed, floating or too big

Rotating can sink a body below the bed. **Check printability** reports it, usually with a **Fix it** button. A part that is too big can be cut with **Maker → Split body …**.

## The slicer does not open

**Open in slicer** needs the start script of the beta package, and its window must stay open. Otherwise Carv3D saves the 3MF as a file instead. Drag it into the slicer, or use **File → Export as 3MF …**.

## Colours look wrong in the slicer

Multi-colour 3MF output was confirmed on screen in Anycubic Slicer Next only. Check the colours in your slicer before a multi-colour print. Mesh bodies can only be colored as a whole, and colours of imported 3MF files are not read.

## An import is refused

Meshes must be closed. An open or faulty mesh is refused with a hint: repair it in your slicer first. Limits: 60,000 triangles per part for STL, OBJ and 3MF, 50 bodies for STEP, ASCII only for DXF.

## Section view and print preview

The print preview cannot be open at the same time as the section view, and sketching ends the section view.

## I lost my work

After a crash or an accidentally closed tab, the next start asks **Restore your work?**. This backup lives only in that browser. Save `.carv` projects regularly and keep an extra copy as STEP or 3MF.

## A shortcut does not work

Keys the browser keeps for itself (such as Ctrl + W) cannot be bound. Check **Settings → Key bindings …** for conflicts and press **F1** to see your current keys.

## The model is slow or an operation fails

Very large or geometrically complex models may be slow or fail. If the geometry kernel crashes, it is restarted and the body is restored (the history is reset). Settings → **Calculation method (cuts, holes)** lets you choose between Automatic, Always exact and Always fast. See [Known limitations](Known-limitations).

## Still stuck?

- **Help → Send feedback …** in the program. Nothing is sent automatically; you see what would go along and send it yourself.
- [Report a bug](https://github.com/Carv3D-Studio/Carv3D/issues/new?template=bug_report.yml). A good report describes the shortest path that reproduces the problem and includes the version (**Help → About Carv3D …**), the system and the browser. Attach project files only if they contain nothing confidential.
- E-mail: beta@carv3d.de.

Manual: [Known limits](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#17-known-limits) · [Help and feedback](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#18-help-and-feedback) · [Beta testing guide](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/BETA_TESTING.md)
