# DXF to model

[Tiếng Việt](Tu-DXF-den-mo-hinh) · **English**

`read_drawing` reads **ASCII DXF** files on your computer, up to 64 MB. For a DWG, save a copy as ASCII DXF. The tool does not read PDF or binary DXF.

## 1. Recognise the floor plan

> Read `C:\Project\Plan.dxf` with `read_drawing` in `recognize` mode. Show me the number of walls, doors, windows and columns, the size of the building and every item in `check`. Do not build anything yet.

| Mode | Result |
| --- | --- |
| `summary` | Units, extents, layers and blocks. |
| `recognize` | A draft of straight walls, doors, windows, columns and room names. If the file holds several plans, it lists them so you can choose. |
| `extract` | Lines, text and dimensions in one area, for what `recognize` does not read. |

The result of `recognize` is a **draft**. It does not read curved walls, stairs or single slanted walls. Heights must come from a section drawing or from you.

## 2. Check before building

- Answer the items in `check`, for example a gap with no door symbol, or which layer holds the walls.
- Give the level of each storey, door heights and window sill heights.
- If `truncated` is `true`, read smaller areas or filter by layer. The data is not complete yet.
- Ask the AI to save the approved table with `save_project`. See [Project record](Safety-and-project-record#project-record).

## 3. Build walls and columns

`create_walls` builds all the walls and columns in one command, with openings already cut and storeys stacked at the right levels. Wall tops can be stepped or sloped. Everything is checked before drawing: if there are errors, the tool lists them all and draws nothing. The whole command is one question and one Undo.

> Build the walls and columns from the approved table with `create_walls`. Then run `check_model` and report anything that differs from the plan.

The plan is kept inside the `.skp`. `check_model` and `read_project` compare every wall, column and opening with it, even in a new chat. Moving the whole building still counts as a match, and the distance is reported.

## 4. Change openings and join parts

- **`edit_openings`** changes, adds and removes openings in walls that are already built, including upright walls you drew yourself as one group. Openings can be rectangular, arched or round. A door already standing in the opening does not move with it.
- **`fit_to_part`** trims or extends the end of a part so that it meets the part it touches, including curved, sloped and stepped faces. `check_model` finds ends that are still open.
- To put doors in the openings, see [Door library](Door-library).

## 5. Check

| Tool | What it finds |
| --- | --- |
| `check_model` | Open solids, reversed faces, parts without a tag, stray edges, open joints, floating parts, differences from the plan. |
| `check_clashes` | Solids that run into each other. `bounds_only` means only the bounding boxes were compared; exact solid intersection needs SketchUp Pro. |
| `inspect_entities` | The real size and level of a part. |
| `capture_view` | Pictures from up to 8 views in one command, with chosen tags hidden. |

On a large building the joint check stops after 12 seconds and reports `joints.stopped_early`. In that case, do not assume that every joint passed.

## Building from a photo or a PDF drawing

The AI can look at an image you send, but it usually sees a reduced copy. `crop_image` cuts out areas at full resolution so that small figures can be read correctly. `extrude_svg` builds parts from vector outlines at real scale and keeps chamfers, arcs and L or U shapes. Ask the AI to show its list of parts and dimensions before it builds.
