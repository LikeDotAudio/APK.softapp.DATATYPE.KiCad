# Development ideas: DATATYPE.KiCad

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## One part, every view
A BIM part gives the symbol, the IFC type and the netlist identity (`js/kicadSymbol.js:134`). The same part can come back from a symbol (`js/kicadSymbol.js:298`), so a library can round-trip.

## The netlist is also a building model
Each net is an `IfcDistributionCircuit` (ROAD-3583, `js/netlistIfc.js:3`). The header of the module explains why it is a circuit per net, not a port connection. Any IFC tool can then read the wiring.

## Two generations of KiCad
The writer targets `kicad9` by default and `kicad10` on request (`js/kicadSexp.js:14`). The comment there says that KiCad 10 reads a KiCad 9 file, but not the reverse. New targets are new entries in one table.
