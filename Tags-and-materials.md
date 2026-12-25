# Tags and materials

[Tiếng Việt](Tag-va-vat-lieu) · **English**

Click **Load Tag Template** on the toolbar. The AI does the same with `setup_tags`.

| Choice | Contents |
| --- | --- |
| **IFC4 BIM (Full)** | The full set of tags, `ifc_bim`. |
| **IFC4 BIM (Compact)** | A shorter set, `ifc_compact`. |
| **Import Company Template** | Your own template from `.xlsx`, `.csv` or `.json`. |

If the file already has tags, use those first.

## Naming

| Group | Example | Used for |
| --- | --- | --- |
| Storey | `LVL-01` | The outermost group |
| Part | `A-WALL`, `A-WINDOW` | Walls, doors, windows and other parts |
| Material | `m_brick#1`, `m_concrete#1` | Material layers; decides the section hatch |
| Face | `face_*` | Surface finishes |
| Edge | `edge_*` | Line types |

From the outside in: `LVL-01` → `A-WALL` → `m_brick#1`.

## Company template

In a spreadsheet, put a `Tag` or `Name` column heading within the first 20 rows. You can add `Folder`, `Color`, `Dash` and `IFC` columns.

## Create materials

The dialog has two more choices:

- **Create missing m_\* materials** makes a material for each `m_*` tag that has none, from the first of these it finds: a `<tag>.skm` file, a `<tag>.jpg` or `.png` image, or the tag's colour. Materials already in the file are not changed.
- **Add textures to colour-only m_\* materials** adds a texture to `m_*` materials that have only a colour. Without a file of your own, it uses one of SketchUp's textured materials of the same kind. Materials that already have a texture are not replaced.

## Trees, people and cars

`place_entourage` takes files from `~/.ai_sketch_bridge/components/`. A `.png` with a transparent background becomes a picture that always faces the camera; a `.skp` is scaled evenly to `height_mm`. Copy the ones you use often into this folder first.
