# Changelog

Versions below without a `v` prefix are internal development builds that
came before the first public release (`v0.15.0`) — never separately
published here, listed only so the release history makes sense.

## v0.61.1 — 2026-12-07

- Fix: the Split Workspace buttons were missing on Beta 2026.200 with its new
  flexible splitting. Each button now splits the pane it sits on.
- Split Workspace buttons now also show in detached IDE windows.

## v0.61.0 — 2026-12-06

- New: the plugin's hotkeys (`F11` bottom dock, `Shift+F4` Recent Resources,
  `I` and `M` in the Room Editor) can be changed under Preferences >
  Keyboard, in one "GM QoL Toolbox" group. Defaults are unchanged, and the
  "Press F11" hint on the bottom dock follows the new key.

## v0.60.3 — 2026-12-05

- Fix: changing an option no longer overwrites other plugins' settings in the
  shared `plugins_settings.json`, and a damaged file is left untouched.

## v0.60.2 — 2026-12-05

- Fix: "Project Statistics" no longer shows "Rooms" twice; the Rooms section
  now shows the numbers of UI layers and flex panels instead.

## v0.60.1 — 2026-12-05

- Fix: the plugin no longer prints startup and diagnostic lines to the
  Output panel; only error messages remain.

## v0.60.0 — 2026-12-05

- New: "Find All Objects With This Event" in the right-click menu of an
  event (Events window, Inspector, Code Editor 2 event headers) — lists
  every object that has it, own or inherited. Collision events also get
  "Find All Objects With Any Collision Event".
- New: "Open <object>" for Collision events now also works in the Inspector
  and Code Editor 2, and sits right below "Add Event".
- New: "Project Statistics" (`Plugins` menu) — asset counts per type, plus
  object, room and sprite figures.
- New: Check Asset Usage covers Sounds and Scripts, including "Find
  orphans". Scripts are checked by every function, enum and macro they
  declare.
- New: Check Asset Usage also lists collisions with an object's parents and
  objects inheriting those events.
- New: Toolbox Results is now a table with resource icons, sorting,
  resizable columns, per-type filter buttons and a search box.
- New: "Copy Name" / "Copy Unique ID" in the title bar menu of Room Editor
  item properties windows; for instances they read "Copy Object Name" /
  "Copy Instance ID".
- New: with Code Editor 2 enabled, objects in the Inspector get green
  Parent / Variable Definitions icons and a "Find Usages" button.
- New: icons on entries in the File, Help, Build and Plugins menus.

## v0.50.1 — 2026-11-29

- Fix: Preferences search no longer prints diagnostic lines to the Output panel.

## v0.50.0 — 2026-11-18

- New: search box in File > Preferences — a "Search settings..." field above
  the category tree. From 2 characters it narrows the tree to matching
  settings, opens the first match and highlights matching rows.
- New: split-workspace buttons in the tab strip — "Split Vertically /
  Horizontally" and "Close Split Workspace" right next to the tab list.
  Can be turned off in Preferences.

## v0.40.0 — 2026-11-14

- New: an "Add to Favourites" heart in the Object and Sprite editor
  windows (next to the Name field) — adds/removes the asset to/from the
  Asset Tree's Favourites. White when it's a favourite. Can be turned off
  in Preferences.
- New: "Copy Name" added next to "Find in Resource Tree" in the right-click
  menu of resource editor windows/tabs.
- New: right-click menu of the Room Editor's layer item list now has "Edit
  Asset" (opens the asset's editor in the workspace), "Find in Resource
  Tree", "Copy Name" and "Copy Unique ID". Each has its own Preferences
  switch.
- New: "Move Assets" can now move only tile layers ("All tile layers"),
  and offers three ways to handle tile layers: shift the tiles by grid
  cells (default), move the layer offset by pixels, or skip them. The tile
  options are hidden when the chosen scope has no tile layers.
- Fix: the Width/Height ("Scale in px") rows no longer push the bottom
  fields of the Room Editor's instance/graphic properties windows out of
  view — the window now really grows to fit.
- Fix: the lens button in Object Editor's Variable Definitions could sit
  too far right, covering the default buttons, the first time the window
  was opened after starting the IDE.
- Removed: the "Search overrides" button from the docked Inspector (it
  stays in the Object Editor and in a room instance's Variable
  Definitions window), since the Inspector can show several selected
  assets at once.
- Tested on GameMaker Beta 2026.100.0.1199, ahead of the next LTS.

## v0.30.0 — 2026-08-30

- New: "Search Variable Overrides" (`Plugins` menu, also reachable from the
  Object Editor and the docked Inspector) — pick an object, choose which
  of its Variable Definitions (own or inherited) to search for, optionally
  include child/subclass objects, and find every room instance overriding
  one of them.
- New: "Re-run" button added to the top toolbar, right after Run and before
  Stop. Re-runs the last build the same way Build > Re-run does, greyed out
  when re-running isn't currently available. Can be hidden via a new
  Preferences toggle (shown by default).
