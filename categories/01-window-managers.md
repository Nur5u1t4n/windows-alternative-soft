# Window managers

Tools that arrange, tile or manage application windows and workspaces.

| Project | Official source | License / model | Notes |
|---|---|---|---|
| GlazeWM | [Website](https://glazewm.com/) · [GitHub](https://github.com/glzr-io/glazewm) | GPL-3.0 | i3-inspired tiling manager; YAML configuration; rules and workspaces. |
| komorebi | [Website](https://komorebi.komorebi.org/) · [GitHub](https://github.com/LGUG2Z/komorebi) | Custom Komorebi License 2.0; **not OSI-approved open source** | Rust-based tiling manager. Read restrictions carefully, especially for commercial use and redistribution. |
| Astur | [Website](https://astur.app/) · [GitHub](https://github.com/Page011/Astur) | Apache-2.0 (verify current repo) | Young Rust project; includes multiple layouts and workspace features. Treat as experimental until maturity is established. |
| Whim | [GitHub](https://github.com/dalyIsaac/Whim) | Needs verification | Extensible/dynamic window manager; check current release and license. |
| FancyWM | [Website](https://fancywm.com/) · [GitHub](https://github.com/FancyWM/FancyWM) | Needs verification | Dynamic tiling window manager with a graphical workflow. |
| workspacer | [GitHub](https://github.com/workspacer/workspacer) | MIT | C# tiling manager; reported maintenance-mode status should be rechecked. |
| bug.n | [GitHub](https://github.com/fuhsjr00/bug.n) | GPL-3.0 | AutoHotkey-based tiling manager; check compatibility and maintenance. |
| QuireTWM | Canonical link not yet confirmed | Needs verification | Candidate mentioned for research. Do not rely on a guessed repository URL; add after canonical project identity is confirmed. |

## What to compare

- Tiling layouts and whether layouts are dynamic, manual or scrolling.
- Workspaces, monitors and per-monitor behavior.
- Window rules, floating exceptions and application matching.
- Configuration format, reload behavior and scripting.
- Recovery after crashes, sleep/resume and display changes.
- Compatibility with games, elevated windows, UWP apps and fullscreen applications.
- Resource usage measured under the same test conditions.

## Important distinction

A tiling window manager is not a full desktop shell. It may need a separate panel, launcher, hotkey daemon and notification solution.
