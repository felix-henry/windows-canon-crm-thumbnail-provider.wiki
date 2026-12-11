# Troubleshooting

## 1. Windows Explorer Still Shows Generic Icons or Flat/Old Thumbnails

Windows caches thumbnails in an internal database (`thumbcache_*.db`). If you installed, updated, or changed `ThumbnailMode` in the Registry, Explorer may keep showing cached icons for previously browsed folders.

**Fix:**
1. Open Windows **Disk Cleanup** (`cleanmgr.exe`) via `Win + R` → `cleanmgr` → **OK**.
2. Check **Thumbnails** and click **OK** → **Delete Files**.
3. If needed, restart **Windows Explorer** in Task Manager (`Ctrl + Shift + Esc` → **Windows Explorer** → **Restart**) or navigate into a folder with fresh `.CRM` clips.

---

## 2. Thumbnails Not Appearing After Manual `regsvr32`

Check these common causes when testing local builds:

1. **Missing `libraw.dll` alongside `CRMThumbnailProvider.dll`:**
   - `CRMThumbnailProvider.dll` delay-loads `libraw.dll`. Both DLLs must stay in the same folder you registered with `regsvr32`.
2. **Stale `.crm` file association overrides:**
   - Check `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.crm\UserChoice` if another application overrode the `.crm` shell extension handler.
   - Verify registration keys exist under `HKCU\SOFTWARE\Classes\.crm\ShellEx\{E357FCCD-A995-4576-B01F-234630154E96}` (for `regsvr32 /n /i:user`) or `HKLM\SOFTWARE\Classes\.crm\ShellEx\{E357FCCD-A995-4576-B01F-234630154E96}`.

---

## 3. Verifying Decoding Directly via CLI

You can bypass the Explorer shell cache completely using `crm_probe.exe` and `test_thumb.exe` (both built into `build\bin\`):

```powershell
# Inspect container metadata, CMT3 gamma profile, and embedded JPEG vs. half-size RAW output
.\build\bin\crm_probe.exe "path\to\clip.CRM" --thumb --out preview.png --low-stack
.\build\bin\crm_probe.exe "path\to\clip.CRM" --half --out frame_raw.png --low-stack

# Inspect video/audio tracks, timecode, and export synchronized 24-bit WAV
.\build\bin\crm_probe.exe "path\to\clip.CRM" --tracks --audio-info --audio-out audio.wav --low-stack

# Test the exact COM IThumbnailProvider DLL and IPropertyStore under Explorer constraints (256 KB stack, 4 threads)
.\build\bin\test_thumb.exe "path\to\clip.CRM" thumb.png --cx 256 --low-stack --threads 4
.\build\bin\test_thumb.exe --props "path\to\clip.CRM"
```

Expected behavior:
- **Explorer Thumbnails (`ThumbnailMode`):** By default (`ThumbnailMode = 2`), Explorer displays unmodified embedded camera previews so Log/HDR clips stay flat as shot. Enabling the Explorer Viewing-LUT option (`ThumbnailMode = 0`) applies calibrated sRGB viewing transforms on `CLog2`/`CLog3`/`PQ`/`HLG` previews, while `ThumbnailMode = 1` forces full LibRaw half-size CRX RAW decoding.

---

## 4. `CLog2` / `CLog3` / `PQ` / `HLG` Clip Looks Flat

- Verify `CMT3` tags using `crm_probe.exe "clip.CRM"` and check `ThumbnailMode` in `HKCU\SOFTWARE\CRMCodec` or `HKLM\SOFTWARE\CRMCodec`.
- By design, **`ThumbnailMode = 2`** keeps Log/HDR thumbnails authentic/flat unless you enable Viewing-LUT correction (`ThumbnailMode = 0` via the installer checkbox or Registry) or `ThumbnailMode = 1` (LibRaw half-size RAW).
- If a specific camera model writes a new Custom Picture gamma tag or needs an explicit LibRaw color matrix, please [open an issue](https://github.com/felix-henry/windows-canon-crm-thumbnail-provider/issues) with the camera model, recording mode, and `crm_probe.exe` output.

---

## 5. Stability & Low-Stack Shell Protection (`STATUS_STACK_OVERFLOW`)

Windows Explorer runs thumbnail extraction (`prevhost.exe` / `explorer.exe`) on worker threads that can have **256–512 KB** stack limits instead of the 1 MB CLI default.

- `CRMThumbnailProvider.dll` heap-allocates `LibRaw` and working buffers (`std::make_unique`) and enforces a **< 4096-byte** stack frame audit across all binaries in CI (`tests/run_tests.ps1`).
- Both `crm_probe.exe --low-stack` (512 KB) and `test_thumb.exe --low-stack` (256 KB, plus `--contract` corrupt-stream checks) reproduce Explorer thread constraints locally.
