# Preset Manager Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Save (with overwrite/copy choice), delete (confirmed) and clear (reset to startup state) presets from the `aida-x-live` window and from `aida-x-ctl`.

**Architecture:** The daemon (`bin/aida-x-carla.py`) gains the operations as socket commands: `save` refuses to overwrite unless forced, `save … --from` copies guitar settings, and there are new `delete` and `reset` commands. The GTK 3 window (`bin/aida-x-presets`) adds Save / Delete / Clear buttons and dialogs that call those commands. `aida-x-ctl` is a pass-through and doesn't change.

**Tech Stack:** Python 3, Carla 2.5 `libcarla_standalone2.so` via `carla_backend`, PyGObject GTK 3 (X11), PipeWire-JACK.

**Spec:** `docs/superpowers/specs/2026-12-13-preset-manager-design.md`

## Global Constraints

- No test suite exists. Verification means running the real programs, as in the earlier plan. Start the daemon with `pw-jack python3 bin/aida-x-carla.py --no-ui &` and stop it with `bin/aida-x-ctl quit`. Check `pgrep -af aida-x-carla` first: only one daemon may run.
- `~/.local/state/aida-x/presets/` holds the user's **real presets**. Verification may create, overwrite and delete only presets named `zz-test…`, and must remove them at the end. Never delete or overwrite any other preset.
- Socket protocol is unchanged: one command line in, reply ending with `\n.\n`. Errors are replies starting with `error: `.
- Preset names may contain spaces. A name containing `/` is a path for `save` and `recall` (existing behaviour).
- The GUI must never be able to stop the audio engine. A save, delete or reset must not interrupt the sound except for the intended change of sound on `reset`.
- Placeholder text stays `— choose a preset —` (`PLACEHOLDER` in `bin/aida-x-presets`).

## Review Focus

1. Names with spaces (`zz-test two words`) work in `save`, `save -f`, `save … --from …` and `delete`. (Task 1 step 3)
2. `delete` with a `/` in the name is refused, so it can never remove a file outside the presets folder. (Task 1 step 3)
3. `delete` of a preset with no `.guitar.json` succeeds. `delete` of a missing preset replies `error: …` and removes nothing. (Task 1 step 3)
4. Saving over the selected preset from the window doesn't recall it again afterwards, so the sound isn't changed by the list reload. (Task 3 step 3)
5. Every button pressed while the daemon isn't running shows an error in the status line and nothing crashes. (Task 3 step 3)

---

### Task 1: Daemon `save` guard, `--from`, `delete`

**Files:**
- Modify: `bin/aida-x-carla.py`: docstring command list, the `save` branch of `handle()`, new `delete` branch, helper for guitar path
- Modify: `README.md`: the `aida-x-ctl` command block under "Control"

**Interfaces:**
- Produces socket commands (exact reply text):
  - `save NAME`: if `preset_path(NAME)` exists, reply `error: exists`; otherwise save as today and reply `saved <path>`.
  - `save -f NAME`: save even if it exists, and reply `saved <path>`. Never touches `NAME.guitar.json`.
  - `save [-f] NEW --from SRC`: as above, then, if `SRC.guitar.json` exists in `PRESET_DIR`, copy it to `NEW.guitar.json` (replacing any existing one). Reply `saved <path>`.
  - `delete NAME`: reply `error: not a preset name` if NAME contains `/`; `error: no preset NAME` if `NAME.carxs` is missing; otherwise unlink `NAME.carxs` and, if present, `NAME.guitar.json`. Reply `deleted NAME`.
- Produces `guitar_path(name: str) -> str`, which is `os.path.join(PRESET_DIR, name + ".guitar.json")`.

- [ ] **Step 1: Implement the parsing and commands**

Parse from the raw remainder `rest = line.split(None, 1)[1]` so spaces in names survive. Do it in this order: if `rest` starts with `-f `, set force and strip the prefix. Then if `" --from "` is in `rest`, `new, src = rest.rsplit(" --from ", 1)`. Strip both names. Use `shutil.copyfile` for the guitar copy.

- [ ] **Step 2: Update the docstring command list and the README `aida-x-ctl` block** with the four forms above (one line each, same style as the existing lines).

