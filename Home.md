# SVG-Import
SVG-Import is a plugin for the CAD/CAM software _CamBam_.
It add a file handler for SVG files. (Drag/drop or File/Open).

Setup: drop the DLL-File into the plugin folder & restart app.

Supported features:
- rect, circle, line, path
- transformations (scale, translate, viewbox, composites)
- units (metric only): mm, cm, dm, m
- groups (~~mapped to CamBam layers~~)
- tag-id (mapped to CamBam object notes)

Limitations:
- path: arc with aspect ratio=1 only. (circle, not ellipse)
- path: bezier continuations [s,S,t,T] not (yet) supported.

The projecet:
- C# source code
- IDE MonoDevelop v5.10

Folders:
- SVG-Loader/ ... the plugin source code for DLL
- main/ ... test console program (stdout)
- data/ ... sample data