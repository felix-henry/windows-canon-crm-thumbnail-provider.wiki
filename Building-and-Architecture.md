# Building and Architecture

## Architecture Overview

```mermaid
flowchart LR
    A[".CRM File<br/>(2–100+ GB ISOBMFF)"] --> B["Explorer / Shell<br/>IInitializeWithStream"]
    B --> C["CRMThumbnailProvider.dll<br/>IThumbnailProvider + IPropertyStore"]
    C --> D["ScanCrmFastPreview<br/>Pure ISOBMFF: CMT1/CMT3 + uuid/PRVW"]
    C -- "Metadata Columns / Details" --> P["CrmDemuxer (Zero LibRaw)<br/>Duration, FPS, Size, Gamma, Audio"]
    D -- "ThumbnailMode = 0 or 2<br/>(Zero LibRaw / Zero OpenMP)" --> E["Single WIC Pipeline<br/>DCT Scale -> Orientation -> 32bppBGRA DIB"]
    E -- "CLog2 / CLog3 / PQ / HLG<br/>(ThumbnailMode = 0)" --> F["In-Place Viewing LUT<br/>(Scaled Target Pixels)"]
    E -- "Normal / Canon 709 / BT.709<br/>(or ThumbnailMode = 2)" --> G["32bpp Top-Down DIB HBITMAP<br/>(Explorer Thumbnail)"]
    F --> G
    D -- "ThumbnailMode = 1 or No Preview<br/>(/DELAYLOAD:libraw.dll)" --> H["StreamDatastream + LibRaw Half-Size CRX<br/>crx_maxframes = 1 + LightRaw WB Fix"]
    H --> G
```

### Key Design Choices

- **Strict `.crm` Shell & Property Binding (`IThumbnailProvider` + `IPropertyStore`):**
  - `CRMThumbnailProvider.dll` registers `CLSID_CRMThumbnailProvider` (`{8B7C4E12-9F3A-4D65-A82C-19E4B07D3F21}`) under `.crm` / `SystemFileAssociations\.crm` (`PerceivedType = video`, `Content Type = video/x-canon-crm`) and `CLSID_CRMPropertyHandler` (`{A2C4E891-5D73-4F02-9B14-6E8A0D3C7519}`) under `PropertyHandlers\.crm` (`IPropertyStore` + read-only `IPropertyStoreCapabilities`), backed by heap-allocated `CrmDemuxer` metadata parsing without loading `libraw.dll` or holding open `.CRM` file handles.
  - Unlike `.CR3` still photo codecs, it intentionally **does not** register a global WIC decoder on `ftypcrx ` magic bytes, avoiding collisions with `CR3WICCodec` and preventing Windows Photos from attempting to open multi-GB video files as still images.
- **64-bit `IStream` + LRU Cache (`StreamDatastream`):**
  - Implements `LibRaw_abstract_datastream` directly on COM `IStream` using full 64-bit `LARGE_INTEGER` seeks (`> 4 GB` safe).
  - Maintains a 4 × 64 KB (`256 KB`) LRU cache for header/box parsing (`moov`/`CMT3`), while reads `>= 128 KB` bypass the cache directly.
- **Zero-LibRaw Fast Path & Single WIC Pipeline (`ScanCrmFastPreview` + `DecodeEmbeddedPreviewToHBitmap`):**
  - On `ThumbnailMode = 2` (default) and `0`, `CRMThumbnailProvider.dll` parses `ftypcrx `, `moov` (`CMT1` orientation, `CMT3` tags `0x4032`/`0x4041`/`0x4026`, `THMB`), and Canon `uuid`/`PRVW` directly using ISO-BMFF box offsets **without loading `libraw.dll` or `vcomp140.dll` (OpenMP)** into Explorer workers (`~2–4 MB` worker footprint).
  - Decodes the `PRVW` JPEG through a single `IWICImagingFactory` chain (`IWICBitmapScaler` DCT downscale → `IWICBitmapFlipRotator` → `32bppBGRA` DIB).
