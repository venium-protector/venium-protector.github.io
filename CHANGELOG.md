# Changelog

## v1.1.0 (2026-12-04)

- **Activation & Signed Updates:** Added full offline `venium.lic` activation gate and Ed25519-signed forced-update enforcement via `version.json`.
- **Native GUI & UX:** Enabled clipboard shortcuts (`Ctrl+C/V/X/A`) and clickable update download links in `Venium.exe`, plus streamlined customer license dialog.
- **Runtime & Binary Hardening:** Enforced `/DEPENDENTLOADFLAG:0x800` DLL search-order lockout, removed static `bcrypt.dll` imports, hardened HWID generation, and added cryptographic license tier enforcement (`Personal` / `Commercial` / `Ultimate` Driver Pack).
- **Concurrency & Stability:** Added cross-process mutex and truncation tamper checks for parallel CLI packing.

## v1.0.0 (2026-12-04)

- **Protection Engine:** Morph, V-Core, and Obsidian protection modes for native Windows x86/x64 PE binaries.
- **Hardening:** Pure Single-EXE output, zero RWX sections, randomized section naming (`.random`), CodeVault, and authenticated string encryption.
- **Native GUI & CLI:** Redesigned `Venium.exe` with Shield Pipeline telemetry and styled interactive `venium-cli.exe`.
- **Configuration:** Introduced `.configvnm` (`venium.config/v1`) JSON project configuration schema.
- **SDKs:** Official zero-dependency C/C++ SDK and Rust SDK (`venium-sdk`) with `.vnmmeta` marker discovery.
