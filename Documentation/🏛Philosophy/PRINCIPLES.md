# Principles: DATATYPE.KiCad

| Principle | Kept by | Where it breaks |
|---|---|---|
| **The BIM part is the root.** A component keeps `bimId`; symbols and IFC types come from the part. | `js/bimLibrary.js:3` | a row typed by hand has no part |
| **The same input gives the same bytes.** | `js/netlistIfc.js:43` | the `.net` export writes the current date (`js/kicad.js:14`) |
| **Escape before you quote.** | `js/kicad.js:5` | none |
| **Report problems by code.** | `js/kicadApp.js:75` | none |
| **Upstream files stay clean.** The kicad-symbols layout drops `APK_` fields. | `js/kicadSymbolIo.js:192` | none |
| **A netlist and its twin save together, or not at all.** | `APKSoftapp.saveModel` at `js/kicadApp.js:134` | a CAD save sends only the block |
| **Do not invent a value.** | Not kept in the `.net` export: empty fields get defaults (`js/kicad.js:22`). | this is a known gap |
