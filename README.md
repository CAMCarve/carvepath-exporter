# Export G-code for Carvepath

> **Deprecated**, with Carvepath. CNC routing for SolidCraft has moved to **Routing**, a specialty
> tab built into SolidCraft that exports G-code itself, so no plugin is needed. See [Routing's README](https://github.com/CAMCarve/routing#install) to install
> it. No releases will follow 0.5.0.

This repository holds only the releases of **Export G-code** (`carvepath-exporter`), the
SolidCraft plugin that writes [Carvepath](https://github.com/CAMCarve/Carvepath)'s toolpaths as
G-code. Its source, issues and documentation are in
[CAMCarve/Carvepath](https://github.com/CAMCarve/Carvepath).

SolidCraft needs each plugin in a repository of its own to install it from a URL and offer its
updates, so the exporter's `carvepath-exporter.zip` is released here, built from the same tag as
Carvepath's.

To install, follow [Carvepath's README](https://github.com/CAMCarve/Carvepath#install): in
SolidCraft's **Preferences › Plugins › Install from URL…**, install `CAMCarve/Carvepath`, then
`CAMCarve/carvepath-exporter`.

Carvepath is alpha software, provided as is, without warranty of any kind; see its
[Disclaimer](https://github.com/CAMCarve/Carvepath#disclaimer). Licensed under the Apache License
2.0 (see [LICENSE](LICENSE)).
