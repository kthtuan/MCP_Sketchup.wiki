# AI Sketch Bridge for SketchUp

[Tiếng Việt](Home) · **English**

AI Sketch Bridge connects SketchUp Desktop to an AI app that supports MCP on the same computer, such as ChatGPT (Codex), Claude Desktop or Antigravity. You chat with the AI in that app. The AI reads DXF drawings, builds geometry and measures it in the model you have open. By default you approve each change in SketchUp.

Two toolbar panels also work directly, without an AI app: **Doors and Windows** (door library) and **Section Hatch**.

**[Download the latest version](https://github.com/kthtuan/MCP_Sketchup/releases/latest)** · [Source code](https://github.com/kthtuan/MCP_Sketchup) · [Report an issue](https://github.com/kthtuan/MCP_Sketchup/issues/new)

> The **Doors and Windows** and **AI Connection** windows are in Vietnamese. These pages give the Vietnamese label next to its meaning.

## What do you want to do?

| Task | Page |
| --- | --- |
| Install, update, try the connection | [Installation](Installation) |
| Build walls and columns from a DXF floor plan | [DXF to model](DXF-to-model) |
| Place doors, change door types, use your office's doors | [Door library](Door-library) |
| Make hatched plans and sections for LayOut | [Sections and hatching](Sections-and-hatching) |
| Load a tag template, create materials | [Tags and materials](Tags-and-materials) |
| Look up a tool | [MCP tools](MCP-tools) |
| Auto-approve, Ruby scripts, saved progress, where data goes | [Safety and project record](Safety-and-project-record) |
| No connection, missing tools, duplicate parts | [Troubleshooting](Troubleshooting) |

## Toolbar

| Button | When to use it |
| --- | --- |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/connect_24.png) **AI Connection** | Register the MCP server with AI apps, store or clear the server token, see whether the bridge is running. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/tags_24.png) **Load Tag Template** | Load the IFC4 tags or your office template. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/hatch_24.png) **Section Hatch** | Choose the hatch of each material in section cuts. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/doors_24.png) **Doors and Windows** | Place a new door or window, or change one that is already there. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/start_24.png) **Start bridge** | Let AI apps reach this SketchUp window. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/stop_24.png) **Stop bridge** | Disconnect AI apps and turn auto-approve off. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/reload_24.png) **Reload bridge** | Restart the connection when the AI gets no answer. |
| ![](https://raw.githubusercontent.com/kthtuan/MCP_Sketchup/main/ai_sketch_bridge/ui/icons/auto_24.png) **Auto-approve AI edits** | Run edits without asking for 30 minutes, 2 hours or 8 hours. |

Since version 1.8.5 there is no chat window inside SketchUp.

## What needs a server token?

| No token | Token and internet connection |
| --- | --- |
| Local tools, reading DXF, building walls, sections, Section Hatch, your own `.skp` doors | Built-in door library types, `plan_*` planning tools |

Paste the token in **AI Connection**. You can skip this when you first install.
