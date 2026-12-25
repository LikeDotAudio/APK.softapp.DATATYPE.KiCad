# Operator manual: KiCad Netlist Translator

## Purpose

The page edits a schematic netlist. A netlist is a list of parts and the nets that join their pins. The page writes the netlist as a KiCad `.net` file. It also builds KiCad symbol libraries from parts of the BIM library.

![The KiCad netlist page with its sample netlist](../📸Shots/kicad-page.png)

Figure 1. The page with its labelled sample: the toolbar, the netlist text and the symbol library panel.

## Before you start

- You need a web browser and a server that serves the Softapps folder.
- The page needs `vendor/apk-softapp` and `vendor/apk-table`.
- The BIM part functions need the BIM library on the same host.

## Start the page

1. Open the tile **KiCad Netlist Importer & Exporter** in APK.audio.
2. Or open `index.html` from a web server.
3. Read the sample netlist. The page shows it until a block or a file arrives.

## Edit and export a netlist

1. Press **➕ Component** to add a part.
2. Change a cell in the Components table. See the limits below.
3. Read the netlist text on the right.
4. Press **Download .net File**.
5. Import `schematic-export.net` into the PCB editor of KiCad.

## Open and save

1. Press **📂 Open** to load a `.json` netlist block or its `.ifc` twin.
2. Press **💾 Save Model** to write `kicad_netlist.json` and `kicad_netlist.ifc`.
3. Press **💾 Save & Return** to send the netlist back to the CAD. Without a CAD, the page downloads the `.json` file.

## Work with symbols

1. Press **📚 From BIM part** to pick a part and build its symbol. The shortcut is Ctrl+Shift+L.
2. Press **📂 .kicad_sym** or **📁 Library folder** to read KiCad symbol libraries.
3. Select a symbol row. The page draws the symbol and lists its KLC findings.
4. Press **➕ Place in netlist** to add it as a component.
5. Press **💾 .kicad_sym** to save one file for each library.
6. Press **⬆ For kicad-symbols** to write the upstream folder layout.

CAUTION: The upstream layout removes the `APK_` fields. Keep the first file if you need the link to the BIM part.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The tables do not show. | A shared stylesheet hides the containers that have the class `apk-table-host`. | Use the text output, or open the data in the CAD. |
| A card says the netlist is empty. | There is no component to write. | Add a component. |
| The tag says shared code missing. | `vendor/apk-softapp` did not load. | Reload with Ctrl+Shift+R. |
| Save Model gives no part types. | The BIM library did not answer. | Check the BIM library. |

## Limits

- The page cannot import a `.net` file. It reads `.json`, `.ifc` and symbol files.
- The export writes default text for empty fields. The default footprint is `Connector:XLR_3Pin` and the default library is `Audio`. Fill each field before you export.
- You cannot edit the net list in the page.
- The symbol check reads the KLC rules that the page carries. It is not the KiCad checker.
