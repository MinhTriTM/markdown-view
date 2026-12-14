# Markdown View

[Tiếng Việt](README.md) · [Roadmap](ROADMAP.md) · [Architecture](docs/ARCHITECTURE.md)

Markdown View is an open-source Markdown viewer and editor developed incrementally in this order:

1. Android
2. Samsung DeX
3. Windows
4. Linux
5. macOS

The goal is a fast, clean, local-first reading experience with no required account and no document uploads.

> Status: project setup and planning. No release build is available yet, and the app is not published on Google Play.

## Planned features

- Open `.md`, `.markdown`, and `.txt` files through system pickers and file associations.
- Render headings, lists, tables, quotes, code, links, images, task lists, footnotes, and later math and diagrams.
- Plain-text editing with live preview or split view on wide screens.
- In-document search, heading outline, and quick navigation.
- Recent files, bookmarks, favorite folders, and session restore.
- Light/dark themes, font size, line width, reading font, and monospace font.
- Later HTML/PDF export and desktop printing.
- Offline operation; user files remain under user control.

## Samsung DeX

DeX is a dedicated milestone, not merely enlarged Android:

- Large resizable windows and multi-column layouts.
- Mouse hover, scrolling, text selection, and context menus.
- Keyboard shortcuts for open, save, search, view/edit switching, and outline navigation.
- Drag and drop, split screen, and window-state restore.
- Testing on real Samsung hardware and external displays.

## Incremental development

Each stage expands only after the previous one is usable, tested, and available as a preview release. The project will not build all five platforms at once.

## Proposed technology

Flutter and Dart for the shared interface, a UI-independent Markdown core, and platform adapters for files, shortcuts, windows, and packaging. The final decision will be recorded in [the architecture document](docs/ARCHITECTURE.md) after the first Android prototype.

## Contributing, privacy, and security

See [CONTRIBUTING.md](CONTRIBUTING.md), [PRIVACY.md](PRIVACY.md), and [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE).
