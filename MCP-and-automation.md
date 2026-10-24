**English** · [Deutsch](MCP-and-automation-%28Deutsch%29)

Carv3D can be driven by scripts and assistants running on your own computer, through a local **Model Context Protocol (MCP)** server developed by stereodruid.

## How it works

Every function of Carv3D is a command, and the same commands drive the interface, the tests and the MCP server. An MCP-capable local tool can therefore create, inspect, change, measure, check and export models through the same command layer that the interface uses.

- **No cloud provider is built into Carv3D.** You do not enter an API key into the program. Which tools you connect is your choice.
- **Geometry and projects stay on your machine.**
- **Headless mode:** the server can build models without the interface.
- **Live bridge:** the server can operate the open Carv3D window. You see every step appear, it shows up in the **History** tab, and you can undo it as usual.
- It works with standard MCP clients and local automation scripts.

**Help → Introduction …** shows a ready-made configuration block for your assistant. The installation guide of the beta package describes the setup.

## What the commands cover

- **Reading:** document, bodies, selection, faces and edges, measurements.
- **Creating:** boxes, cylinders, spheres, cones, rings, revolves, lofts, sweeps, text, SVG and DXF import, helices, springs, paths.
- **Editing:** push/pull, offset and delete faces, split face, offset edge, fillets, chamfers, shell, draft, align, resize.
- **Transforming and combining:** move, rotate, scale, mirror, duplicate, patterns, union, subtract, intersect, splitting with pins.
- **Sketches and planes:** sketches, construction planes, shapes, round corners, extrude and cut.
- **Fastening:** screw holes, nut, magnet and insert pockets, threads, screw, nut and washer bodies.
- **Colours, generators, printing:** colours and appearances, box with lid, woven lamp shade, printer profile, printability check, best orientation.
- **Files:** import, export (STL, 3MF, STEP), save and load projects, undo and redo.

## Good to know

- MCP is part of the private beta. The [live demo](Live-demo) does not include it.
- The public repository does not contain the MCP documentation; the beta package describes the commands.
- Treat an assistant like any other tool with access to your files: connect only tools you trust.

## Extensions

A separate, controlled extension interface is in preparation; it is not the same as MCP. See [Known limitations](Known-limitations) and the [extensions page](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/EXTENSIONS.md).

## More

- [AI and MCP](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.md#14-ai-and-mcp) in the manual
- [Local Automation & MCP Interface](https://github.com/Carv3D-Studio/Carv3D/blob/main/README.md#local-automation--mcp-interface) in the repository README
