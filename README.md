# ArcWeave Exporter — SolidCraft Exporter Plugin (`arcweave-export`)

Official SolidCraft Workshop & single-ZIP release mirror for the **ArcWeave Exporter** plugin (`craft:plugin@0.2.0`), enabling **1-click installation via SolidCraft Workshop or `Install from URL…`** and automatic in-app updates (`updates.github`).

![ArcWeave Free-Strand Lattice Wall](images/demo-strand-wall.png)

> [!IMPORTANT]
> **Two-plugin setup:** This plugin (`ArcWeave Exporter`) adds the `File › Export` formats. To configure generators, run preflight diagnostics, and preview 3D toolpaths in the viewport, also install the companion **[ArcWeave](https://workshop.solidcraft.io/plugin/hainlein/arcweave)** plugin ([GitHub](https://github.com/Hainlein4711/arcweave-solidcraft)).

- **SolidCraft Workshop:** https://workshop.solidcraft.io/plugin/hainlein/arcweave-export
- **Companion command plugin (`arcweave`):** [Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave) · [GitHub](https://github.com/Hainlein4711/arcweave-solidcraft)
- **Full source code, CLI, Browser Studio, examples & issue tracker:** https://github.com/Hainlein4711/ArcWeave
- **License:** Dual-licensed under **MIT OR Apache-2.0** (see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE)).

**Requires SolidCraft 0.50.0 or newer.** If the install fails, update SolidCraft first.

## Install in SolidCraft

1. **Recommended:** Open **[ArcWeave Exporter on SolidCraft Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export)** (and **[ArcWeave](https://workshop.solidcraft.io/plugin/hainlein/arcweave)**) and click **Open in SolidCraft**.
2. Or open **Preferences › Plugins › Install from URL…** and paste:
   ```text
   Hainlein4711/arcweave-export-solidcraft
   ```
   *(or `https://github.com/Hainlein4711/arcweave-export-solidcraft`)*
3. Review the requested permissions and click **Install**, then install **`Hainlein4711/arcweave-solidcraft`** as well.

Step-by-step guide with pictures: [SOLIDCRAFT-QUICKSTART.md](https://github.com/Hainlein4711/ArcWeave/blob/main/docs/SOLIDCRAFT-QUICKSTART.md)

## Supported Export Formats (`formats@0.2`)

- `.gcode` — Non-planar G-code (Klipper, Marlin, RepRapFirmware, Dual-CoreXY)
- `.gcode3mf` — 3MF G-code container
- `.awstl` — 3D strand preview mesh (binary STL)
- `.awglb` — 3D volumetric-flow heatmap mesh (binary glTF 2.0)

![ArcWeave Non-Planar Wave Vase](images/demo-wave-vase.png)

![ArcWeave Non-Planar Dome](images/demo-nonplanar-dome.png)

> [!WARNING]
> Non-planar and free-strand toolpaths move X, Y, and Z simultaneously. Always verify generated G-code in a previewer, adapt your `MachineProfile` / print-head collision envelope, and supervise initial runs. Provided **"AS IS"** without warranty (`MIT OR Apache-2.0`).

## In SolidCraft

![ArcWeave Exporter in SolidCraft](images/in-app.png)

## Works well with

- **[ArcWeave](https://workshop.solidcraft.io/plugin/hainlein/arcweave)** — Configure, validate, and preview non-planar toolpaths directly inside SolidCraft.
- **[FDM Toolkit](https://workshop.solidcraft.io/plugin/hainlein/fdm-toolkit)** — Check CAD body geometry and print readiness before exporting toolpaths.

## Feedback & Questions

Have you tried ArcWeave Exporter on a part or slicer? Leave a comment on the [Workshop page](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export) or open an issue on [Hainlein4711/ArcWeave](https://github.com/Hainlein4711/ArcWeave/issues). Every comment is read and answered.


## Support

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B.svg?logo=ko-fi&logoColor=white)](https://ko-fi.com/hainlein) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00.svg?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/spookyger0)

ArcWeave Exporter is free and open-source (`MIT OR Apache-2.0`). If it saves you time or helps with your projects, you can optionally support its development on [Ko-fi](https://ko-fi.com/hainlein) or [Buy Me a Coffee](https://www.buymeacoffee.com/spookyger0).
