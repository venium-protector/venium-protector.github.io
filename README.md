<div align="center">
  <img src="./assets/venium-mark.png" alt="Venium" width="144" />
  <h1>Venium</h1>
  <p><strong>Native Windows PE Protector · Morph Obfuscator · V-Core Virtualizer · Obsidian Shield</strong></p>
  <p>
    <a href="https://venium-protector.github.io"><img src="https://img.shields.io/badge/Docs-venium--protector.github.io-111111?style=flat-square" alt="Website" /></a>
    <a href="https://github.com/venium-protector/venium-sdk"><img src="https://img.shields.io/badge/SDK-C%20%7C%20C%2B%2B%20%7C%20Rust-0f766e?style=flat-square" alt="SDK" /></a>
    <a href="https://discord.gg/WHunyqKTQk"><img src="https://img.shields.io/badge/Discord-Join%20Updates-5865F2?style=flat-square" alt="Discord" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%20x86%20%7C%20x64-1f2937?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/Output-Single--EXE%20%7C%200%20RWX-3730a3?style=flat-square" alt="Single-EXE" />
    <img src="https://img.shields.io/badge/Version-v1.1.0-065f46?style=flat-square" alt="Version" />
  </p>
</div>

---

## Documentation & Updates

Official website & interactive documentation: **[https://venium-protector.github.io](https://venium-protector.github.io)** · Official Discord (Announcements & Update Log): **[https://discord.gg/WHunyqKTQk](https://discord.gg/WHunyqKTQk)**

---

## What is Venium?

**Venium** is a native binary protection platform for Windows PE executables and libraries. It combines **instruction mutation (`Morph`)**, **per-build randomized bytecode virtualization (`V-Core`)**, **multi-layer CodeVault shielding (`Obsidian`)**, **authenticated string encryption**, and **runtime anti-tamper / anti-emulation watchdogs** into a clean, self-contained **Single-EXE** binary with zero external runtime DLLs.

---

## Supported Formats & Capabilities

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Target / Feature</th>
      <th align="center">x86 (32-bit)</th>
      <th align="center">x64 (64-bit)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>PE Binaries</strong></td>
      <td>Windows Executable (<code>.exe</code>) &amp; Dynamic Library (<code>.dll</code>)</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>Kernel Mode</strong></td>
      <td>Windows Kernel Driver (<code>.sys</code>)</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>Protection Modes</strong></td>
      <td>Morph · V-Core · Obsidian (Morph + V-Core + CodeVault)</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>PE Hygiene</strong></td>
      <td>Pure Single-EXE · 0 RWX Sections · 0 DebugDir · <code>.random</code> Sections</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>Runtime Hardening</strong></td>
      <td>Anti-Debug · Anti-Emulator · Memory &amp; File Integrity · Import Shield</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>Official SDKs</strong></td>
      <td>C / C++ SDK (Static &amp; Dynamic) + Zero-Dep Rust Crate (<code>venium-sdk</code>)</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
    <tr>
      <td><strong>Project Config</strong></td>
      <td>Declarative JSON <code>.configvnm</code> (<code>venium.config/v1</code>) + Native GUI &amp; CLI</td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
      <td align="center"><img src="https://img.shields.io/badge/Supported-brightgreen?style=flat-square" /></td>
    </tr>
  </tbody>
</table>

---

## Decompiler Preview

<p align="center"><strong>Before (Native x64 C Pseudocode)</strong></p>
<p align="center"><img src="./assets/previews/decompiler-before.png" alt="Decompiler Before" width="760" /></p>

<p align="center"><strong>After (Obsidian Virtualization — Decompiler Defeated)</strong></p>
<p align="center"><img src="./assets/previews/decompiler-after.png" alt="Decompiler After Obsidian" width="760" /></p>

---

## Obsidian Virtualization Preview

Original function instructions are lifted into per-build randomized V-Core bytecode and replaced with a thin entry thunk jumping into a randomized section (e.g. `.nqcAF`) guarded by anti-disassembly traps.

<p align="center"><strong>Before</strong></p>
<p align="center"><img src="./assets/previews/obsidian-before.png" alt="Obsidian Graph Before" width="820" /></p>

<p align="center"><strong>After (Function Body Erased -> V-Core Thunk)</strong></p>
<p align="center"><img src="./assets/previews/obsidian-after.png" alt="Obsidian Graph After" width="680" /></p>

<p align="center"><strong>V-Core Entry Inside Randomized Section (<code>.nqcAF</code>)</strong></p>
<p align="center"><img src="./assets/previews/obsidian-vcore-entry.png" alt="Obsidian V-Core Entry" width="880" /></p>

---

## Morph Obfuscation Preview

Mutates instruction streams, inserts dead-register noise, and splits basic blocks while maintaining near-native execution performance.

<p align="center"><strong>Before</strong></p>
<p align="center"><img src="./assets/previews/morph-before.png" alt="Morph Before" width="820" /></p>

<p align="center"><strong>After (Morph)</strong></p>
<p align="center"><img src="./assets/previews/morph-after.png" alt="Morph After" width="820" /></p>

---

## PE Section Randomization Preview

Every protected PE strips all debug directories, removes standard `.text`/`.rdata`/`.data` names using per-build randomized section names (`.random`), and enforces strict `W^X` (`0` RWX sections).

<p align="center"><strong>Before (Standard MSVC PE)</strong></p>
<p align="center"><img src="./assets/previews/segments-before.png" alt="Segments Before" width="880" /></p>

<p align="center"><strong>After (Venium Shielded PE — <code>.random</code>, 0 RWX)</strong></p>
<p align="center"><img src="./assets/previews/segments-after.png" alt="Segments After" width="880" /></p>

---

## Runtime Hardening

| Protection Layer | Mechanism |
| :--- | :--- |
| **CodeVault & Encrypted Payload** | Per-build authenticated encryption; original `.text` never exposed plaintext on disk |
| **Authenticated String Vault** | Selected input & runtime strings encrypted with scoped reveal (`vn_str_reveal_a/w`) and automatic wipe |
| **Anti-Emulator / Anti-VEH-Oracle** | Multi-layer environment & timing checks engineered against CPU emulators (Unicorn/QEMU) and VEH single-step oracles |
| **Memory & File Integrity** | Runtime checksum verification detecting in-memory patches and on-disk tampering |
| **Import & Resource Shielding** | Obfuscated dynamic API resolution and protected resource directories |

---

## Official SDKs (`C / C++` & `Rust`)

Public headers and the zero-dependency Rust crate are published in **[venium-protector/venium-sdk](https://github.com/venium-protector/venium-sdk)**.

### Rust (`venium-sdk`)
```rust
use venium_sdk::{vn_init_markers, vn_register_obsidian, is_shielded, verify_image};

vn_init_markers!();
vn_register_obsidian!(critical_check);

#[inline(never)]
pub extern "C" fn critical_check(x: u64) -> u64 {
    x.wrapping_mul(0x9E37_79B9_7F4A_7C15)
}

fn main() {
    assert!(is_shielded() && verify_image());
    println!("{}", critical_check(42));
}
```

### C / C++ (`venium.h`)
```cpp
#include "venium.h"
#include <cstring>

VN_PROTECTED_FN(vn::Mode::Shield, bool) verify_token(const char *input) {
    if (!VN_GUARD())
        return false;
    auto expected = VN_STR_SCOPED("VENIUM_SECRET_KEY");
    return std::strcmp(input, expected.c_str()) == 0;
}
VN_SHIELD(verify_token);
```

---

## Project Configuration (`.configvnm`) & CLI

```json
{
  "schema": "venium.config/v1",
  "target": {
    "source": "MyApp.exe",
    "output": "MyApp.vnm.exe"
  },
  "shield": {
    "flags": "0x007F1740",
    "policy_mask": 7,
    "section": ".random",
    "vm_count": 3
  },
  "targets": [
    {
      "symbol": "verify_token",
      "address": "0x1400012A0",
      "mode": "obsidian",
      "enabled": true
    }
  ]
}
```

```powershell
venium-cli.exe MyApp.exe.configvnm
```

---

## Latest Version & Updates

- **v1.1.0 (2026-12-04)** — Full Activation Gate, Ed25519-signed update verification (`version.json`), native GUI clipboard & link support, `/DEPENDENTLOADFLAG:0x800` DLL search-order hardening, and cryptographic license tier enforcement.
- **v1.0.0 (2026-12-04)** — Initial release: Morph / V-Core / Obsidian protection tiers, anti-emulation hardening, native Rust GUI with Shield Pipeline, official C/C++ & Rust SDKs, and `.configvnm` v1 format.
- Machine-readable update feed: [`version.json`](./version.json) · Full history: [`CHANGELOG.md`](./CHANGELOG.md) · Security: [`SECURITY.md`](./SECURITY.md)
