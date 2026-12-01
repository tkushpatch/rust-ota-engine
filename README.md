# `rust-ota-engine` — Native AOT Binary Diff & Boot Updater

**Documentation:** [https://docs.tkushpatch.app](https://docs.tkushpatch.app) · **Flutter Package:** [`pub.dev/packages/tk_ota_push`](https://pub.dev/packages/tk_ota_push) · **Issues:** [github.com/tkushpatch/tkushpatch/issues](https://github.com/tkushpatch/tkushpatch/issues)

---

## Overview

`rust-ota-engine` comprises two native components written in Rust:

1. **`shorebird-patch` (Server / Build Diff Compiler):** Computes compact compressed binary patches between a Store baseline Dart AOT snapshot (`libapp.so` / `App.framework`) and an updated build.
2. **Embedded Mobile Updater (`libupdater`):** Runs inside the host Flutter Android/iOS application to check for eligible patches, resume interrupted downloads (`HTTP Range` / `206 Partial Content`), verify RSA-2048 signatures, and atomically switch snapshots on next launch.

---

## Safety Architecture

```mermaid
sequenceDiagram
    participant App as Flutter Host App
    participant Rust as Embedded Rust Updater
    participant Edge as TkushPatch CDN / API

    App->>Rust: Boot & read embedded shorebird.yaml
    Rust->>Edge: POST /api/v1/patches/check (arch, release, client_id)
    Edge-->>Rust: Patch metadata + signed hash + CDN URL
    Rust->>Edge: GET artifact (Range resume supported)
    Rust->>Rust: Verify SHA-256 & RSA-2048 signature
    Rust->>App: Stage verified snapshot for next cold start
    Note over App,Rust: Automatic fallback to baseline snapshot if boot fails
```

- **App Store & Google Play Compliant:** Interprets/patches only Dart logic within policy boundaries while blocking any unauthorized native ABI/DEX/Mach-O modification at publish time.
- **Resilient Networking:** Synchronous minimal-footprint Rust HTTP stack (`rustls`) with `Range` download resumption for unstable mobile networks (3G/4G).
- **Zero-Brick Boot Guard:** Tracks launch success state in `state.json` and automatically falls back to the clean Store baseline if a patched snapshot fails during initialization.
