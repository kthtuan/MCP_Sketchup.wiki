# MCP tools

[Tiếng Việt](Cong-cu-MCP) · **English**

The extension has **36 local tools**, declared in [gateway.mjs](https://github.com/kthtuan/MCP_Sketchup/blob/main/node/lib/gateway.mjs). Dimensions are in millimetres.

## Look and measure

| Tool | What it does |
| --- | --- |
| `model_info` | Model name, versions, selection and `model_token`. Takes a `receipt_id` to look up an earlier command. |
| `list_entities`, `select_entities`, `inspect_entities` | Find, select and measure objects. |
| `list_materials`, `list_extensions` | Materials in the file and installed extensions. |
| `capture_view` | Up to 8 views in one command. Your camera and tags are restored afterwards. |

## Read drawings and check

| Tool | What it does |
| --- | --- |
| `read_drawing` | Reads ASCII DXF. See [DXF to model](DXF-to-model). |
| `crop_image` | Cuts out part of an image at full resolution, up to 2000 px each way. |
| `check_model` | Open solids, missing tags, open joints, differences from the plan, locked sizes. |
| `check_clashes` | Parts that run into each other. |

## Build

| Tool | What it does |
| --- | --- |
| `create_walls` | The walls and columns of a whole building in one command. |
| `create_boxes` | Rectangular blocks. |
| `create_extrusions` | Extruded profiles with holes and arcs. |
| `extrude_svg` | Parts extruded from SVG paths at real scale. |
| `create_curves` | Welded curves. |
| `create_mesh` | Free-form mesh; `smooth_edges` chooses which edges to smooth. |
| `follow_me` | A profile swept along a path, such as a moulding. |

Sample profile: [Mat_da_R35.json](https://github.com/kthtuan/MCP_Sketchup/blob/main/examples/Mat_da_R35.json), a 2500 × 800 × 45 mm stone top with R35 corners.

## Edit

| Tool | What it does |
| --- | --- |
| `edit_openings` | Changes, adds and removes openings in existing walls. |
| `place_doors` | Places or changes doors. Built-in types need a token. See [Door library](Door-library). |
| `fit_to_part` | Trims or extends the end of a part to meet its neighbour. |
| `boolean_solid` | Subtract, trim, union and intersect solids. |
| `transform_entities`, `clone_entities`, `delete_entities` | Move, rotate, copy, delete. From 4 copies up, a simple part shares one component. |

## Organise the model

| Tool | What it does |
| --- | --- |
| `group_entities`, `apply_materials`, `setup_tags` | Groups, materials, tags. |
| `place_component`, `place_entourage` | Components, trees, people, cars. |
| `create_section`, `update_section`, `create_key_board` | [Sections and hatching](Sections-and-hatching). |
| `save_project`, `read_project` | [Project record](Safety-and-project-record#project-record). |
| `run_ruby` | Runs a Ruby script. Off by default; see [Ruby scripts](Safety-and-project-record#ruby-scripts). |

## Server tools

Once a token is saved in **AI Connection**, the list also has `remote_status`, `check_assembly` and the `plan_*` planning tools, for example for boxes, roofs, stairs and mouldings. They return a plan; the geometry is built in SketchUp by the local tools, and you approve it as usual. `remote_status` tells you how many are available.
