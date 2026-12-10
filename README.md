# ArcWeave Exporter — SolidCraft Exporter Plugin (`arcweave-export`)

Official SolidCraft Workshop & single-ZIP release mirror for the **ArcWeave Exporter** plugin (`craft:plugin@0.2.0`), enabling **1-click installation via SolidCraft Workshop or `Install from URL…`** and automatic in-app updates (`updates.github`).

![ArcWeave Free-Strand Lattice Wall](images/demo-strand-wall.png)

- **Full source code, CLI, Browser Studio, examples & issue tracker:** https://github.com/Hainlein4711/ArcWeave
- **Companion command plugin (`arcweave`):** https://github.com/Hainlein4711/arcweave-solidcraft
- **License:** Dual-licensed under **MIT OR Apache-2.0** (see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE)).

## Install in SolidCraft

1. Install from **SolidCraft Workshop**, or open **Preferences › Plugins › Install from URL…** and paste:
   ```text
   Hainlein4711/arcweave-export-solidcraft
   ```
   *(or `https://github.com/Hainlein4711/arcweave-export-solidcraft`)*
2. Review the requested permissions and click **Install**.
3. Also install **`Hainlein4711/arcweave-solidcraft`**: it stores the settings in the design (`configure`), checks them (`diagnostics`), shows the toolpath in SolidCraft (`preview`) and keeps your own `MachineProfile`.

Step-by-step guide with pictures: [SOLIDCRAFT-QUICKSTART.md](https://github.com/Hainlein4711/ArcWeave/blob/main/docs/SOLIDCRAFT-QUICKSTART.md)

## Supported Export Formats (`formats@0.2`)

- `.gcode` — Non-planar G-code (Klipper, Marlin, RepRapFirmware, Dual-CoreXY)
- `.gcode3mf` — 3MF G-code container
- `.awstl` — 3D strand preview mesh (binary STL)
- `.awglb` — 3D volumetric-flow heatmap mesh (binary glTF 2.0)

![ArcWeave Non-Planar Wave Vase](images/demo-wave-vase.png)

> [!WARNING]
> Non-planar and free-strand toolpaths move X, Y, and Z simultaneously. Always verify generated G-code in a previewer, adapt your `MachineProfile` / print-head collision envelope, and supervise initial runs. Provided **"AS IS"** without warranty (`MIT OR Apache-2.0`).
