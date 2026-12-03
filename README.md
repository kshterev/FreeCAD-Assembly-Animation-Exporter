# Assembly Animation Exporter for FreeCAD

**Version 1.2 — initial public release**

Export a FreeCAD assembly to a single interactive HTML file with animated assembly and disassembly, section views, and individual component colors. Recipients can inspect the result in a modern browser without FreeCAD, Internet access, or WebGL. The viewer uses CPU-based Canvas 2D rendering.

[**Open live 3D demo →**](https://kshterev.github.io/FreeCAD-Assembly-Animation-Exporter/examples/Reference_viewer.html)

Explore the interactive assembly directly in your browser. No download or FreeCAD installation is required.

## Quick downloads

| Download | Description |
| --- | --- |
| [**FreeCAD macro (v1.2)**](https://raw.githubusercontent.com/kshterev/FreeCAD-Assembly-Animation-Exporter/v1.2/AssemblyAnimationExporter.FCMacro) | Single self-contained macro; save as `AssemblyAnimationExporter.FCMacro` in your FreeCAD macro directory. |
| [**Offline interactive example (ZIP)**](https://raw.githubusercontent.com/kshterev/FreeCAD-Assembly-Animation-Exporter/main/examples/Reference_viewer.zip) | Extract `Reference_viewer.html` and open it locally in a browser. |
| [**Complete source and tests (ZIP)**](https://github.com/kshterev/FreeCAD-Assembly-Animation-Exporter/archive/refs/tags/v1.2.zip) | Versioned archive containing documentation, examples and validation files. |
| [Release notes](https://github.com/kshterev/FreeCAD-Assembly-Animation-Exporter/releases/latest) | Latest published release. |

## Interactive demonstration

[![Assembly and disassembly animation of the seven-component test fixture](docs/images/assembly-animation.gif)](https://kshterev.github.io/FreeCAD-Assembly-Animation-Exporter/examples/Reference_viewer.html)

*Animated disassembly and reassembly of the synthetic validation fixture, captured from the exported HTML viewer. Click the animation to open the live interactive demo.*

| Assembled | Exploded view | Section view |
| --- | --- | --- |
| ![Assembled test fixture](docs/images/assembled.png) | ![Disassembled test fixture](docs/images/exploded.png) | ![Section through the test fixture](docs/images/section.png) |

## Features

- User-defined straight-line translations in global CAD coordinates (mm).
- Sequential and simultaneous component movements; assembly reverses disassembly.
- Playback, pause, step controls, timeline, rotation, pan, zoom and component focus.
- XY, XZ and YZ clipping planes with adjustable position, retained side, optional filled cut surfaces and per-component scope.
- Per-component export colors; original CAD face colors can be retained. Visibility, opacity and colors can also be adjusted interactively in the browser.
- JSON settings for repeated exports of assemblies with unchanged component IDs.
- Optional sampled BREP solid intersection check inside FreeCAD.
- Self-contained HTML: no external scripts, CDNs or browser plug-ins.

## Try the viewer

[**Open the live interactive demonstration**](https://kshterev.github.io/FreeCAD-Assembly-Animation-Exporter/examples/Reference_viewer.html) in Firefox, Chrome, Edge or another modern browser. No download or FreeCAD installation is required.

**For offline viewing:** [Download the interactive demonstration (ZIP)](https://raw.githubusercontent.com/kshterev/FreeCAD-Assembly-Animation-Exporter/main/examples/Reference_viewer.zip). Extract `Reference_viewer.html` and open the extracted file in your browser. Once extracted, no Internet connection is required.

The synthetic seven-component fixture includes a housing, cover, internal insert and four fasteners.

## Installation and use

The exporter is a single FreeCAD macro. FreeCAD 1.1.2 with A2plus is the initial tested GUI environment. Individual selected solid objects can also be exported. Compatibility with other versions, assembly workbenches and complex hierarchies is not established.

1. Download `AssemblyAnimationExporter.FCMacro` (Raw/download on GitHub).
2. In FreeCAD, open **Macro > Macros** and locate the user macro directory. Copy the file there.
3. Open an assembly. With A2plus, clear the selection to export all visible A2plus components, or select individual visible A2plus parts. For a document without A2plus parts, select the individual visible solid objects to export.
4. Run the macro via **Macro > Macros > Execute**.
5. Set the **disassembly** order and signed final translations (Delta X/Y/Z in mm). Order 0 means stationary and requires zero displacement. Orders must be consecutive; equal positive orders move simultaneously. Assembly is the reverse of disassembly. The A2plus fixed column is informational.
6. Choose individual **Export color** values or retain the original CAD face colors using **CAD**. Optionally save the settings to JSON.
7. Optionally enable **Check solid intersections** and set the number of samples per stage (default 41; range 2–1001).
8. Click **Export & open HTML**, save the generated file, and open it in a browser.

The macro uses the native FreeCAD WebGL exporter to extract the surface mesh. The final HTML does not use WebGL. The original CAD geometry, placements and colors are not changed. The native exporter must be available in the FreeCAD installation; the macro tries the BIM `importers.importWebGL` location and the older `importWebGL` location.

## Collision checking: scope and limitations

This is a visualization and preliminary path-checking tool, not a certified assembly-planning or continuous collision-detection tool. The optional check compares translated copies of valid BREP solids in sampled configurations. A pair is flagged if its common volume is greater than `max(1e-18 mm^3, 1e-10 * min(V1, V2))`. Export stops if a sampled overlap above the threshold is detected.

- Short-lived collisions between sample locations may be missed even with many samples. For a single movement of length L and N samples, the spatial spacing is L/(N-1).
- Numerical tolerances in the geometry kernel and the relative volume cutoff can hide small overlaps.
- Contact without positive-volume overlap is not considered a collision. Clearances, tooling access, manufacturing tolerances and practical assembly feasibility are not verified.
- Paths are specified manually; rotations, screw motions, curved paths and automatic path planning are not implemented.
- Sections are computed on the exported triangle mesh; their accuracy depends on mesh precision. Filled sections assume closed meshes. Transparency is approximate beyond eight depth layers per pixel. CPU rendering may be slow for large assemblies.
- The HTML contains extractable surface geometry, not the original parametric model. Do not treat the export as a confidentiality or DRM mechanism.

## Validation and feedback

See [tests/README.md](tests/README.md) for reproducible tests, the synthetic fixture and the detailed known limitations. The user confirmed the macro in FreeCAD 1.1.2 with A2plus, including the version 1.2 color feature, and confirmed rejection of the intentional collision test T05 in FreeCAD. Earlier viewer versions worked on Linux and Windows; the complete version 1.2 cross-platform matrix remains open. Independent geometry tests were run using CadQuery/OpenCASCADE, not the native FreeCAD GUI. Large-assembly performance and other assembly workbenches remain unverified.

Please use GitHub Issues to report problems or suggest features. Include the FreeCAD version, workbench, OS, browser, reproduction steps and, when possible, a minimal non-confidential CAD example and JSON configuration. For collision reports include the sample count and observed overlap message.

## License

[MIT License](LICENSE).
