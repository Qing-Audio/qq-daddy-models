# qq-daddy-models

Persistent asset repository skeleton for **platform-independent ML / ONNX model weights** split out of `Qing-Audio/QQ-Daddy`.

- **Cadence:** Persistent (`v1.0.0`, rare updates).
- **Consumer:** [`qq-daddy-slim`](../qq-daddy-slim) pins exact filenames, sizes, and SHA-256 digests in `manifest/components.json`.
- **Policy:** Never commit raw model binaries (`.onnx`, `.pkg`, `.zip`, `pkgpart-*`) to git. Publish them as versioned GitHub Release assets (or object storage) and verify locally with `scripts/verify_manifest.py`.

## Contents (Planned Release Assets)

| Model ID | Platform | Archive / File | Size | SHA-256 Known |
| --- | --- | --- | ---: | --- |
| `karaoke` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-karaoke-2306cbdd5795e86a.pkg` | 808.88 MiB | Yes |
| `sw6` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-sw6-d2f301b0403cbf0f.pkg` | 403.29 MiB | Yes |
| `drumsep5` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-drumsep5-e317edee328dc5f5.pkg` | 387.44 MiB | Yes |
| `drumsep6` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-drumsep6-08bbc3ab4d98789c.pkg` | 386.95 MiB | Yes |
| `htdemucs` | `all` (shared) | `QQ-Daddy-Stems-1.0.0-arm64-htdemucs-13972a300d3e8810.pkg` | 48.47 MiB | Yes |
| `karaoke-win-x64` | `windows-x64` | `qqd-karaoke-75f521869c3aa42376a3.zip` | 811.25 MiB | Yes |
| `sw6-win-x64` | `windows-x64` | `qqd-sw6-d2f301b0403cbf0f9606.zip` | 419.94 MiB | Yes |
| `drumsep5-win-x64` | `windows-x64` | `qqd-drumsep5-f08c772218abf01ed1a4.zip` | 388.55 MiB | Yes |
| `drumsep6-win-x64` | `windows-x64` | `qqd-drumsep6-62c26408cacf9f2d1c54.zip` | 388.09 MiB | Yes |
| `htdemucs-win-x64` | `windows-x64` | `qqd-htdemucs-13972a300d3e8810056b.zip` | 48.62 MiB | Yes |
| `concert-notes` | `all` | `concert-notes.onnx` | 78.06 MiB | Pending extraction |
| `nmp` | `all` | `nmp.onnx` | ~0.22 MiB | Pending extraction |

## Verify Local Assets

```bash
python3 scripts/verify_manifest.py --dir /path/to/downloaded/models
```
