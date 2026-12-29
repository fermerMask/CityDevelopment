# IKOMAP · City Development

[日本語の原文](README.ja.md)

A Japanese tourism app prototype built with Python, Kivy and KivyMD. The interface explores how visitors might move from a welcome screen to local recommendations and a city map.

![Concept illustration for IKOMAP · City Development](overview.svg)

*Concept illustration*

## Explore the prototype

| File | What to inspect |
| --- | --- |
| [UI.kv](UI.kv) | Splash screen, tabs and navigation labels |
| [main.py](main.py) | Screen classes, Japanese font registration and map coordinates |
| [assets/font](assets/font/) | Japanese typefaces bundled with the project |

The navigation includes Home, Map and Search. Several tabs contain placeholder text. Attraction search and shopping recommendations are design goals.

## Development notes

The original environment uses Kivy, KivyMD with the legacy `MDTabsBase` API and `kivy_garden.mapview`. Package versions are unpinned.

Before launching, point `resource_add_path` in `main.py` at the local `assets/font` directory. The original path is specific to the developer’s Windows machine. The splash asset contains SVG data despite its PNG extension and may need conversion for your image provider.

Run `python main.py` from the repository root so Kivy can locate `UI.kv`. Start by checking that the welcome screen opens and the Japanese text renders correctly.
