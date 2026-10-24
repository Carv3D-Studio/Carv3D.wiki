**English** · [Deutsch](Modeling-basics-%28Deutsch%29)

How to think and work in Carv3D. Each section is short; the manual chapter behind it is linked.

## Direct modeling in one minute

You work on the model itself. Select a face, an edge or a body, and the **context bar** at the top of the view offers the actions that fit the selection. Type an exact value any time: just start typing a number, press **Enter** to confirm and **Esc** to discard. A negative value pushes into the body, a positive one pulls out. There is no feature tree to maintain, and **Undo** works for every step.

| You select | Typical actions |
| --- | --- |
| one face | Sketch, Maker hole, Shell, Offset face, Delete face, Draft, Split face, Align |
| an edge | Fillet (Round), Chamfer (Bevel), Variable fillet, Unequal chamfer, Offset edge |
| a body | Scale, Mirror, Linear pattern, Pattern along path, Align, Split body, Duplicate |
| several bodies | Join, Subtract, Intersect, Duplicate, Delete |

The **selection wheel** (hold **Q**) offers the same actions at the pointer. Details: [context bar and selection wheel](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#26-context-bar-and-selection-wheel).

## Start with a shape

**New box** (**R**), **New cylinder** (**C**), sphere, ellipsoid, cone and ring are in the tool rail. New bodies appear at the origin on the print bed; move them right away if they overlap another body. For exact sizes double-click the body and use **Resize**. A vase, cup or dome comes from **Draw a revolve**. More: [Creating bodies](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#3-creating-bodies).

## Push and pull

Click a flat face, drag the orange arrow or type a distance. This is the main tool: it adds and removes material, also on bodies with fillets, chamfers and slanted walls. Round faces (hole walls, posts, fillets) change their **radius** instead; the arrow shows R and Ø while you drag. See [pushing and pulling faces](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#51-pushing-and-pulling-faces) and [changing the radius](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#52-changing-the-radius-of-round-faces).

![Dragging the arrow of a round face: radius and diameter are shown](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-5-round-drag.en.png)

## Sketch, then extrude

A sketch is a flat drawing on a plane or a flat face. Closed shapes become profiles. Pick a flat face, press **S** (or **Space**), choose a tool such as **Circle** (**C**) or **Rectangle** (**R**), type sizes, then **Extrude** (**E**). Carv3D decides whether the result is a **new body**, a **union** (pulling out of a body) or a **cut** (pushing in). A shape inside another shape becomes a hole automatically. In the beta the profile is first pulled out by 20 mm, and a typed value is added to that: type −4 to end at 16 mm. See [Sketches](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#4-sketches).

![A sketch on the top face: the drawing tools on the left, the sketch bar at the bottom](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-sketch.en.webp)

## Edges, walls and details

- **Fillet (Round)** and **Chamfer (Bevel)**: click an edge (**Shift + click** adds more), pull the arrow or type the value. There is also a **Variable fillet** and an **Unequal chamfer**. [Rounding and chamfering edges](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#53-rounding-and-chamfering-edges)
- **Shell** (**H**): hollow a body to an even wall. Selected faces stay open. [Shell](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#54-shell)
- **Offset edge** and **Split face** create new faces you can pull up or push in: a post that starts a few millimetres from the rim, a recess with a border, a rib. [Offset edge](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#56-offset-edge) · [Split face](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#57-split-face)
- **Draft** tilts walls for easier release and fewer supports. **Delete face** removes a hole, post, fillet or straight chamfer and heals the body.

## Combine and repeat

**Union** (**Ctrl + U**), **Subtract** (**Ctrl + B**) and **Intersect** (**Ctrl + I**) work on overlapping bodies: select the body to change, start the tool and click the second body. **Linear pattern**, **Circular pattern** and **Pattern along path** repeat a body. **Move** (**G**), **Rotate** (**Shift + R**), **Scale**, **Mirror** (**Shift + M**) and **Align** place bodies. See [Editing bodies](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#5-editing-bodies).

## Paths, sweep, loft, revolve

The **Paths** menu holds six tools: draw a 3D path, sweep a profile along it (pipes, handles, rails), revolve a sketch (rings, knobs, wheels), loft between two to four sketches, repeat a body along a path and make springs. [Paths, sweep, loft and revolve](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#6-paths-sweep-loft-and-revolve)

## Holes, pockets and threads

The **Maker hole** tool (**Shift + H**) places screw holes, countersinks, heat-set insert pockets, nut pockets, magnet pockets and real internal threads (from M6) on flat, slanted and curved faces. Sizes and clearances come from hardware tables and your printer profile. [Fastening](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#7-fastening-holes-pockets-and-threads)

![A self-tapping M5 hole on a slanted face: the preview stands perpendicular to the face](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-1-slanted-hole.en.png)

## Colours and generators

Body colours and individual face colours follow the surface through fillets, push/pull and undo. **Maker → Generators …** builds ready-made parts such as a box with lid or a woven lamp shade from a few dimensions. [Colors and materials](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#8-colors-and-materials) · [Generators](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#9-generators)

## Mesh mode for organic shapes

The switch **Model | Mesh** turns a body into a mesh body that you shape like clay with the brushes Grab, Inflate, Smooth, Pinch and Flatten, with optional symmetry. Mesh bodies have no single faces: fillets, shell, face tools and STEP export need an exact body, so duplicate before you sculpt if you want to keep the exact version. [Mesh mode](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#10-mesh-mode)

![Mesh mode: the Grab brush pulls a bump out of an ellipsoid](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-mesh.en.webp)

## Measure and look inside

Select a face and **Shift + click** a second one to measure distance and angle. **Section view** cuts all bodies open at a plane for display only. [Measuring and section view](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#11-measuring-and-section-view)

## Next

[3D printing workflow](3D-printing-workflow) · [Keyboard and mouse controls](Keyboard-and-mouse-controls) · [Known limitations](Known-limitations)
