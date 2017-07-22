# SVG-Import
... is a plugin for the CAD/CAM software _CamBam_.
It's a new file handler for SVG files. (Drag/drop or File/Open).

Setup: drop the DLL-File into the plugin folder & restart app.

Supported features:
- rect, circle, line
- path (simple line vertices only)
- transformations (scale, translate, viewbox, cascaded)
- units (metric only): mm, cm, dm, m
- groups (are mapped to CamBam layers)
- tag-id (are mapped to CamBam object notes)

The projecet:
- C# source code
- IDE MonoDevelop v5.10