# Workspace Layout

Per-workspace tiling ratios for Hyprland on Omarchy. Drag the dividers and the
real windows follow: 25/50/25, main and side, thirds, a grid, or your own shape.

![The panel](screenshots/panel.png)

This is a fork of [bjarneo/omarchy-workspace-layout](https://github.com/bjarneo/omarchy-workspace-layout).
It is up to date with upstream 1.5.2 and was last tested on Omarchy 4.6.2
(Hyprland 0.57.2) on 2026-12-24.

## Install

```bash
omarchy plugin add https://github.com/spaghetticodez/omarchy-workspace-layout --enable
```

Update:

```bash
omarchy plugin update bjarneo.workspace-layout
```

The plugin id stays `bjarneo.workspace-layout`, so your layouts, pins and bar
position carry over from the original.

## Use

Click the bar icon. Pick a workspace, drag the dividers, pin apps to slots, and
save the arrangement as a profile. The full manual is in
[docs/guide.md](docs/guide.md), every feature is listed in
[docs/features.md](docs/features.md), and the command line is in
[docs/cli.md](docs/cli.md).

## What this fork changes

- **A pin can open where you launch it.** Upstream, every pin is a fixed
  Hyprland rule, so a pinned terminal always jumped to its workspace. `Edit` on
  a pin now has **New windows**: *always* (the old behaviour, still the
  default), *first window* only, or *where launched*, which keeps the app's
  slot on its own workspace but never moves a window.
- **Super+L and Super+N.** Follow even a return to the default that writes
  no workspace file, without treating a reload as another key press. The open
  canvas follows workspace changes unless pinned or mid-drag.
- **Upgrading to 1.5.0:** the new panel supports per-monitor workspace blocks,
  Tabbed workspaces and mixed apps in one place. Back up `workspace-layout.json`
  before updating: the next save uses version 2. Unassigned workspaces follow
  Omarchy. Review old custom launch commands in the app editor before use.
- **Borders that only show when focus moves.** Optional (`Flash borders on
  focus` at the foot of the panel): all borders stay transparent, tab-group
  borders included, and the
  active one shows in your theme's colour for two seconds after a focus
  change. Made for OLED panels. It changes colours only, so windows are not
  resized on every focus change the way a `border_size` toggle does.
- **One background sync instead of two.** Omarchy 4.x mounts the plugin's
  service next to its bar widget, so both ran a file watcher and applied every
  change twice (upstream issue #14). The service now owns that work.

Each change has tests that fail on the original code (`node --test
tests/model.test.js`).

## Remove

```bash
omarchy plugin remove bjarneo.workspace-layout
rm ~/.config/hypr/omarchy-workspace-layout.lua
```

The guarded `dofile` line in `~/.config/hypr/hyprland.lua` can stay; it does
nothing once the generated file is gone.

## Development

```bash
node --test tests/model.test.js   # needs lua for the Lua cross-checks
```

Notes on how the pieces fit: [docs/development.md](docs/development.md).

## Credits

Written by [Bjarne Oeverli](https://github.com/bjarneo), with contributions
from the upstream contributors. MIT licensed, see [LICENSE](LICENSE).