- **Optional `CMT3` Log/HDR Viewing LUT (`CLog2`, `CLog3`, `PQ`, `HLG`) & `LightRaw` RAW Fallback:**
  - On cameras such as the EOS R6 Mark III, `imCanon.CanonLog` (`0x4026`) remains `0` while Custom Picture gamma is stored in `CMT3` tags `0x4032` (`0x19` = CLog2, `0x24` = CLog3, `0x26` = PQ, `0x27` = HLG, `0x2E` = Canon 709, `0x10` = BT.709) and `0x4041` (`0x8002` = CLog, `2` = HDR, `1` = SDR).
  - By default (`ThumbnailMode = 2`), Explorer displays unmodified camera previews without applying a LUT. When enabled via the `Setup.exe`/`Install.exe` Viewing-LUT checkbox (`--thumb-lut` → `ThumbnailMode = 0`), `ApplyViewingLutToBgraDib` applies calibrated inverse Log / ST.2084 / BT.2100 HLG curves and blended gamut matrices directly in-place on the scaled DIB target pixels (~44K pixels for 256 px thumbnails).
  - If `ThumbnailMode = 1` is configured (or no embedded JPEG is found), `OMP_WAIT_POLICY=PASSIVE` is set prior to delay-loading `libraw.dll` on demand, using `cr3_maxframes = 1` + `LIBRAW_RAWOPTIONS_CR3_DYNAMIC_FRAME_LIMIT` and disabling duplicate `cam_mul` scaling on pre-white-balanced `CRM LightRaw` (`canon.Quality == 130` or `7`) clips. (Note: `adjust_sizes_info_only()` is avoided on the decode `LibRaw` instance because its internal `raw2image_start()` breaks `crxLoadRaw` with `-4`.)
- **ISO-BMFF Multi-Track Container Demuxer (`CrmDemuxer`):**
  - Parses `moov` → `trak` (`CRAW` video with `CMP1`/`IAD1` payloads and exact fractional FPS, synchronized 24-bit `in24`/`ipcm`/`lpcm`/`twos`/`sowt` mono/stereo/4ch PCM chunk tables with BE→LE conversion, `tmcd` timecode, and `CTMD` per-frame metadata) over 64-bit `IStream` offsets without buffering `mdat`, powering `IPropertyStore` Explorer columns and `crm_probe.exe` audio WAV export and seek inspection.
- **Zero-Stack-Overflow Policy:**
  - `LibRaw` and frame buffers are always heap-allocated (`std::make_unique<LibRaw>(LIBRAW_OPTIONS_NO_DATAERR_CALLBACK)`).

---

## Supported Camera Matrix (Generic 4K–8K `.CRM`)

Dimensions, crops, and color matrices are derived dynamically from the `.CRM` container and LibRaw (never hardcoded):

| Resolution | Canon Bodies |
| :--- | :--- |
| **8K** (`8192×4320`) | EOS R5, EOS R5 C, EOS R5 Mark II |
| **7K** (`6960×4640` / `6960×3672`) | EOS R6 Mark III *(Open Gate & DCI)*, EOS C50 |
| **6K** (`6000×3164` / `6000×4000`) | EOS R1, EOS R3, EOS C400, EOS C80 |
| **5.9K** (`5952×3140`) | EOS C500 Mark II |
| **4K** (`4096×2160` + S35/S16 crops) | EOS C300 Mark III, EOS C200, EOS C70 (FW) |

---

## Manual Registration (`regsvr32`) or Scripts

For local builds, you can run `.\dist\CRMCodec-Setup-x64-v*.exe` (`Install.exe` from the portable ZIP) featuring the native Windows 11 dark Setup UI with Maintenance Mode (*Repair / Update*, in-window *Uninstall*, `--uninstall`, `--allusers`, `--currentuser`, `--thumb-lut`, `--no-thumb-lut`, `/quiet`), use `.\scripts\install.ps1` (`-PerUser`), or register `CRMThumbnailProvider.dll` manually with `regsvr32` (keep `libraw.dll` in the same directory; `/DELAYLOAD:libraw.dll` is configured):

