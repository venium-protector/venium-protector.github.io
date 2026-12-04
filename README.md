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

**Venium** protects native Windows x86 and x64 executables and DLLs (`.exe`, `.dll`) by combining **instruction mutation**, **custom bytecode virtualization**, **authenticated string & payload encryption**, and **runtime integrity verification** into a self-contained **Single-EXE** output with zero external runtime DLLs.

Official documentation website: **[venium2026.github.io](https://venium2026.github.io)**

---

## Visual Previews (IDA 9.3 Pro · Before & After)

All screenshots below are captured directly from **IDA 9.3 Pro + Hex-Rays 9.3** on real x64 binaries protected by Venium.

### 1. Hex-Rays 9.3 Decompiler (`F5`) — Obsidian Virtualization

<p align="center"><strong>Before</strong></p>
<p align="center"><img src="./assets/previews/ida-f5-before.png" alt="Hex-Rays Before" width="760" /></p>

<p align="center"><strong>After (Obsidian)</strong></p>
<p align="center"><img src="./assets/previews/ida-f5-after.png" alt="Hex-Rays After Obsidian" width="760" /></p>

---

### 2. Obsidian Virtualization (Graph View & Randomized V-Core Entry)

<p align="center"><strong>Before</strong></p>
<p align="center"><img src="./assets/previews/ida-obsidian-before.png" alt="Obsidian Graph Before" width="820" /></p>

<p align="center"><strong>After (Function Body Erased -> V-Core Thunk)</strong></p>
<p align="center"><img src="./assets/previews/ida-obsidian-after.png" alt="Obsidian Graph After" width="680" /></p>

<p align="center"><strong>V-Core Entry Inside Randomized Section (<code>.nqcAF</code>) + Anti-Disassembly Traps</strong></p>
<p align="center"><img src="./assets/previews/ida-obsidian-stub-after.png" alt="Obsidian V-Core Stub" width="880" /></p>

---

### 3. Morph Instruction Mutation (Control-Flow & Dead-Register Noise)

<p align="center"><strong>Before</strong></p>
<p align="center"><img src="./assets/previews/ida-morph-before.png" alt="Morph Before" width="820" /></p>

<p align="center"><strong>After (Morph)</strong></p>
<p align="center"><img src="./assets/previews/ida-morph-after.png" alt="Morph After" width="820" /></p>

---

### 4. PE Section Randomization & Strict W^X (`0 RWX`, `0 DebugDir`)

<p align="center"><strong>Before (Standard MSVC PE)</strong></p>
<p align="center"><img src="./assets/previews/ida-segments-before.png" alt="Segments Before" width="880" /></p>

<p align="center"><strong>After (Venium Shielded PE — <code>.random</code> Sections, Strictly 0 RWX)</strong></p>
<p align="center"><img src="./assets/previews/ida-segments-after.png" alt="Segments After" width="880" /></p>

---

## Official SDKs (`C / C++` & `Rust`)

Public headers and the zero-dependency Rust crate are available in **[Venium2026/venium-sdk](https://github.com/Venium2026/venium-sdk)**.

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

---

## Configuration (`.configvnm`) & CLI

```powershell
venium-cli.exe MyApp.exe.configvnm
```

- Update metadata: [`version.json`](./version.json)
- Release history: [`CHANGELOG.md`](./CHANGELOG.md)
- Security policy: [`SECURITY.md`](./SECURITY.md)
