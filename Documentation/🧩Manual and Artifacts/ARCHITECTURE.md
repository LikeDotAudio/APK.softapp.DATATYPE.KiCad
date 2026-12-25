# Architecture: DATATYPE.KiCad

A static page with no build step. `index.html` loads `js/kicadApp.js` and the shared clients in `vendor/`.

| Part | File | Role |
|---|---|---|
| page wiring | `js/kicadApp.js` | tables, buttons, `describe()`, save and open |
| netlist text | `js/kicad.js` | write and parse the KiCad netlist |
| CAD block | `js/kicadHost.js` | block in and out over `host@1` |
| IFC twin | `js/netlistIfc.js` | netlist to IFC4X3_ADD2 and back |
| library door | `js/kicadLibrary.js` | re-exports the symbol modules |
| symbol work | `js/kicadSexp.js`, `kicadSymbol.js`, `kicadSymbolIo.js`, `kicadSchematic.js`, `kicadKlc.js`, `klcRules.js`, `kicadSvg.js` | s-expression, part to symbol, library files, schematic, KLC check, drawing |
| panel | `js/libraryPanel.js` | the symbol library panel |
| picker | `js/bimLibrary.js` | calls the BIM library picker |

## Data flow

```text
CAD block or .json/.ifc ─▶ state {components, nets} ─▶ .net text (live)
                                  │                     Save Model ─▶ .json + .ifc
BIM picker / symbol files ─▶ symbol library ─▶ Place in netlist ─▶ state
```

## Tests

`tests/` holds the netlist, library, host and IFC tests. `scripts/validate-ifc.py` checks an `.ifc` with IfcOpenShell.
