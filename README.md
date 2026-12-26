# qq-daddy-models

Persistent asset repository skeleton for **platform-independent ML / ONNX model weights** split out of `Qing-Audio/QQ-Daddy`.

- **Cadence:** Persistent (`v1.0.0`, rare updates).
- **Consumer:** [`qq-daddy-slim`](../qq-daddy-slim) pins exact filenames, sizes, and SHA-256 digests in `manifest/components.json`.
- **Policy:** Never commit raw model binaries (`.onnx`, `.pkg`, `.zip`, `pkgpart-*`) to git. Publish them as versioned GitHub Release assets (or object storage) and verify locally with `scripts/verify_manifest.py`.

## Contents (CN Mirror vs Public GitHub Release)

**CN-Mirror-First Policy:** Raw upstream stem checkpoints are fetched from `https://hf-mirror.com` (verified bit-for-bit against upstream SHA-256). Only Qing-Audio-specific ONNX exports and standalone pitch weights without a direct CN mirror are published in [`Qing-Audio/qq-daddy-models` `v1.0.0`](https://github.com/Qing-Audio/qq-daddy-models/releases/tag/v1.0.0).

| Model ID | Platform | Archive / File | Size | SHA-256 Known | Source / Mirror |
| --- | --- | --- | ---: | --- | --- |
| `concert-notes` | `all` | `concert-notes.onnx` | 78.06 MiB | Yes | GitHub Release `v1.0.0` (CC BY 4.0, no CN mirror) |
| `nmp` | `all` | `nmp.onnx` | 0.22 MiB | Yes | GitHub Release `v1.0.0` (Apache 2.0; also in `basic-pitch==0.4.0` on CN PyPI) |
| `karaoke` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-karaoke-2306cbdd5795e86a.pkg` | 808.88 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` (`Sucial/MSST-WebUI`) |
| `sw6` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-sw6-d2f301b0403cbf0f.pkg` | 403.29 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` (`enerjazzer/BS-ROFO-SW-Fixed`) |
| `drumsep5` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-drumsep5-e317edee328dc5f5.pkg` | 387.44 MiB | Yes | QQ-Daddy ONNX export (deferred from private transfer) |
| `drumsep6` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-drumsep6-08bbc3ab4d98789c.pkg` | 386.95 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` (`Sucial/MSST-WebUI`); ONNX export deferred |
| `htdemucs` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-htdemucs-13972a300d3e8810.pkg` | 48.47 MiB | Yes | Raw `.th` on `hf-mirror.com` (`Sucial/MSST-WebUI`) |
| `karaoke-win-x64` | `windows-x64` | `qqd-karaoke-75f521869c3aa42376a3.zip` | 811.25 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` |
| `sw6-win-x64` | `windows-x64` | `qqd-sw6-d2f301b0403cbf0f9606.zip` | 419.94 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` |
| `drumsep5-win-x64` | `windows-x64` | `qqd-drumsep5-f08c772218abf01ed1a4.zip` | 388.55 MiB | Yes | Deferred from Windows stem build |
| `drumsep6-win-x64` | `windows-x64` | `qqd-drumsep6-62c26408cacf9f2d1c54.zip` | 388.09 MiB | Yes | Raw `.ckpt` on `hf-mirror.com` |
| `htdemucs-win-x64` | `windows-x64` | `qqd-htdemucs-13972a300d3e8810056b.zip` | 48.62 MiB | Yes | Raw `.th` on `hf-mirror.com` |

## Verify Local Assets

```bash
python3 scripts/verify_manifest.py --dir /path/to/downloaded/models
```
