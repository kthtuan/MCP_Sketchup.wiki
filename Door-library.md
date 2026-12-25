# Door library

[Tiếng Việt](Thu-vien-cua) · **English**

Click **Doors and Windows** on the toolbar, or choose **Extensions → AI Sketch Bridge → Doors and Windows…**. The AI uses the same library through the `place_doors` tool. The window is in Vietnamese.

| <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/wood_panel.png" height="110" alt="Wood"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/alu_sliding.png" height="110" alt="Aluminium"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/glass_door.png" height="110" alt="Tempered glass"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/wood_arch_fan.png" height="110" alt="Arched"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/round_cross.png" height="110" alt="Round"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/glass_block.png" height="110" alt="Glass block"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/vent_petals.png" height="110" alt="Breeze block"> | <img src="https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/doors/fins_vertical.png" height="110" alt="Fins"> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Wood | Aluminium | Tempered glass | Arched | Round | Glass block | Breeze block | Fins |

| Tab | Contents |
| --- | --- |
| **Cửa đi** (Doors) | Wood, aluminium, tempered glass, steel, roller shutters, arched doors. |
| **Cửa sổ, vách, lam** (Windows, partitions, fins) | Windows, glazed partitions, arched and round windows, glass blocks, breeze blocks, decorative fins. |
| **Cửa công ty** (Company doors) | `.skp` files in your own folder, and your saved presets. |

The first two tabs need a token and an internet connection, because a server works out the door geometry. The server receives only the door type, opening size and settings, not the model. The aluminium types are generic, not the system of any manufacturer.

## Place a new door

1. Choose a type from the pictures.
2. Click **Bấm vào mô hình** (Click in the model).
3. Click a wall opening. Hold **Shift** while you click to fill every opening of the same size. If you click a blank wall, the extension cuts the opening and builds the door together.

You can also select the walls first and click **Áp cho phần đang chọn** (Apply to selection). Openings of different sizes can be filled in one go. Equal openings share one component and one code (D1, W1).

## Change a door

1. Click **Chọn cửa trong mô hình** (Pick a door in the model). This mode starts by itself if nothing is selected when the window opens.
2. Click the door, even if it sits inside several nested groups. Shift+click adds more doors.
3. Change the type or settings and click **Áp cho phần đang chọn** (Apply to selection). The door is rebuilt in place.

## Size and shape of the opening

- Leave *Rộng ô, Cao ô, Cao bậu* (opening width, height, sill height) empty to follow the opening in the wall. Enter values to change both the opening and the door.
- Frames, leaves and handles are not stretched when the size changes.
- *Dạng ô* (opening shape) switches between rectangular, half-round arch, low arch and round before the door is placed.
- If you change the opening in the wall yourself, apply again so that the door follows it.
- Glass blocks and breeze blocks keep their real size: the joints vary from 5 to 15 mm and the rest becomes a rendered margin around the opening.
- Fins have settings for spacing, thickness, rotation and depth.

## Tags and presets

- **Tag theo template của công ty** (Tags from the office template): choose them once and the `.skp` remembers them.
- **Lưu mẫu** (Save preset): keeps settings you use often.

## Company doors

1. Open the **Cửa công ty** tab, click **Chọn file .skp trong thư mục cửa** (Choose a .skp file in the door folder) and pick any file. The whole folder that holds it is listed. You can also paste a folder path and press Enter.
2. Use **Lên một cấp** (Up one level) when each door sits in its own folder.
3. Choose a file and place it like a library door.

- **The data stays on your computer.** Files are read locally and no token is needed.
- **The opening size is measured from the door frame**, not from open leaves, trims or floor plan symbols. If it is wrong, enter it once.
- **Share it across the office.** Sizes you enter and saved presets are kept in `ai_sketch_doors.json` in that folder, so other computers that use the folder get them too.
- **Openings of another size**: by default the opening changes to fit the door. If you choose *Kéo cửa theo ô* (Stretch the door to the opening), the whole door is stretched.
- **Folders that also hold furniture** (since version 1.14.1): only files whose name or folder looks like a door are listed. Click **Hiện tất cả** (Show all) to see the rest.

Use a folder that holds only doors if you can. The extension warns about files that lie flat, have the wrong scale or hold a whole gate, and refuses 2D drawings. Dynamic Component settings in a file are not used yet.

## Ask the AI

> Use `place_doors` to fill the ground floor openings: a double panelled wood door at the entrance and sliding aluminium windows elsewhere. List the type and size for each opening and wait for my approval before building.