- [ ] **Step 3: Verify against the running daemon**

Start the daemon (Global Constraints). Then run:

```sh
c=bin/aida-x-ctl; P=~/.local/state/aida-x/presets
$c save zz-test                       # -> saved …/zz-test.carxs
$c save zz-test                       # -> error: exists
$c save -f zz-test                    # -> saved …
echo '{"pickup":"neck"}' > "$P/zz-test.guitar.json"
$c save -f zz-test                    # guitar file still there:
cat "$P/zz-test.guitar.json"          # -> {"pickup":"neck"}
$c save zz-test two words --from zz-test   # -> saved …/zz-test two words.carxs
cat "$P/zz-test two words.guitar.json"     # -> {"pickup":"neck"}
$c delete ../presets/zz-test          # -> error: not a preset name
$c delete zz-test nope                # -> error: no preset zz-test nope
$c delete zz-test two words           # -> deleted zz-test two words
$c delete zz-test                     # -> deleted zz-test
ls "$P" | grep zz-test                # -> (nothing)
$c presets                            # -> the user's original list, unchanged
```

Expected: each reply as commented. Also run `$c save zz-test3`, then `$c delete zz-test3`. That preset has no guitar file and the reply must be `deleted zz-test3`. Leave the daemon running for Task 2, or quit it.

- [ ] **Step 4: Commit**

```bash
git add bin/aida-x-carla.py README.md
git commit -m "Daemon: save refuses to overwrite unless -f; save --from; delete"
```

---

### Task 2: Daemon `reset` to the startup snapshot

**Files:**
- Modify: `bin/aida-x-carla.py`: snapshot right after `host.set_active(PID, True)` (before `--preset` / `--model` / `--cab` handling), new `reset` branch, docstring
- Modify: `README.md`: `aida-x-ctl reset` line in the Control block. If the fallback in step 3 is needed, also add a line under "What didn't work, and why".

**Interfaces:**
- Produces `DEFAULT_STATE = os.path.join(STATE_DIR, "default.carxs")`, rewritten on every daemon start.
- Produces socket command `reset`: `host.load_plugin_state(PID, DEFAULT_STATE)`. Reply `ok`, or `error: <carla error>`.

- [ ] **Step 1: Implement snapshot and `reset`**

The snapshot is `host.save_plugin_state(PID, DEFAULT_STATE)`. If that fails, exit with `sys.exit("save default state failed: " + host.get_last_error())`, like the other startup failures.

