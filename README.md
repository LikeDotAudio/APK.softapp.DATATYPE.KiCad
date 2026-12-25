# DATATYPE.KiCad — KiCad Netlist Importer & Exporter

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

KiCad Netlist Translator: edits a schematic netlist and writes it as a KiCad Eeschema `.net` file. It opens its own `.json` and `.ifc` models and KiCad symbol libraries. It does not import a `.net` file.

| | |
|---|---|
| **Opens** | the OS shell (Pipeline → Translators & Formats), or `index.html` standalone |
| **Build** | none — plain web files; `npm test` |
| **Ships** | baked into WEB.Frontend-Assets (`up-stack.sh WEB.Frontend-Assets`), served at `:8080/Softapps/DATATYPE/DATATYPE.KiCad/` |

## Manual, contracts and character

- [Operator manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)
- [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
- [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 3/3 since 2026-11-12 00:27 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
