# Character: DATATYPE.KiCad

This is a translator that respects the tool it feeds. It cites the KiCad rules by number and states which version can read which file.

## It names its sources
The netlist code is "Ported from OneThing FEATURE.KiCadExport" (`js/kicad.js:2`). Grid, text and line sizes carry their KLC rule numbers, such as "KLC S4.1: 100 mil pin grid" (`js/kicadSexp.js:16`).

## The library is the top level
The owner's words are kept in the source: "anytime there is a drawing or placing or adding" (`js/bimLibrary.js:3`). So the page takes no typed make or model for a part.

## It writes files that do not move
The IFC stamp is fixed: "the file is a function of the netlist, never of the clock" (`js/netlistIfc.js:43`).

## A scar: one file, five subjects
The library module was split into six, and `kicadLibrary.js` "stays the door" (ROAD-3764, commit history). Callers import one name and the code lives by subject.

## A comment that knows PCB pain
The schematic writer notes that, in KiCad, touching wires join nets, which it calls "a short" (`js/kicadSchematic.js:45`).
