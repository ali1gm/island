# island

Personal modified build of [Dynamic Island for Windows](https://github.com/devcode90/Dynamic-Island-for-Windows)
by **Himanshu** ([@devcode90](https://github.com/devcode90)), used under the MIT licence.
The original mod — its architecture, Direct2D renderer and animations — is his work.
The changes listed below are mine.

## File

- `dynamic-island-tasks-notes_wh_v12.cpp` — Windhawk mod source (v12, based on upstream 1.19.0)

## Changes in this build

- Tasks: done state, due times, reminders — persisted between sessions
- Notes, with folders for both tasks and notes
- Smooth drag-to-reorder in both lists
- Volume mixer tab (per-app volume and mute)
- Hidden tray icons tab (opt-in)
- Notification fixes

## Install

1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk → **Create new mod** → replace all the template text with the
   contents of `dynamic-island-tasks-notes_wh_v12.cpp`.
3. Compile, then enable the mod.

## Licence

MIT — see [LICENSE](LICENSE). Upstream credit and the MIT notice are kept in the
mod header.
