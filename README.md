<h1 align="center">Adobe Substance 3D Painter 2026 - Layered PBR Texturing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Adobe Substance 3D Painter 2026 - layered PBR painting, particle brush system, procedural wear, 3D texturing tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Adobe Substance 3D Painter 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>

<p align="center">
  <a href="https://ramirezthomas.github.io/adobe-substance-3d-painter-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added the particle brush system to the Brushes panel, scattering surface wear, dust, and edge chips from a set of emitter presets.
* Improved viewport responsiveness on 4K and ultrawide displays by moving layer stack evaluation to a background thread.
* Fixed UV tile painting on meshes exported from Blender and Maya when the UDIM offset exceeded 1001.
* Added import and export for MaterialX (.mtlx) files alongside the existing Adobe Standard Material and USD export paths.
* Removed the legacy 2019 shelf filter and the deprecated Baked Lighting shader from the shader picker.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-18 | Particle brush presets, MaterialX export, viewport threading fixes |
| 2026.2 | 2026-01-27 | Particle brush system, UDIM tile paint fix, 4K viewport work |
| 2026.1.2 | 2025-11-14 | Baker speed up, Smart Mask crash fix, USD export options |
| 2026.1.1 | 2025-10-22 | Layer stack undo fix, shelf search, Windows 11 24H2 support |
| 2026.1 | 2025-10-08 | New baker engine, revised shelf layout, color management update |

## Core features

* Layered PBR painting on live 3D meshes with nondestructive mask, fill, and brush layers.
* Particle brush system for emitting surface wear, dust, and chipped paint along edges and cavities.
* Baker panel producing ambient occlusion, curvature, thickness, and position maps from high poly sources.
* Procedural materials and generators driven by Smart Masks, plus per-channel blend modes.
* UDIM workflow with multi tile painting and offset handling across 1001 and higher tiles.
* Export to PBR texture sets, USD, glTF, and MaterialX with per preset channel packing.
* Interactive Iray rendering for previewing layered materials under studio lighting.
* Python scripting API and plugin hooks for shelf tools and batch baking.

## Migration from previous versions

Version 2026 reads project files saved in 2025 and earlier and converts them on first open, but the conversion is one way, so keep the original files until the new project is verified. The legacy Baked Lighting shader and the 2019 shelf filter are gone, and any layer using them falls back to the default material until you reassign a shader. Default shelf locations moved, so custom shelves and smart materials need to be re-added from the new Shelves folder.

Before upgrading on Windows, export your custom shelf content to its own folder from the Shelves panel, and copy the whole `Documents\Adobe\Adobe Substance 3D Painter` directory to a backup location, including the `shelf` and `assets` subfolders. Run the 2026 installer over the existing install, then open each project and re-link any shelf that did not carry over. Projects saved in 2026 cannot be opened again in 2025 or earlier.

## FAQ

### Does the particle brush system work in 2D view?
No. Particle brushes emit from a 3D position on the mesh, so they are only available in the 3D and UV tile views.

### Can I keep my 2025 shelf presets?
Yes, provided you exported them first. Copy the exported folders into the new shelf directory or re-import them from the Shelves panel after upgrading.

### Which texture export formats include MaterialX?
The .mtlx option appears in the export presets under the MaterialX group, next to USD and glTF. UV tile rules apply the same way.

### Are the baked maps from older projects still valid?
Yes. Existing map files load as they were written, although re-baking with the 2026 baker produces different (sharper) curvature and sky occlusion results.

## Notes
​
Substance 3D Painter is a product of Adobe Inc. and its subsidiaries. Feature names, shelf content, and file formats belong to their respective owners. Availability and behavior can differ by license plan and Windows build.

<!-- m:bbf31c170b -->

