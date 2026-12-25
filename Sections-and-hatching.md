# Sections and hatching

[Tiếng Việt](Mat-cat-va-hatch) · **English**

SketchUp's own Section Fill uses a single colour. The extension builds real cut faces and hatches them by material, for use in scenes and in LayOut.

## Prepare the model

- Run `check_model` first. An open solid cannot be cut.
- To show each layer of a wall (render, brick, insulation), put each layer in a group with an `m_*` tag, such as `m_brick#1`, inside the part's group (`A-WALL`) and the storey group (`LVL-01`).
- Parts without an `m_*` tag can still be hatched. They are grouped by part tag and SketchUp material, for example `A-WALL · Concrete`.

## The Section Hatch panel

Click **Section Hatch** on the toolbar.

1. Tick the sections to fill, including section planes you placed yourself.
2. For each material, choose the pattern, scale, background colour, line colour and fill, or your own image.
3. Enter the print scale of a section if you want its cut line drawn to scale.
4. Click **Apply to ticked sections**. The settings are saved in the `.skp`.

Built-in patterns: ANSI31, ANSI32, ANSI33, ANSI37, concrete, plaster, insulation, wood, earth, stone, glass, membrane and solid. The extension picks one from the tag or material name, and you can change any row.

## Ask the AI

| Tool | What it does |
| --- | --- |
| `create_section` | Creates a section plane, a scene with the same name, and the hatched cut. |
| `update_section` | Rebuilds the cut after the model changes. Also works on section planes you placed yourself. |
| `create_key_board` | A key with a sample and name for each `m_*`, `face_*` and `edge_*` tag in use. Running it again replaces it in place. |

A **plan** (`kind: "plan"`) cuts horizontally at `elevation_mm + cut_height_mm`, 1200 mm up by default. A **vertical section** (`kind: "section"`) cuts through the two points in `line_mm` and looks left or right.

> Create a ground floor plan at level 0, cut at 1200 mm, for printing at 1:75. Add a second scene on the same cut with the furniture tags hidden.

| Parameter | Effect |
| --- | --- |
| `crop_mm` | Detail: two corners of the area to keep. |
| `scale` | Print scale; `75` means 1:75. The cut line becomes a black band and the hatch is sized to suit. |
| `cut_line_mm` | Width of the cut line on paper, 0.3 mm by default. |
| `extra_scenes` | More scenes on the same cut, each hiding its own tags. |
| `fill` | `hatch` (default), `material`, `white` or `black`. |
| `hatch_overrides` | Pattern, scale and colours for each material (`update_section` only). |
| `show_in_scenes` | The scenes that show the cut (`update_section` only). |

## In LayOut

Set the viewport to **Hybrid** or **Raster**. **Vector** loses the hatch.

## Limits

- The section plane must be at the top level of the model. A plane inside a group cannot be hatched yet.
- If the current style cannot show textures, the section's scene gets its own style and your style stays as it was. Undo does not reverse that assignment.
- Cuts do not update by themselves when you change the model. Click **Apply to ticked sections** again or call `update_section`.
