# Installation

[Tiếng Việt](Cai-dat) · **English**

Run SketchUp Desktop and the AI app on the **same computer, under the same user account**.

## Choose the right file

Open [Releases → Assets](https://github.com/kthtuan/MCP_Sketchup/releases/latest). *Source code (zip)* is for developers.

| File | When you need it |
| --- | --- |
| `AI_Sketch_Bridge_*.zip` | First install, or updating both the extension and the MCP server. Includes the `.rbz`. |
| `AI_Sketch_Bridge_*.rbz` | Installing or updating only the SketchUp extension. |
| `ai-sketch-bridge-*.tgz` | Setting up the MCP server yourself with Node.js. |

## First install on Windows

1. **Prepare the AI app.** Open Codex, Claude Desktop or Antigravity at least once so that it creates its configuration folder.
2. **Extract the whole ZIP.** Check that it contains `Cai-MCP.cmd` and the `node` folder.
3. **Install the extension.** In SketchUp, open **Extension Manager → Install Extension** and choose the `.rbz`.
4. **Start the bridge.** Open a blank model and click **Start bridge**. Start it in one SketchUp window only.
5. **Register the MCP server.** Run `Cai-MCP.cmd`. It uses Node.js and can download it if it is missing. When it asks for a Remote MCP token, press **Enter** to skip.
6. **Restart the AI app**, check that `ai-sketch-bridge` is in its list of MCP servers, and start a new chat.

`[OK] MCP STDIO` means the MCP server returned its list of tools. `[OK] SKETCHUP` means SketchUp answered.

## Try the connection

Start with a read-only request, to be sure the AI is connected to the right window.

> Use AI Sketch Bridge to call `model_info`. Report the model name, SketchUp version, extension version and number of selected objects. Do not change the model.

If the details match, build a test block in a blank file.

> Use `create_boxes` to make a group named "Test tabletop", 1200 × 600 × 30 mm in X × Y × Z, with its lower corner at (0, 0, 720) mm. Then measure its size and top level with `inspect_entities`.

Choose **Yes** in SketchUp. The top must be at **750 mm**. Use **Edit → Undo** to remove the block.

## Update

1. Choose **Extensions → AI Sketch Bridge → Check for updates…**. The extension only opens the download page; it does not install anything itself.
2. Install the new `.rbz` in **Extension Manager**, save your work, then **quit every SketchUp window** and open SketchUp again.
3. Click **Start bridge**. Since version 1.8.2 this also updates the MCP server that `Cai-MCP.cmd` installed. When SketchUp says it was updated, restart the AI app.

If you are updating from a version older than 1.8.2, download the new ZIP and run `Cai-MCP.cmd` again.

## macOS

Install the `.rbz` as on Windows. `Cai-MCP.cmd` runs only on Windows, so set up the MCP server yourself: extract the ZIP, install Node.js 18.17 or later, and add this entry to the `mcpServers` configuration of your AI app. Replace the sample path with the absolute path on your computer.

```json
{
  "mcpServers": {
    "ai-sketch-bridge": {
      "command": "node",
      "args": ["/path/to/extracted/node/bin/ai-sketch-bridge.mjs"]
    }
  }
}
```

Check it from the extracted folder:

```shell
node node/bin/ai-sketch-bridge.mjs --test-stdio
node node/bin/ai-sketch-bridge.mjs --check
```

`--check` needs an open model with the bridge running.
