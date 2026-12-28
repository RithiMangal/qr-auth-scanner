# WONDER QR CODE SCANNER
![Linux](https://img.shields.io/badge/platform-Linux-blue?style=for-the-badge&logo=linux)
![Rust](https://img.shields.io/badge/built_with-Rust-orange?style=for-the-badge&logo=rust)
![License](https://img.shields.io/badge/license-GPL--3.0-green?style=for-the-badge)
![AppImage](https://img.shields.io/badge/distro-AppImage-red?style=for-the-badge)

• Strategic Recommendation: Frames Lubuntu as the primary native development environment for guaranteed stability.
• Technical Breakdown: Bullet points highlighting the streamlined configuration, low resource footprint, and its ability to revive older hardware with zero lag.
• Veteran Insight: Concludes with an engaging nod to the fun of managing multiple Linux environments.

A lightning-fast, production-grade **offline QR code scanner and authenticator (TOTP/HOTP)** built in **Rust** (Edition 2024) using `egui`/`eframe`. Designed with zero reliance on cloud services or external telemetry, it provides a secure, fully local suite for real-time webcam scanning, intelligent X11 screen capture, and standards-compliant multi-factor authentication.

---

## 🚀 Architecture & Core Engineering

```
┌────────────────────────────────────────────────────────────────────────┐
│                        WONDER QR CODE SCANNER                          │
├──────────────────┬──────────────────┬──────────────────┬───────────────┤
│  V4L2 Webcam     │  X11 Screen      │  TOTP/HOTP       │  Encrypted    │
│  Capture Engine  │  Grabber         │  Engine          │  Audit Vault  │
└────────┬─────────┴────────┬─────────┴────────┬─────────┴───────┬───────┘
         │                  │                  │                 │
         └──────────────────┼──────────────────┴─────────────────┘
                            ▼
           [ Pure-Rust `rqrr` QR Decoding Core ]
                            │
         ┌──────────────────┴──────────────────┐
         ▼                                     ▼
[ Live UI Render & Code Ticker ]      [ Redacted Audit Log (0600) ]
```

### Key Engineering Highlights
- **Zero-Network Architecture**: Contains absolute zero network sockets, telemetry hooks, or analytics. Execution is strictly localized to host memory and local POSIX file descriptors.
- **High-Performance V4L2 Pipeline**: Direct, bindgen-free Linux V4L2 webcam interfacing (`v4l` crate). Optimized buffer handling with automatic fallback across MJPEG (1280×720 / 640×480) and YUYV pixel formats, achieving sub-millisecond continuous QR decode intervals.
- **Pure-Rust X11 Screen Scraper**: Direct root-window `GetImage` capture via `x11rb`, supporting intelligent region-aware QR extraction across multi-monitor X11 displays.
- **RFC-Compliant Cryptography**: Native, hand-rolled HMAC-SHA1/SHA256/SHA512 implementations conforming strictly to **RFC 4226** (HOTP) and **RFC 6238** (TOTP), paired with Google Authenticator migration protobuf parsing (`otpauth-migration://`).
- **Military-Grade Local Persistence**: Vault JSON and JSONL audit logs enforce strict POSIX security (`0700` directory permissions, `0600` file permissions) with automated secret redaction (`secret=<redacted>`, `P:<redacted>`).
- **Zero-Vulnerability Supply Chain**: Vendored dependency tree (`vendor/`, 354 crates) verified offline against a bundled RustSec advisory snapshot via `cargo audit`.

---

## 🛠️ Tech Stack

- **Language**: Rust (Edition 2024, MSRV 1.93)
- **GUI Framework**: `eframe` / `egui` 0.35 (GPU-accelerated `glow` renderer, custom custom-painted vector UI primitives and metallic glow themes)
- **QR Engine**: `rqrr` (pure-Rust matrix decoding)
- **Webcam**: `v4l` 0.14 (Video4Linux2)
- **Screen Capture**: `x11rb` 0.14 (X11 client library)
- **Crypto**: `hmac`, `sha1`, `sha2`
- **Packaging**: AppImage (Compressed SquashFS + XZ, standalone portable binary with vector icon and desktop integration)

---

## 📦 Installation & Quick Start

### Running the AppImage
```chmod +x WONDER-QR-Code-Scanner-x86_64.AppImage
./WONDER-QR-Code-Scanner-x86_64.AppImage
```

### Building Completely Offline (from Vendored Sources)
```bash
# Verify vendored crates and offline build
./scripts/build-offline.sh

# Run vulnerability audit against bundled RustSec advisory db
./scripts/audit-offline.sh

# Run test suite (35 unit tests covering crypto vectors, URI parsing, X11 convertors, and vault persistence)
./scripts/test-offline.sh
```

---

## 💻 CLI Options

```bash
WONDER-QR-CODE-SCANNER 1.0.0
Secure Offline QR Code Scanner & Authenticator

USAGE:
    qr-auth-scanner [OPTIONS]

OPTIONS:
    --data-dir <DIR>   Override default data directory for vault.json and audit.jsonl
                       (default: $QR_AUTH_SCANNER_DATA_DIR, else $XDG_DATA_HOME/qr-auth-scanner, else ~/.local/share/qr-auth-scanner)
    -h, --help         Print help information
    -V, --version      Print version information
```

---

## 🔒 Security & Privacy Guarantees

1. **Air-Gapped Operation**: The binary initiates no network traffic whatsoever.
2. **Secret Redaction**: Audit logs (`audit.jsonl`) automatically redact sensitive tokens (`secret=`, migration `data=`, Wi-Fi `P:`) before writing to disk.
3. **Explicit Vault Commit**: Scanning an `otpauth://` QR code displays a live preview; secrets are never persisted to `vault.json` until the user explicitly clicks **"Save to Authenticator"**.
4. **Link Hygiene**: Scanned URLs are never executed automatically; external navigation requires explicit user action (`"Open in Browser"`).

---

## 🛡️ License

Distributed under the **MIT License**. See `LICENSE` for details.
