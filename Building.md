# Building the EXE

## Build

```powershell
pip install -r requirements.txt
pyinstaller --clean --noconfirm imagecompiler.spec
```

The executable is written to **`dist\PNGCompressor.exe`** — a single file, no Python install required on the target machine.

Verify the frozen binary without a display (exercises the bundled native pipeline):

```powershell
.\dist\PNGCompressor.exe --selftest
echo $LASTEXITCODE     # 0 == native libimagequant + oxipng work
```

## Native-dependency bundling (the common failure point)

`imagequant` and `pyoxipng` are **compiled extension modules** (`.pyd`), not external tools. The `.spec` pulls them in explicitly rather than trusting autodetection:

- `collect_dynamic_libs("imagequant")` / `collect_dynamic_libs("oxipng")` bundle the `_libimagequant.pyd` and `oxipng.*.pyd` binaries.
- `collect_submodules(...)` covers their submodules.
- `_cffi_backend` is added as a hidden import (imagequant is a cffi extension).

If a fork's frozen build fails with `ModuleNotFoundError` for one of these, that hidden-imports / binaries block in `imagecompiler.spec` is the first place to look.

## Windows Defender can block the build

PyInstaller writes the exe with `BeginUpdateResourceW`; Defender's real-time protection may quarantine it mid-build and fail with **error 225 — "file contains a virus or potentially unwanted software"**, leaving a broken stub. This is a false positive.

Fix (admin PowerShell) — exclude the project path:

```powershell
Add-MpPreference -ExclusionPath "F:\Projects\imagecompiler"
```

Then rebuild.

## CI build

The [`Build EXE`](https://github.com/vesely-jiri/ImageCompressor/actions/workflows/build-exe.yml) workflow builds the same one-file exe on a clean `windows-latest` runner (Actions tab → **Build EXE** → **Run workflow**) and uploads it as a downloadable artifact. The [`CI`](https://github.com/vesely-jiri/ImageCompressor/actions/workflows/ci.yml) workflow runs the test suite on every push and pull request.

## Faster startup (optional)

`--onefile` unpacks to a temp dir on launch, so the first start is a little slower. For faster startup, switch the spec to a one-dir build (move `a.binaries` and `a.datas` from `EXE(...)` into a `COLLECT(...)` step).