- [ ] **Step 2: Verify that reset really unloads the model (the spec's risk)**

Run: `cat ~/.local/state/aida-x/default.carxs | grep -A1 -E '#(json|cabinet)'` and note the values.
Then start the daemon with `--preset r-u-mine` and the plugin UI visible (no `--no-ui`). Run `bin/aida-x-ctl custom` (shows r-u-mine's model and cab paths), then `bin/aida-x-ctl reset`, then `bin/aida-x-ctl custom` again.
Expected: after reset, `custom` no longer shows r-u-mine's model/cab paths. The AIDA-X window shows the default model/cab names and default knob positions. Playing through it sounds different from r-u-mine. The log's cabinet frame count (README: the log is one load late) changes on the next load.

- [ ] **Step 3: Only if step 2 fails, apply the fallback**

If the model or cab stays loaded after `reset`, find the default files that AIDA-X loads at startup. Look in the plugin bundle, `strings ~/.local/opt/AIDA-X/AIDA-X.lv2/AIDA-X_dsp.so | grep -iE '\.json|\.wav'`, and the log of a fresh start. After saving the snapshot, rewrite its `#json` / `#cabinet` values to those absolute paths, using the same regex as `absolutize_state`. If AIDA-X has no default files on disk, stop and report back: the spec's "reset everything" can't be met as designed, and the user has to decide.

- [ ] **Step 4: Commit**

```bash
git add bin/aida-x-carla.py README.md
git commit -m "Daemon: reset to the state at startup"
```

---

### Task 3: Window: Save, Delete, Clear

**Files:**
- Modify: `bin/aida-x-presets`: button row, three handlers, dialog helpers, `reload()` gains a `select` argument, docstring
- Modify: `README.md`: the paragraph describing the `aida-x-presets` window

**Interfaces:**
- Consumes the Task 1 and 2 commands and replies exactly as listed there (`saved `, `error: exists`, `deleted `, `ok`).
- Within the file: `reload(self, select: str | None = None)` repopulates the list and makes `select` active if it's given and present (else the placeholder), inside the existing `handler_block`, so no recall happens. `ctl()` is unchanged.

- [ ] **Step 1: Buttons and handlers**

The row order is `[combo] [Save] [Delete] [Clear] [Refresh]`. Icons are `document-save-symbolic`, `user-trash-symbolic`, `edit-clear-all-symbolic` and the existing refresh icon, each with a tooltip. The Delete button is insensitive while the placeholder is active. Update that in the `changed` handler before its early return, and in `reload()`.

Dialogs are modal and transient for the window. Use `Gtk.MessageDialog` for confirms, and a `Gtk.Dialog` with a `Gtk.Entry` (`activates_default`) for names. The exact copy is:

- **Save, preset `X` selected:** "Save changes to “X”?", buttons *Cancel* / *Save as copy…* / *Overwrite* (Overwrite is the default). Overwrite sends `save -f X`. "Save as copy…" opens the name dialog prefilled with `X-2`, using the first `X-N` (N ≥ 2) not in the list. It sends `save NEW --from X`.
- **Save, nothing selected:** the name dialog, empty. It sends `save NEW`.
- **Name dialog:** title "Save preset". The OK button is insensitive while the stripped name is empty or contains `/`. If the reply is `error: exists`, ask "“NEW” already exists. Overwrite it?" with *Cancel* / *Overwrite*. On Overwrite, resend with `-f` (keeping `--from X` if it was there).
- **Delete:** "Delete preset “X”?", secondary text "This can't be undone.", buttons *Cancel* / *Delete* (destructive style, `destructive-action` CSS class, Cancel is the default). It sends `delete X`.
- **Clear:** "Reset the amp to defaults?", secondary text "Unsaved changes will be lost.", buttons *Cancel* / *Reset*. It sends `reset`.

After each action:

| Action | Status line | Dropdown | Guitar frame |
|---|---|---|---|
| Save | `saved NEW` | NEW selected, no recall | `show_guitar(NEW)` |
| Delete | `deleted X` | placeholder | hidden |
| Clear | `reset to defaults` | placeholder | hidden |

When any reply starts with `error:` or `ctl()` raises `OSError`, show the error in the status line. Nothing else changes.

- [ ] **Step 2: Update the docstring and the README window paragraph** to describe the three buttons in one or two sentences.

- [ ] **Step 3: Verify in the real window**

Run `bin/aida-x-live`. Then check each of the following:
- With the placeholder selected, Delete is greyed out. Save asks for a name. Enter `zz-test` and it gets saved and selected, and the sound doesn't change (no recall).
- Save on `zz-test` and choose Overwrite: the status shows `saved zz-test`. Then choose Save as copy…: it's prefilled `zz-test-2`. Replace it with `zz-test` and you get the overwrite prompt. Cancel that, then save it as `zz-test two words`.
- The name dialog's OK is greyed out for an empty name and for `a/b`.
- Select `r-u-mine`, choose Save as copy…, and save as `zz-test-guitar`. `zz-test-guitar.guitar.json` now exists and the guitar frame shows the same settings as r-u-mine.
- Delete `zz-test`, `zz-test two words` and `zz-test-guitar`, choosing Cancel once first: the first Cancel leaves the preset in place, and then each is gone from the list and from the folder.
- Clear → Cancel changes nothing. Clear → Reset changes the sound to the default, the dropdown shows the placeholder and the guitar frame is hidden.
- `bin/aida-x-ctl quit`. In the still-open window, Save, Delete (select a preset first: the list is stale) and Clear each show an error in the status line, and the window stays open. Cancel any dialog that opens before the call.

Finally, `ls ~/.local/state/aida-x/presets | grep zz-test` prints nothing.

- [ ] **Step 4: Commit**

```bash
git add bin/aida-x-presets README.md
git commit -m "Picker: save, delete and clear buttons"
```
