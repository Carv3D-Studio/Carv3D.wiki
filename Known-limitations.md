**English** · [Deutsch](Known-limitations-%28Deutsch%29)

Carv3D is in **early beta**. The focus is direct modeling and parts for 3D printing. This page says plainly what does not work yet, so you can plan around it.

## General

- Operation and the project format may still change during the 0.x phase.
- Editing in this beta is time limited: **30 days from your first start** (extendable on request), for personally invited early testers through **31 March 2027**. Opening, saving and export remain available afterwards.
- Data loss cannot be excluded. Save `.carv` files and keep an extra copy as STEP or 3MF. The automatic backup lives only in the browser.
- Very large or geometrically complex models can be slow or fail.
- Tablet and touch operation are not fully optimized.
- There is no installer yet; the beta comes as a package with a start script.
- Community extensions are not approved for general use yet.

## Modeling

- **Sketches:** no sketching on curved faces, no trim and extend, no dimension constraints (parallel, tangent, equal …), single edges cannot be projected, no construction axes or points.
- **Push/pull** works on flat faces. The radius can be changed on holes, posts, cylinders and fillets, but not on cone surfaces and spheres, and not for several faces at once.
- **Delete face** heals holes, posts, fillets and straight chamfers between two flat faces, not pockets or corner chamfers. **Split face** works on flat faces with straight lines. Replacing a face is not available.
- **Move edge or corner** needs flat neighbouring faces without holes and fillets. The **Draft** angle is absolute and the neutral plane is the bottom of the body.
- **Paths** have no arcs yet (polyline or smooth curve only). A **loft** has no guide curves and does not take faces with holes.
- A **modeled thread** needs a flat face and takes seconds.
- **Mesh bodies** have no single faces or edges: no fillets, shell, face tools, face colours or STEP export.

## Files and printing

- Import needs closed meshes up to 60,000 triangles per part. DXF files must be ASCII; there is no DXF export. Colours of imported 3MF files are not read.
- The slicer hand-over needs the start script of the beta package; without it the 3MF is saved as a file.
- Multi-colour 3MF output has been confirmed on screen in Anycubic Slicer Next only.
- Screws, nuts, washers and threaded rods exist as commands only (for example through MCP), not as tool buttons.

## Extensions

A controlled extension interface is being prepared. There is no official extension directory yet, and public submissions are not accepted yet. See the [extensions page](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/EXTENSIONS.md).

## Where the complete list lives

- [Known limits](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#17-known-limits) (manual chapter 17)
- [Known limitations](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/KNOWN_LIMITATIONS.md) (short list in the repository)
- Confirmed issues are tracked in [GitHub Issues](https://github.com/Carv3D-Studio/Carv3D/issues).
- What is planned: [public roadmap](https://github.com/Carv3D-Studio/Carv3D/blob/main/ROADMAP.md). The manual describes only what works today.

Found something that is not listed? [Report a bug](https://github.com/Carv3D-Studio/Carv3D/issues/new?template=bug_report.yml).
