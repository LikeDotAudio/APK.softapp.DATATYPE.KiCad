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

The page declares its name, inputs, outputs, controls and problem codes (`js/kicadApp.js:50`). The problem codes are `bad_input`, `save_failed`, `sdk_missing`, `file_unreadable` and `fetch_failed` (`js/kicadApp.js:75`), from the shared catalogue `contracts/problems/problems.json`.

| Name | Value |
|---|---|
| Editor | `KiCad Netlist Translator` (`js/kicadHost.js:8`) |
| Block type | `kicad_netlist` (`js/kicadHost.js:9`) |

## Page behaviour and downloads

| Item | Contract | Kept by |
|---|---|---|
| `request` answer | `{block, meta: {filename: "kicad_netlist", title: "KiCad netlist (<n> parts)"}}` | `js/kicadHost.js` |
| Block without `components` or `nets` | loads that list empty, problem `bad_input` | `js/kicadApp.js` |
| Netlist text | `(design (source "APK.audio") (date ...) (tool "APK KiCad Netlist Exporter v1.0"))`; empty `value` takes the ref, empty `footprint` `Connector:XLR_3Pin`, empty `lib` `Audio`, empty `part` the value | `js/kicad.js:9` |
| Symbol downloads | `<library>.kicad_sym`; upstream layout `<Library>.kicad_symdir/<Name>.kicad_sym` (folder picker id `kicad-symbols`), else files named with `__` for `/` | `js/libraryPanel.js` |

## Symbol library fields and module exports

| Item | Contract | Kept by |
|---|---|---|
| `APK_PartId`, `APK_IfcType`, `APK_Manufacturer`, `APK_Model`, `APK_Category`, `APK_Class`, `APK_Stage`, `APK_Ports` | hidden symbol fields that tie a symbol to its BIM part; `APK_Ports` is JSON `[{n, group, side, domain, connector, block}]`; dropped with `{upstream: true}` | `js/kicadLibrary.js:28`, `js/kicadSymbol.js:183` |
| KiCad version constants | symbol file version `20251024`; `DEFAULT_TARGET` `kicad9`; `GENERATOR` `apk_audio`; text 1.27 mm, body line 0.254 mm, pin name offset 0.508 mm | `js/kicadSexp.js:7` |
| `js/kicadLibrary.js` | the one import door: `readSymbolLib`, `resolveExtends`, `writeSymbolLib`, `writeSymdir`, `symLibTableRow`, `safeName`, `symbolFromPart`, `partFromSymbol`, `partFromIfc`, `klcCheck`, `parseFootprintId`, `footprintFilterMatches`, `symbolSvg`, `writeSchematic`, `projectSymLibTable`, `zipFiles`, `stableUuid` | `js/kicadLibrary.js:39` |
| `klcCheck(sym)` | `[{rule, level: error/warning/info, message, pin?}]`; rules that need a footprint library or a datasheet are not judged | `js/kicadKlc.js:19` |
| `writeSchematic(...)` | `.kicad_sch` text (version `20250114`), UUIDs a function of their key; returns `{text, placed, labelled, wired, skipped}` | `js/kicadSchematic.js:55` |
| `projectSymLibTable`, `zipFiles` | `sym-lib-table` version 7 with `${KIPRJMOD}/<lib>.kicad_sym`; a stored (not compressed) `.zip` | `js/kicadSchematic.js` |

## BIM picker contract

| Item | Contract | Kept by |
|---|---|---|
| `window.APKLibrary.pick({filter, multiple, title})` | resolves `[{bim, ref}]`; `AbortError` / code `cancelled` gives `[]` | `js/bimLibrary.js` |
| Element fields from a pick | `bimId`, `bimRef` `{part, url, rev, globalId?}` | `js/bimLibrary.js` |
| Shortcut | Ctrl or Cmd + Shift + L | `js/bimLibrary.js` |
| `setPickerUrls(urls)` | a host names its own picker copies | `js/bimLibrary.js` |
| `GET /api/bim/parts/<maker>/<model>` | JSON part, used when the IFC type carries no ports | `js/libraryPanel.js` |

## IFC netlist

| Item | Contract | Kept by |
|---|---|---|
| Property sets | `APK_KiCadNetlist` {Schema, NetlistId, BlockType} on the project; `APK_KiCadComponent` {Value, Footprint, Library, Symbol, BimPart, Listed}; `APK_KiCadPin` {ElectricalType}; `APK_KiCadNet` {Code} | `js/netlistIfc.js:10` |
| A net | `IfcDistributionCircuit`, its pins' ports assigned by `IfcRelAssignsToGroup`, aggregated in the system `Netlist`; no `IfcRelConnectsPorts` | `js/netlistIfc.js:22` |
| A component with no BIM part | `IfcElectricAppliance` `USERDEFINED` | `js/netlistIfc.js:12` |
| Exports | `netlistFromModel`, `modelFromNetlist`, `netlistFromBlock`, `blockFromNetlist`, `flowOf`, `netSystemOf`, `bimApi`, `partIfcUrl`, `fetchPartTypes`, `partTypeEntity`, `netlistToIfc`, `ifcToNetlist` | `js/netlistIfc.js:57` |
| Errors | `ifcToNetlist` throws when the file has no `IfcProject` | `js/netlistIfc.js:443` |
| `scripts/validate-ifc.py netlist.ifc [...]` | test-time IfcOpenShell check, one JSON object per file, exit 1 on a finding | `scripts/validate-ifc.py` |
| `node scripts/vendor-ifc.mjs [--check]` | rebuilds `vendor/apk-contracts/apk-ifc.js` | `scripts/vendor-ifc.mjs:37` |

## Tests and outside standards

- `npm test` runs `node --test` over `tests/` (`package.json:7`).
- KiCad Library Convention rules drive the symbol check (`js/klcRules.js:5`).
- The symbol grid is 2.54 mm, per KLC S4.1 (`js/kicadSexp.js:16`).

## Audit coverage

Audit of 2026-12-24.

Read in full: `js/kicadHost.js`, `js/kicad.js`, `js/kicadApp.js`, `js/bimLibrary.js`, `js/kicadLibrary.js`, `js/libraryPanel.js`, `js/kicadSchematic.js`, `js/kicadSymbolIo.js`, `js/klcRules.js`, `package.json`, `display.json`.

Read in part: `js/netlistIfc.js` (the header and lines to `netlistFromBlock`, then the exported names and property set lines; the writer and reader bodies were not read), `js/kicadSymbol.js` (first 60 lines, then export and `APK_` lines), `js/kicadKlc.js` (first 60 lines and the rule calls), `js/kicadSexp.js` (export lines), `js/kicadSvg.js` (export line), `index.html` (script, link and button lines), `scripts/validate-ifc.py` (header and first functions), `scripts/vendor-ifc.mjs` (identical to the NetBox copy, read there).

Not read: `tests/` (test files and fixtures; `host-world.cjs` is identical to a copy read elsewhere), `README.md`, `vendor/`.
