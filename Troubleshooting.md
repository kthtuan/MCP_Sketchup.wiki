# Troubleshooting

[Tiếng Việt](Xu-ly-su-co) · **English**

## Connection

| Symptom | What to do |
| --- | --- |
| The AI app does not show `ai-sketch-bridge` | Open the app at least once, run `Cai-MCP.cmd` again or click **Đăng ký MCP cho ứng dụng AI** (Register MCP with AI apps) in **AI Connection**, then restart the app. |
| `[OK] MCP STDIO` appears but `[OK] SKETCHUP` does not | Click **Start bridge** or **Reload bridge**, then call `model_info` again. |
| `More than one active bridge (…)` | Several SketchUp windows are running the bridge. Click **Stop bridge** in the ones you do not need. |
| `The active model changed` | Call `model_info` again and check that it is the right file before you continue. |

## Missing tools or wrong version

| Symptom | What to do |
| --- | --- |
| The old version still shows after an update | Quit every SketchUp window and open SketchUp again. **Reload bridge** only restarts the connection. |
| New tools are missing, or `model_info` has a `gateway_warning` | Click **Start bridge** once (1.8.2 or later) or run `Cai-MCP.cmd` again, then restart the AI app. |
| Only `remote_status` shows, without `plan_*` | Reload the MCP server in the AI app, or restart the app. |

## Building

| Symptom | What to do |
| --- | --- |
| The AI reports a timeout | Look for a confirmation box in SketchUp. Ask the AI to look up the `receipt_id` with `model_info` before it sends the command again. |
| A hatch or cut is missing | Run `check_model` to find open solids. Check that the section plane is at the top level of the model. |
| The hatch disappears in LayOut | Set the viewport to **Hybrid** or **Raster**. |

## Door library

| Symptom | What to do |
| --- | --- |
| Built-in door types do not appear | Check your internet connection, then use **AI Connection → Kiểm tra kết nối** (Check connection) to test the token. Version 1.11.0 had a bug that kept the list from loading; update if you have it. |
| The company door folder looks empty when you choose it | Version 1.12.0 used the Windows folder dialog, which does not show files. Since 1.13.0 you pick any `.skp` file in the folder. |
| A company door has the wrong size or sits off the wall | Update to 1.13.1 or later. If it is still wrong, enter the opening size for that door. |

## Report an issue

[Create an issue](https://github.com/kthtuan/MCP_Sketchup/issues/new) with your operating system, SketchUp version, extension version, AI app, the steps to reproduce it, what you expected and the error message. Hide tokens, private paths and project details before you post pictures.