- New: tag filtering in both "Advanced Search" and "Room Assets Palette" —
  a "Tags:" dropdown restricts results to resources carrying any of the
  checked project tags.
- New: a "Check Asset Usage" button added to the top toolbar, alongside
  the existing Search and Replace / Advanced Search ones.
- Fix: Object Editor's green Parent/Variable Definitions icons now also
  update when the editor was opened from a Room Editor instance, and now
  count variables inherited from a parent object too (previously stayed
  grey in both cases).
- Fix: "Advanced Search" no longer overwrites another tool's results
  already shown in the shared results panel with its own placeholder
  text; the "Ignore comments" checkbox is now remembered between openings.
- Every option on the "GM QoL Toolbox Options" preferences page now starts
  with the name of the feature it belongs to, making the (long) list
  easier to scan.
- The Object/Sprite Editor "Usage" button is now labelled "Find Usages".

## v0.20.0 — 2026-08-30

- New: "Check Asset Usage" replaces the separate "Check Object Usage" and
  "Check Sprite Usage" tools with one unified window covering Object,
  Sprite, and Room:
  - Pick an asset type and asset, then "Check usage" or "Find orphans"
    (Find orphans applies to Object/Sprite only).
  - Room usage now also checks every Object's Variable Definitions list
    for Asset-type variables pointing at that room.
  - Scope checkboxes let you skip the GML code scan or the other `.yy`
    files scan; an "Ignore comments" option filters GML matches inside
    comments.
  - "Search also for all children" (Object only) extends the check to
    every descendant object too.
- New: "Recent Resources" now allows searching. Also includes GM Native "Recent" item from Asset Browser on project load, so even some item closed in previous session are now appearing in the list.
- Fix: the Advanced Search / Check Asset Usage results panel could show a
  blank or stale status line, including losing the "Done in Xs. N
  matches" summary on a 0-result search.
- Fix: the Preferences ("GM QoL Toolbox Options") page's scrollbar could
  get stuck at the bottom when opened from the Plugins menu.

## v0.19.3 — 2026-08-29

- Third GMPM release (verifying GMPM webhook notification on publish).

## v0.19.2 — 2026-08-26

- Second GMPM release.

## v0.19.1 — 2026-08-25

- GMPM compatibility attempt (no functional changes).

## v0.19.0 — 2026-08-25

- New: a preferences option (Object Editor) to force a minimum width for
  the Events window, which normally can't be resized wider until the
  Variable Definitions window is also open.

## v0.18.7 — 2026-08-25

- Fixed: the top toolbar's Search/Advanced Search buttons could get lost or
  moved into the wrong toolbar when switching between a Room tab and a
  Workspace tab, or duplicated when reopening a Room tab repeatedly.
- New: a preferences option to hide the top toolbar Search/Advanced Search
  buttons.

## v0.18.6 — 2026-08-25

- Fixed: the installer no longer fails on a fresh GameMaker LTS 2026
  install that has never loaded a plugin or GMPM package before — it now
  creates the `Plugins` folder if it's missing instead of erroring out.

## v0.18.5 — 2026-08-25

- Fixed: the F11 "show/hide bottom dock" hotkey no longer collides with the
  debugger's own "Step Into" hotkey while the Debugger tab is focused.
- Fixed (GameMaker Beta): the canvas right-click menu's "Rearrange Windows"
  and "Close All Windows" entries, and the F11 fix above, now also work
  with Beta's new split/tiling workspace layout.
- Fixed (GameMaker Beta/Code Editor 2): Recent Resources (Shift+F4) and
  Find in Resource Tree now also detect scripts/code opened in the Code
  Editor 2 experimental editor.

## v0.18.0 — 2026-08-25

- New: quick-access toolbar buttons for Search and Replace and Advanced
  Search on the IDE's main toolbar.
- Advanced Search: the search box is now a real dropdown with recent
  searches, and the resource-type filters were simplified into a single
  "Include" dropdown (all types included by default) instead of a grid of
  exclude checkboxes.
- Fixed: opening the full Object/Sprite Usage report from the Inspector or
  Editor no longer immediately re-runs the check — it just pre-selects the
  resource so you can press Check yourself.
- Recent Resources (Shift+F4): clicking anywhere in a row now opens it (not
  just the name text), and resources still open elsewhere are shown with a
  green tint.
- Fixed: the shared results panel no longer pops open by itself when
  opening a search/usage window — only when there are actual results to
  show.
- Preferences: the two donation links are now listed separately.
- Fixed: the "Search and Replace" and "Advanced Search" toolbar buttons no
  longer disappear after closing a room or workspace tab.
- Fixed: the installer scripts no longer fail on GameMaker's `plugins.json`
  when it was written with trailing commas.

## v0.17.0 — 2026-08-24

