# Desktop environments, panels and shell customization

| Project | Official source | License / model | Notes |
|---|---|---|---|
| YASB Reborn | [GitHub](https://github.com/amnweb/yasb) | MIT | Python/QML customizable status bar with widgets and configuration. |
| Zebar | [Website](https://zebar.app/) · [GitHub](https://github.com/glzr-io/zebar) | GPL-3.0 | Web-based bars and widgets; flexible JavaScript/TypeScript customization. |
| Seelen UI | [Website](https://seelen.io/) · [GitHub](https://github.com/eythaann/Seelen-UI) | Needs verification | Desktop shell customization and replacement-style experience. |
| Windhawk | [Website](https://windhawk.net/) · [GitHub](https://github.com/ramensoftware/windhawk) | GPL-3.0 | Framework for installing community Windows modifications; individual mods have their own licenses. |
| Rainmeter | [Website](https://www.rainmeter.net/) · [GitHub](https://github.com/rainmeter/rainmeter) | GPL-2.0 (verify bundled components) | Desktop widgets and skins; not a taskbar replacement by itself. |
| TranslucentTB | [GitHub](https://github.com/TranslucentTB/TranslucentTB) | GPL-3.0 | Taskbar appearance customization. |
| Lively Wallpaper | [Website](https://www.rocksdanister.com/lively/) · [GitHub](https://github.com/rocksdanister/lively) | GPL-3.0 | Animated and interactive desktop wallpapers. |
| Open-Shell | [GitHub](https://github.com/Open-Shell/Open-Shell-Menu) | MIT | Classic Start menu and Explorer enhancements. |
| ExplorerPatcher | [GitHub](https://github.com/valinet/ExplorerPatcher) | GPL-2.0 | Windows shell/taskbar customization; OS updates can affect stability. |
| TrafficMonitor | [GitHub](https://github.com/zhongyang219/TrafficMonitor) | GPL-3.0 | Network speed and system monitoring in a compact panel. |
| [Vealo – Clean Desktop](https://store.steampowered.com/app/4940750/Vealo_Clean_Desktop/) | [Steam page](https://store.steampowered.com/app/4940750/Vealo_Clean_Desktop/) · [Help](https://vealo.app/help/) | Proprietary; free base app + paid Pro DLC | Windows 10/11 desktop customization suite: gathers desktop icons into a searchable panel, supports themes, wallpapers/video wallpapers, widgets, effects, cursors, profiles, multi-monitor layouts and RGB lighting integrations. Vealo Pro is a one-time purchase (Steam listed $2.99 at review time); no subscription. No public source repository or open-source license is listed on the Steam page. |

## Panel architecture: YASB vs Zebar

- **YASB** is a native-oriented Python/QML approach with a widget/configuration ecosystem.
- **Zebar** uses web technologies and is attractive when building custom widgets with JavaScript/TypeScript.
- Neither is automatically the better choice: compare startup behavior, update frequency, popup handling, plugin quality and resource use on the same machine.

## Cautions

Shell customization tools can conflict with Windows updates or each other. Introduce one modification at a time and keep a recovery path.
