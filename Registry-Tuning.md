# Registry Tuning

All thumbnail decoding options in `CRMThumbnailProvider.dll` can be configured through the Windows Registry.

The codec checks **`HKEY_CURRENT_USER`** first (per-user overrides without Administrator rights), and falls back to **`HKEY_LOCAL_MACHINE`**:

1. `HKEY_CURRENT_USER\SOFTWARE\CRMCodec` *(checked first)*
2. `HKEY_LOCAL_MACHINE\SOFTWARE\CRMCodec` *(machine-wide fallback)*

> Changes take effect **immediately** on the next thumbnail decode — no Explorer restart is required (though already-cached thumbnails may need a cache refresh; see [Troubleshooting](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/wiki/Troubleshooting)).

---

## Available Options (`DWORD`)

| Value Name | Type | Default | Accepted Values & Behavior |
| :--- | :--- | :--- | :--- |
| **`ThumbnailMode`** | `DWORD` | `2` | **`2` (Original Camera Preview, Default):** Uses the Zero-LibRaw `PRVW`/`THMB` WIC fast path (without loading `libraw.dll`) and displays the unmodified camera preview so `CLog2` / `CLog3` / `PQ` / `HLG` clips remain authentically flat as shot (falls back to RAW only if no embedded JPEG is found).<br>**`0` (Auto + Viewing LUT):** Uses the same Zero-LibRaw fast path and applies calibrated `CLog2` / `CLog3` / `PQ` / `HLG` → sRGB viewing transforms on flat Log/HDR previews *(also enabled by checking the Explorer Viewing-LUT option or passing `--thumb-lut` in `Setup.exe`/`Install.exe`)*.<br>**`1` (Force RAW):** Loads `libraw.dll` on demand and decodes frame 0 via LibRaw half-size CRX RAW (with `CRM LightRaw` WB fix). |
| **`DemosaicQuality`** | `DWORD` | `2` | **`0`** = Linear *(fastest)*<br>**`2`** = PPG *(default)*<br>**`3`** = AHD<br>**`4`** = DCB<br>**`11`** = DHT<br>*(Note: half-size RAW thumbnail decoding forces fast `user_qual = 0`.)* |
| **`HighlightMode`** | `DWORD` | `2` | **`0`** = Clip *(sharpest/fastest, harsh highlights)*<br>**`2`** = Blend *(default smooth roll-off)*<br>**`5`** = Rebuild *(slowest, best blown-highlight recovery)* |
| **`NoAutoBright`** | `DWORD` | `0` | **`0`** = Auto-exposure enabled (`auto_bright_thr = 0.001f`)<br>**`1`** = Disabled (fixed linear scaling) |

---

## Option A: Apply via PowerShell

Run in PowerShell (per-user `HKCU`, no Administrator elevation required; change `HKCU:` to `HKLM:` in an elevated terminal for all users):

```powershell
$regPath = "HKCU:\SOFTWARE\CRMCodec"
if (-not (Test-Path $regPath)) { New-Item -Path $regPath -Force | Out-Null }

# 2 = Original unmodified camera PRVW JPEG (Default)
# 0 = Auto (Zero-LibRaw PRVW JPEG + Viewing LUT for CLog2/CLog3/PQ/HLG)
# 1 = Always LibRaw half-size CRX RAW
Set-ItemProperty -Path $regPath -Name "ThumbnailMode"   -Type DWord -Value 2

# Demosaic algorithm (0=Linear, 2=PPG, 3=AHD, 4=DCB, 11=DHT)
Set-ItemProperty -Path $regPath -Name "DemosaicQuality" -Type DWord -Value 2

# Highlight recovery (0=Clip, 2=Blend, 5=Rebuild)
Set-ItemProperty -Path $regPath -Name "HighlightMode"   -Type DWord -Value 2

# 0 = Auto-brightness, 1 = Fixed linear scaling
Set-ItemProperty -Path $regPath -Name "NoAutoBright"    -Type DWord -Value 0
```

To reset everything back to defaults:

```powershell
Remove-Item -Path "HKCU:\SOFTWARE\CRMCodec" -Force -ErrorAction SilentlyContinue
```

---

## Option B: Apply via `.reg` File

Save as `crmcodec_tuning.reg` and double-click to import:

```ini
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\CRMCodec]
"ThumbnailMode"=dword:00000002
"DemosaicQuality"=dword:00000002
"HighlightMode"=dword:00000002
"NoAutoBright"=dword:00000000
```