- **New: Advanced Search** (`Plugins` menu) — project-wide text/regex search
  that can exclude whole resource categories (Objects, Scripts, Sequences,
  Rooms, Notes, Timelines, Shaders) or a named Asset Browser group (and its
  subgroups) from the results — e.g. skip a vendored "Extensions"/"GMLive"
  folder full of generated code. Also searches Extension code, which the
  native Search & Replace never does. Includes a Regex mode (with a
  timeout guard against runaway patterns) and a small recent-searches
  dropdown.
- Fixed: `Find in Resource Tree` silently did nothing if the Asset Browser
  had an active search/filter hiding the target, or if its window wasn't
  the one on top.
- Fixed: clicking a room-instance row in Check Object/Sprite Usage only
  opened the room, without switching to the right layer or selecting the
  instance.
- Sprite Editor's "Usage" is now a one-click button in the same spot,
  matching how Object Editor already works, instead of a collapsible
  section.
- The Inspector's "Sprite Usage" section is now truly lazy — it no longer
  computes anything until you actually expand it, matching Object Usage's
  existing behaviour.
- New Preferences options to hide just the docked Inspector's "Sprite
  Usage"/"Object Usage" section, independent of the Editor's own button.

## v0.16.0 — 2026-08-23

- Check Sprite Usage — find where a sprite is used (objects, rooms, code),
  plus an orphan-sprite finder, and Usage sections in the Sprite Editor and
  docked Inspector
- Width/Height in pixels ("Scale in px") for room instances and sprite
  assets — editable pixel size next to Scale X/Scale Y, in the properties
  window and the Inspector, kept in sync with it
- `Copy Range as Text` (Font Editor) — copy every character across every
  defined range to the clipboard as one string
- Fixed: `Move Assets` opened a new window every time instead of reusing
  the one already open for that room, and could stay open after its room
  tab closed
- Fixed: `Move Assets` (`M`) and instance-override highlighting (`I`)
  triggering while typing in a text field elsewhere in the IDE

## v0.15.0 — 2026-08-23

First public release.

- Check Object Usage — find where an object is used across objects, rooms, parents and code
- GM QoL Toolbox Options page in `File > Preferences` to toggle every feature individually
- Usage button (Object Editor) and Usage section (Inspector) for quick, in-place usage lookups
- `Collision (Select)...` searchable object picker for Add/Change Event
- `Convert to Frames` Auto checkbox in the Image Editor's strip-import dialog
- `F11` to collapse/expand just the bottom dock
- `Find in Resource Tree`, `Rearrange Windows` / `Close All Windows` on the workspace
- `Shift+F4` Recent Resources list
- Room Editor: Move Assets, Room Assets Palette, highlighting instances with overrides (`I`)

See the [README](README.md) for the full feature list and details.

## 0.14.0 — 2026-08-23

- Renamed to **GM QoL Toolbox**.
- New **GM QoL Toolbox Options** page in `File > Preferences` (also from
  the `Plugins` menu) — a checkbox per feature, plus a setting for how
  many Recent Resources to remember.
- `Collision (Select)...` — searchable object picker for Add/Change
  Event, next to the built-in `Collision` submenu.
- First-run and update notices pointing to the new Options page.

## 0.0.13 — 2026-08-23

- `F11` — collapse/expand just the bottom dock.
- Open the collision object — right-click or middle-click a Collision
  event in the Events window.
- `Convert to Frames`: Auto checkbox — computes frame count
  automatically in the Image Editor's strip-import dialog.
- Highlighting instances with overrides — hold `I` in the Room Editor.
- `M` — quick-open Move Assets.

## 0.0.11 — 2026-08-21

- Stability fix: plugin windows now close properly when switching
  projects, preventing a crash.

## 0.0.10 — 2026-08-21

- Room Assets Palette — insert objects, sprites and sequences into a
  room without the Asset Tree, by drag-and-drop or `ALT`+click.

## 0.0.9 — 2026-08-20

- Move Assets — shift a room layer's contents by an X/Y offset, from the
  Room Editor toolbar.

## 0.0.8 — 2026-08-20

- Bug fixes and polish for Check Object Usage and the Inspector Usage
  section.

## 0.0.7 — 2026-08-20

- Usage button (Object Editor) and Usage section (Inspector) for quick,
  in-place object-usage lookups.

## 0.0.6 — 2026-08-20

- `Shift+F4` — quick list of recently used resources.

## 0.0.5 — 2026-08-20

- `Rearrange Windows` — line up open workspace windows into a column.

## 0.0.4 — 2026-08-20

- `Close All Windows` moved higher up in the workspace right-click menu.

## 0.0.3 — 2026-08-20

- `Find in Resource Tree` — right-click a resource tab to locate it in
  the Asset Tree.

## 0.0.2 — 2026-08-20

- Green Parent/Variable Definitions section icons in the Object Editor.

## 0.0.1 — 2026-08-20

- Check Object Usage — the first real feature: find where an object is
  used (parent/child, collision events, room instances, code) with a
  native object picker.
