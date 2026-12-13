# Preset manager: save, delete, clear

## Why

The `aida-x-live` window can only recall presets. Saving, overwriting and
deleting all go through the terminal (`aida-x-ctl save`, `rm`). The goal is to
manage presets while playing, without leaving the window, and without ever
losing a preset by accident.

## Goals

1. **Delete** the selected preset, after a confirmation dialog.
2. **Save** the current sound (model, cab, all knobs, including changes made in
   AIDA-X's own UI):
   - preset selected → dialog: *Cancel* / *Save as copy…* / *Overwrite*.
     "Save as copy…" asks for a new name (prefilled `<name>-2`, the first free
     number).
   - nothing selected → ask for a name and save as a new preset.
3. **Clear**: reset the amp to the state it had right after the daemon started
   (default knobs, default model/cab) and set the dropdown to
   "— choose a preset —".

## Non-goals

- Editing guitar settings (`.guitar.json`) in the window. They are still
  written by hand.
- Renaming, reordering, folders, setlists.
- Undo for delete.

## Anti-goals

- A preset is lost or overwritten without an explicit confirmation, from the
  window *or* from `aida-x-ctl`.
- The sound drops out or glitches because of a save or delete.

## Approaches

- **A. Window-only.** The picker does the file operations itself, and the
  daemon only gets `reset`. This is the smallest change, but delete and the
  overwrite check would exist only in the GUI.
- **B. Operations in the daemon, thin window (chosen).** New and changed socket
  commands, so `aida-x-ctl` gets them too. The window adds buttons and dialogs
  only. This fits the project's purpose (everything scriptable), and it closes
  the silent-overwrite hole in `aida-x-ctl save`. The user left the choice to
  Claude, and this is Claude's pick.

## Design

### Daemon (`bin/aida-x-carla.py`)

| Command | Behaviour |
|---|---|
| `save NAME` | **Changed.** If the preset exists, reply `error: exists` and don't write. |
| `save -f NAME` | Save, overwriting if it exists. Keeps any existing `.guitar.json`. |
| `save NEW --from NAME` | Like `save NEW`, and also copies `NAME.guitar.json` to `NEW.guitar.json` if it exists. |
| `delete NAME` | Remove `NAME.carxs` and `NAME.guitar.json`. `error:` if the preset doesn't exist. The current sound is untouched. |
| `reset` | Load the startup snapshot (below). |

Names with `/` stay paths, as today. Since names can contain spaces, flags go
before or after the name in a fixed position (`save -f NAME`,
`save NEW --from NAME`); the builder picks a parse that keeps names with
spaces working.

**Startup snapshot:** right after `add_plugin` and before `--preset`, `--model`
or `--cab` are applied, `save_plugin_state` to `~/.local/state/aida-x/default.carxs`
(rewritten on every start, outside `presets/` so it isn't listed). `reset` loads
it with `load_plugin_state`.
*Risk to verify first:* the snapshot's model/cab values are empty or `default`.
Loading that may not unload a model AIDA-X already has loaded. If it doesn't,
the fallback is to resolve AIDA-X's bundled default model/cab files and write
those paths into the snapshot. Check by ear, and by the IR frame count in the
log (see README).

`aida-x-ctl` is a plain pass-through, so it needs no change. The docstring and
README command list are updated.

### Window (`bin/aida-x-presets`)

Button row: `[dropdown] [Save] [Delete] [Clear] [Refresh]`, with symbolic icons
and tooltips.

- **Save:** described in Goals. The name dialog rejects empty names and names
  with `/`. If the typed name already exists, it asks to overwrite (same
  dialog). After saving, the list reloads with the new preset selected, and
  selecting it does *not* recall it again (block the `changed` handler).
- **Delete:** disabled while nothing is selected. "Delete preset *X*? This
  can't be undone." [Cancel] [Delete] (destructive style). Afterwards the list
  reloads, "— choose a preset —" is selected and the guitar frame is hidden.
- **Clear:** always asks "Reset the amp to defaults? Unsaved changes will be
  lost." (Claude's call: the window can't tell whether knob changes made in
  AIDA-X's UI were saved, so it asks every time.) Then it sends `reset`,
  selects the placeholder and hides the guitar frame.
- Errors from the daemon show in the status line, as today.

## Left to the builder

- Exact flag parsing for `save`, as long as names with spaces still work.
- Icons, dialog wording details, and the `-2` / `-3` suffix logic.
- The reset fallback, if the risk above turns out to be real.
