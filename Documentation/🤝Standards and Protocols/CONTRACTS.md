# Contracts: DATATYPE.KiCad

Paths are relative to this repository.

## Netlist block, `kicad_netlist`

| Field | Content | Kept by |
|---|---|---|
| `components[]` | `ref`, `value`, `footprint`, `lib`, `part`, optional `bimId` | `js/kicadHost.js:5` |
| `nets[]` | `name`, `nodes[]` of `ref` and `pin` | `js/kicadHost.js:6` |

## File formats

| File | Direction | Contract | Kept by |
|---|---|---|---|
| `schematic-export.net` | write | KiCad netlist s-expression `(export (version D) ...)` | `js/kicad.js:9` |
| `kicad_netlist.json` | read, write | the block, schema tag `apk.kicad/1` | `js/netlistIfc.js:42` |
| `kicad_netlist.ifc` | read, write | IFC4X3_ADD2 (ISO 16739-1:2024): components typed by BIM parts, pins as ports, a net as a circuit | `js/netlistIfc.js:41` |
| `.kicad_sym`, `.kicad_symdir` | read, write | KiCad symbol libraries; targets `kicad9` (default) and `kicad10` | `js/kicadSexp.js:10` |

The `.ifc` text carries the fixed time stamp of 1970, so the same netlist gives the same bytes (`js/netlistIfc.js:43`). `parseKiCadNetlist` exists for the tests only (`js/kicad.js:45`).

## HTTP and shared libraries

| Item | Contract | Kept by |
|---|---|---|
| `GET /api/bim/parts/<maker>/<model>.ifc` | the IFC type of a part; base `APK_BIM_API` or `/api/bim` | `js/netlistIfc.js:170` |
| BIM picker | `apk.bim.library@1`, loaded from `/APK%3AOS/system/bim/library/picker.js`, else apk.audio | `js/bimLibrary.js:21` |
| Drag and drop type | `application/x-apk-bim` | `js/bimLibrary.js:26` |

## Host protocol

The CAD opens this page in a frame or a window. The page then talks to the CAD over `cad.like.audio/host@1` through the shared APKSoftapp client (`vendor/apk-softapp`). The CAD publishes that protocol. This repository does not restate it.

| Item | Value | Kept by |
|---|---|---|
| Editor name | see table below | `js/kicadHost.js:8` |
| Block type | see table below | `js/kicadHost.js:9` |
| Connection | `APKSoftapp.connectHost` | `js/kicadHost.js:53` |

## `describe()` (the `?` panel)

The page declares its inputs, outputs, controls and problem codes (`js/kicadApp.js:50`). The problem codes are (`js/kicadApp.js:75`). Each code comes from the shared catalogue `contracts/problems/problems.json`.


| Name | Value |
|---|---|
| Editor | `KiCad Netlist Translator` |
| Block type | `kicad_netlist` |

## Tests and outside standards

- `npm test` runs `node --test` over `tests/` (`package.json:7`).
- KiCad Library Convention rules drive the symbol check (`js/klcRules.js:5`).
- The symbol grid is 2.54 mm, per KLC S4.1 (`js/kicadSexp.js:16`).
