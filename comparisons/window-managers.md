# Window managers: comparison framework

## Candidates

- [GlazeWM](https://github.com/glzr-io/glazewm) — GPL-3.0; i3-inspired, YAML configuration.
- [komorebi](https://github.com/LGUG2Z/komorebi) — custom license, not OSI-approved open source.
- [Astur](https://github.com/Page011/Astur) — Apache-2.0; early-stage project.
- [Whim](https://github.com/dalyIsaac/Whim) — license and current maturity need verification.
- [FancyWM](https://github.com/FancyWM/FancyWM) — verify current license and feature set.
- [workspacer](https://github.com/workspacer/workspacer) — MIT; maintenance status should be checked.

## Evaluation matrix

| Dimension | What to test |
|---|---|
| Layouts | Tiling, monocle, floating, dynamic, scrolling |
| Workspaces | Naming, switching, persistence, monitor behavior |
| Rules | Process/title matching, floating exceptions, app-specific behavior |
| Configuration | Format, validation, reload, scripting, documentation |
| Integration | Bar, launcher, hotkeys, notifications |
| Reliability | Sleep/resume, display changes, crashes, Explorer restarts |
| Compatibility | Games, fullscreen, UWP, elevated windows, remote desktop |
| Performance | Idle and active CPU/RAM measured under identical conditions |
| License | Exact upstream license and commercial/redistribution restrictions |

Do not declare a winner from feature lists alone. Run the same workflows on the same Windows build and hardware.
