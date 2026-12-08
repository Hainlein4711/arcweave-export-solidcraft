# ArcWeave Exporter — SolidCraft Exporter Plugin (`arcweave-export`)

Official single-ZIP release mirror for the **ArcWeave Exporter** SolidCraft plugin (`craft:plugin@0.2.0`), enabling **1-click installation via `Install from URL…`** and automatic in-app updates (`updates.github`) in SolidCraft.

- **Full source code, CLI, Browser Studio, examples & issue tracker:** https://github.com/Hainlein4711/ArcWeave
- **Companion command plugin (`arcweave`):** https://github.com/Hainlein4711/arcweave-solidcraft

## Install in SolidCraft

1. Open **Preferences › Plugins › Install from URL…** in SolidCraft.
2. Paste:
   ```text
   Hainlein4711/arcweave-export-solidcraft
   ```
   *(or `https://github.com/Hainlein4711/arcweave-export-solidcraft`)*
3. Review the requested permissions and click **Install**.
4. Also install **`Hainlein4711/arcweave-solidcraft`** if you want in-document `configure`, `diagnostics`, and custom `MachineProfile` storage.

## Supported Export Formats (`formats@0.2`)

- `.gcode` — Non-planar G-code (Klipper, Marlin, RepRapFirmware, Dual-CoreXY)
- `.gcode3mf` — 3MF G-code container
- `.awstl` — 3D strand preview mesh (binary STL)
- `.awglb` — 3D volumetric-flow heatmap mesh (binary glTF 2.0)

> [!WARNING]
> Non-planar and free-strand toolpaths move X, Y, and Z simultaneously. Always verify generated G-code in a previewer, adapt your `MachineProfile` / print-head collision envelope, and supervise initial runs. Provided **"AS IS"** without warranty (`MIT OR Apache-2.0`).