```powershell
# Per-user registration (HKCU — no Administrator rights required)
regsvr32 /s /n /i:user .\build\bin\CRMThumbnailProvider.dll

# System-wide registration (HKLM — elevated PowerShell)
regsvr32 /s .\build\bin\CRMThumbnailProvider.dll

# Unregister (per-user / system-wide)
regsvr32 /s /u /n /i:user .\build\bin\CRMThumbnailProvider.dll
regsvr32 /s /u .\build\bin\CRMThumbnailProvider.dll
```

---

## Building from Source

### Prerequisites

- Visual Studio 2022 (Desktop development with C++ + Windows 10/11 SDK)
- CMake ≥ 3.24 and Ninja (included with Visual Studio) or MSBuild
- PowerShell 5.1+ / Git

### Build Steps (`scripts/build.ps1`)

The build script automatically fetches `LibRaw` (`0.23` development tree), builds `libraw.dll` (`x64` or `arm64`), compiles `CRMThumbnailProvider.dll`, `crm_probe.exe`, `Install.exe`, `Uninstall.exe`, plus `test_thumb.exe` (`build\bin\`), and (with `-Package`) creates `dist\CRMCodec-<arch>-portable.zip` (without internal test binaries), `dist\CRMCodec-Setup-<arch>-v<ver>.exe`, and `dist\SHA256SUMS.txt`:

```powershell
git clone https://github.com/felix-henry/windows-canon-crm-thumbnail-provider.git
cd windows-canon-crm-thumbnail-provider

# Build x64 Release and create Setup.exe + portable ZIP under dist\
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Arch x64 -Package
# powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Arch arm64 -Package
```

Output binaries are placed in `build\bin\` and release packages in `dist\`.

### Running Tests & Diagnostics

```powershell
# Full modular test suite (AST & RELEASES, stack audit < 4096 bytes, thumbnails/properties & packaging/E2E)
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\run_tests.ps1 -IncludeInstallTests
# Or target a single suite: .\tests\run_tests.ps1 -Suite Releases|Stack|Thumbnails|Packaging

# Verify registered HKCR COM activation directly
.\build\bin\test_thumb.exe --com-check

# Run contract, malformed stream, Viewing-LUT (`--contract-lut`), and 4x256 KB concurrent worker checks
.\build\bin\test_thumb.exe --contract .\build\bin\CRMThumbnailProvider.dll
.\build\bin\test_thumb.exe --contract-lut .\build\bin\CRMThumbnailProvider.dll

# Inspect .CRM container, CMT3 gamma, and decode a frame to PNG ([--half|--full|--thumb])
.\build\bin\crm_probe.exe clip.CRM --out frame.png --low-stack

# Inspect .CRM tracks, timecode, audio sync, seek offsets, or export 24-bit WAV
.\build\bin\crm_probe.exe clip.CRM --tracks --audio-info --seek-ms 1000 --audio-out audio.wav --low-stack

# Simulate Explorer's IThumbnailProvider and IPropertyStore directly (including 256 KB stack and multi-thread stress)
.\build\bin\test_thumb.exe clip.CRM thumb.png --cx 256 --low-stack --threads 4
.\build\bin\test_thumb.exe --props clip.CRM --dll .\build\bin\CRMThumbnailProvider.dll
```

---

## Continuous Integration

Every push to `main` runs the GitHub Actions workflow (`.github/workflows/build-release.yml`) on `windows-latest`:
- Native `x64` and cross-compiled `ARM64` CMake/MSVC builds (`libraw.dll`, `CRMThumbnailProvider.dll`, `crm_probe.exe`, `test_thumb.exe`).
- Stack-frame size audit verifying all binary functions remain below `4096` bytes (`0` `__chkstk` issues).
- Release packaging pipeline is gated and stays unpublished until `v1.0.0`.
