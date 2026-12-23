# Arquivos / Files

Loja entry for the system's file manager (API 5 system app). It is codeless:
the file manager ships with the system (the `arch-player` package and
`/usr/bin/start_archfiles.sh`) and is ON by default. This module only
toggles it: removing it switches the Arquivos app off, installing it
switches it back on.

- Two panes, shortcuts, favorites, recents, search, trash, editor and undo.
- Permission: `files` (the launcher shows it as a warning line).
- No entry file, no settings pages, no hooks.

Needs ArcherOS with the launcher's API 5 system apps.

Icon: [Lucide](https://lucide.dev) 0.468.0 `folder-open` (ISC), unmodified.

SPDX-License-Identifier: GPL-2.0-or-later
