# Safety and project record

[Tiếng Việt](An-toan-va-ho-so-du-an) · **English**

When you work on a real project, save a copy and keep the confirmation for each edit.

## Auto-approve

**Auto-approve AI edits** lets the AI edit without asking for 30 minutes, 2 hours or 8 hours, in the open file only.

- **Delete**: only parts made during this run that nobody has changed since are deleted without asking. Deleting anything else still asks.
- **Boolean**: always asks.
- **Ruby scripts**: if you have allowed them, they run without asking for the first 30 minutes, then ask again.
- **It turns off by itself** when you open another file, or stop or reload the bridge.

## Ruby scripts

`run_ruby` is off by default. Turn it on with **Extensions → AI Sketch Bridge → Allow AI to run Ruby code**. SketchUp shows the full code for approval before each run, except in the first 30 minutes of Auto-approve. A script is one Undo step and is rolled back if it fails. The code is kept in `~/.ai_sketch_bridge/run_ruby/`.

> **Risk.** SketchUp cannot isolate Ruby. A script runs with your permissions, including access to files and the network. Undo restores the model, not files outside it. Approve only code you understand, and avoid having this on together with Auto-approve unless you need it.

## Project record

`save_project` stores a JSON table inside the `.skp`, up to 64 KB: dimensions read from drawings, levels, assumptions, your answers and progress. It can include up to 8 reference images or PDFs. If the file has been saved, they are copied to a folder named `<file name>_AI_Sketch_Bridge` next to it.

In a new chat or another AI app:

> Call `read_project`, then summarise what has been built, what is left and which assumptions I have not approved. Do not build anything yet.

**Locked sizes.** `locked_sizes` holds up to 64 dimensions you have approved. `read_project` and `check_model` measure them again in the model and return `pass`, `fail` or `unverified`. `unverified` means the part was not found or several parts share its name; it is not a pass.

## No duplicate parts

Every edit has an id. If a command times out, the AI calls `model_info` with `receipt_id` to learn whether it ran. Sending the same id again returns the earlier result and does not build a second time. The log keeps the last 200 commands and is cleared when the bridge stops or reloads.

## Where does the data go?

| Data | Goes to |
| --- | --- |
| DXF files, company door files | Read on your computer |
| Tool results, model information, captured views | Your AI app, which may send them to its provider |
| Parameters of `plan_*`; door type, opening size and settings | The remote server, over HTTPS |
| The `save_project` record | Kept in the `.skp`, not sent to the remote server; the AI can read it with `read_project` |

Check that you may share client data before you use it. Do not post tokens, API keys or confidential drawings in Issues.
