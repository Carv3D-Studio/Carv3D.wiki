**English** · [Deutsch](Getting-started-%28Deutsch%29)

Your first 15 minutes with Carv3D: set up your printer, make a body, change it, check it and take it to the slicer. You do not need any modelling experience.

## Before you start

Carv3D is in a **private early beta**. Selected testers get a package with a start script; Carv3D then runs in your web browser. There is no installer yet and no public test download. You can [apply on the website](https://carv3d.de/Beta.html#beta), and you can try a restricted version right away: see [Live demo](Live-demo).

The beta is **free for 30 days from your first start**, with the full range of functions including saving and export. Personally invited early testers can model through **31 March 2027**. When your period ends, opening, saving and exporting stay available; the remaining days are shown in **Help → About Carv3D …**.

## The first 15 minutes

![The Carv3D work area with a selected face, the context bar and the selection panel](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-2-face-color.en.png)

1. **Take the guided tour.** **Help → Introduction …** walks you through a beverage can in about 15 minutes: it highlights what to click and waits for the right input. If something goes wrong, **Restart this step** restores the last safe state.
2. **Set up your printer.** Open **Maker → My printer …** and enter your print bed, nozzle and fit allowance. Holes, wall checks and the bed grid use these values.
3. **Make a body.** **File → New box** creates a 50 × 50 × 15 mm box on the bed. Double-click it and use **Resize** to type exact Width, Height and Depth in millimetres.
4. **Pull a face.** Click a flat face. An orange arrow appears. Drag it, or just type a number and press **Enter**: positive adds material, negative removes it.
5. **Round an edge.** Click an edge, choose **Fillet (Round)** in the bar **Modify Edge:** and type a radius.
6. **Check printability.** **Maker → Check printability …** tells you in plain words whether the part fits the bed, floats, has thin walls or needs support.
7. **Save and export.** **File → Save project** writes the editable `.carv` file. **File → Export as 3MF …** writes the model for your slicer.

## The window in 30 seconds

- **Menu bar** (top): File, Edit, Tools, Paths, Maker, View, Help, Extensions, Settings. On its right: the part name, the switch **Model | Mesh**, undo and redo.
- **Tool rail** (left): the important tools, grouped. Point at a group to open its list.
- **View** (centre): the grid is your print bed; bodies stand on it. The view cube is in the top right corner.
- **Side panel** (right): the tabs **History**, **Bodies** and **Properties**, and the **Selection** panel with colours and buttons such as **Pull (Extrude)** and **Resize**.
- **Tool bar** (bottom): appears when a tool needs settings, with **Done** or **Cancel**.

Units are millimetres. X points right, Y points up, Z points toward you.

## When something does not work

- **Undo** (**Ctrl + Z**) always takes you back to the last good state.
- A notice with the reason and a hint appears when an action is not possible. Greyed-out actions in the context bar tell you why when you point at them.
- **Ctrl + K** opens the command search: type what you want to do.
- More on [Troubleshooting](Troubleshooting).

## Practice

The manual walks through the whole film step by step: a base, a post, chamfer and fillet, a screw hole on a slanted face, a face colour, offset edge, split face, a radius change, a generated box with lid and the 3MF export. Doing it yourself touches most of the newer tools: [From a box to a printable part](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#from-a-box-to-a-printable-part-the-film-step-by-step).

Four complete example projects are built into **Help → User manual …**: an angle bracket with countersunk holes, an electronics enclosure with lid, a control knob with D-shaft socket, and an M10 bolt with internal thread.

## Next

- [Modeling basics](Modeling-basics): the ideas behind the tools
- [3D printing workflow](3D-printing-workflow): from model to print
- Manual: [Quick start](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#1-quick-start) · [Interface and navigation](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#2-the-interface-and-navigation) · [Learning paths](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#16-learning-paths-and-examples)
