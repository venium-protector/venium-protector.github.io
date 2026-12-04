<div align="center">
  <img src="./assets/venium-mark.png" alt="Venium" width="136" />
  <h1>Venium</h1>
  <p><strong>Native Windows PE Protector · Morph Obfuscator · V-Core Virtualizer · Obsidian Shield</strong></p>
  <p>
    <a href="https://venium2026.github.io"><img src="https://img.shields.io/badge/Website-venium2026.github.io-111111?style=flat-square" alt="Website" /></a>
    <a href="https://github.com/Venium2026/venium-sdk"><img src="https://img.shields.io/badge/SDK-C%20%7C%20C%2B%2B%20%7C%20Rust-0f766e?style=flat-square" alt="SDK" /></a>
    <img src="https://img.shields.io/badge/Targets-Windows%20PE%20x86%20%2F%20x64-1f2937?style=flat-square" alt="Targets" />
    <img src="https://img.shields.io/badge/Config-.configvnm%20v1-3730a3?style=flat-square" alt="Config" />
  </p>
</div>

---

## What is Venium?

**Venium** protects native Windows x86 and x64 executables and DLLs (`.exe`, `.dll`) by combining **instruction mutation**, **custom bytecode virtualization**, **authenticated string & payload encryption**, and **runtime integrity verification** into a clean, self-contained **Single-EXE** output with zero external runtime DLLs.

Visit the official documentation site at **[venium2026.github.io](https://venium2026.github.io)**.

---

## Core Protection Architecture

### 1. Protection Modes
- **Morph (`morph`)** — Mutates x86/x64 instruction sequences, injects opaque predicates, and reshapes control flow while preserving native execution speed.
- **V-Core (`vcore`)** — Translates selected functions into per-build randomized virtual machine bytecode executed by an embedded V-Core interpreter.
- **Obsidian (`obsidian`)** — Layered maximum protection combining Morph + V-Core + CodeVault encryption and dispatch integrity checks.

### 2. Binary & Runtime Hardening
- **Pure Single-EXE Output** — No sidecar runtime DLLs required; protected binaries remain self-contained.
- **Strict Section Hygiene** — Zero `RWX` sections, stripped debug directories (`DebugDir = 0`), and randomized per-build section names (`.random`).
- **Import & Resource Shielding** — Obfuscates import resolution and protects embedded resources.
- **Authenticated String Vault** — Encrypts selected user and runtime strings with on-demand scoped reveal and automatic memory zeroization.
- **Debugger & Integrity Watchdogs** — Multi-layer user/kernel debugger checks, memory integrity verification, and file integrity checks.

---

## Official SDKs (`C / C++` & `Rust`)

Full public headers and the zero-dependency Rust crate are published in **[Venium2026/venium-sdk](https://github.com/Venium2026/venium-sdk)**.

### C / C++ Example
```cpp
#include "venium.h"

int verify_token(const char *input) {
    VN_BEGIN_OBSIDIAN("verify_token");
    const char *expected = vn_str_reveal_a("VENIUM_SECRET_KEY");
    int ok = (strcmp(input, expected) == 0);
    vn_str_free(expected);
    VN_END();
    return ok;
}
```

### Rust Example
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

---

## Project Configuration (`.configvnm`)

Venium uses a clean, Git-friendly JSON configuration schema (`venium.config/v1`):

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
    "vm_flags": 0,
    "vm_count": 3,
    "build_tag": ""
  },
  "targets": [
    {
      "symbol": "verify_token",
      "address": "0x1400012A0",
      "mode": "obsidian",
      "enabled": true,
      "flags": 0
    }
  ]
}
```

### CLI Automation
```powershell
venium-cli.exe MyApp.exe.configvnm
```

---

## Security & Updates

- Update metadata: [`version.json`](./version.json)
- Release history: [`CHANGELOG.md`](./CHANGELOG.md)
- Security policy: [`SECURITY.md`](./SECURITY.md)
