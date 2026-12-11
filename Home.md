# Canon CRM Thumbnail Provider Wiki

Welcome to the documentation for **Canon CRM Thumbnail Provider**, a lightweight Windows Explorer thumbnail & metadata provider and diagnostic toolkit built on **LibRaw** (`0.23` development tree) for Canon Cinema RAW Light (`.CRM`) video containers across 4K–8K Cinema EOS and EOS R bodies.

> [!NOTE]
> **Pre-1.0 Status:** Currently on **`v0.1.0`** pre-release codebase (`build locally via .\scripts\build.ps1 -Package`). Windows Explorer thumbnails (`IThumbnailProvider`), Explorer metadata (`IPropertyStore`), `crm_probe.exe` container/audio diagnostics, and the native Windows 11 dark `Setup.exe`/`Install.exe`/`Uninstall.exe` are active on `main`; prebuilt binary installers will ship starting with **`v1.0.0`**.

---

## Pages

- **[Registry Tuning](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/wiki/Registry-Tuning)** — Configure thumbnail speed vs. RAW decoding, CLog/PQ viewing transforms, demosaic quality, highlight recovery, and auto-exposure without restarting Explorer.
- **[Building and Architecture](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/wiki/Building-and-Architecture)** — Decode pipeline (`IStream` → `CMT3` / `PRVW` / `LibRaw`), `IPropertyStore` metadata (`CrmDemuxer`), supported cameras (4K–8K), local build/test commands, and CI workflow.
- **[Troubleshooting](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/wiki/Troubleshooting)** — Fix missing or stale Explorer thumbnails, force RAW rendering vs. Viewing LUTs, run CLI verification, and understand Explorer's 512 KB thread stack protection.

---

## Where It Works & Key Capabilities

- **Windows File Explorer (x64 & ARM64):** Fast `.CRM` thumbnails (`IThumbnailProvider`) and metadata (`IPropertyStore` — duration, FPS, resolution, `StandardRaw`/`LightRaw` + gamma profile, bitrates, audio channels/rate, and camera Make/Model) via `CRMThumbnailProvider.dll`, bound strictly to `.crm` so multi-GB Cinema RAW clips never collide with `.CR3` still photo codecs or hold open file handles.
- **Zero-LibRaw Embedded Previews & Optional Log/HDR Viewing LUT:** Reads `moov`/`CMT1`+`CMT3` and `uuid`/`PRVW` directly via ISO-BMFF without loading `libraw.dll` or OpenMP in Explorer workers (`ThumbnailMode = 2` default: displays unmodified camera previews so `CLog2`/`CLog3`/`PQ`/`HLG` clips remain authentically flat as shot; checking the installer's optional Viewing-LUT box or setting `ThumbnailMode = 0` applies calibrated sRGB transforms; `ThumbnailMode = 1` keeps full `LibRaw` half-size CRX RAW decoding with automatic `CRM LightRaw` WB handling).
- **Generic 4K–8K Support (HQ / ST / LT):** Derives dimensions, crop, and color matrices dynamically across `EOS R5`, `EOS R5 C`, `EOS R5 Mark II` (`8K`), `EOS R6 Mark III`, `EOS C50` (`7K` DCI & Open Gate), `EOS R1`, `EOS R3`, `EOS C400`, `EOS C80` (`6K`), `EOS C500 Mark II` (`5.9K`), and `EOS C300 Mark III`, `EOS C200`, `EOS C70` (`4K`).
- **Low-Stack Safety:** Heap-allocates `LibRaw` and frame buffers and verifies zero large stack frames (`>= 4096` bytes) in CI and local tests so Windows Explorer worker threads never hit `0xc00000fd` (`STATUS_STACK_OVERFLOW`).
- **Native Setup, Maintenance Mode & Diagnostics:** Self-extracting LZMS `Setup.exe` (`~905 KB`), portable `Install.exe` / `Uninstall.exe`, and PowerShell helpers (`install.ps1`, `uninstall.ps1`, `update.ps1`) support both system-wide (`HKLM`) and non-admin per-user (`HKCU`) installs, Maintenance Mode (*Repair / Update* + in-window *Uninstall*), lock-safe DLL upgrades, legacy key cleanup, and `crm_probe.exe` CLI track/audio WAV/frame diagnostics.

---

## Quick Links

- [Main Repository](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider)
- [Changelog](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/blob/main/CHANGELOG.md)
- [Report an Issue](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/issues)
