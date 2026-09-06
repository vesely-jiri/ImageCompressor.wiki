# Installation

## Option A — download the executable (recommended)

1. Go to the [latest release](https://github.com/vesely-jiri/ImageCompressor/releases/latest).
2. Download **`PNGCompressor.exe`**.
3. Double-click to run. No Python, no installer, nothing to set up.

### Requirements

- **Windows 10 or 11, 64-bit (x64).** Does **not** run on 32-bit Windows, and on ARM Windows only via x64 emulation.
- No admin rights needed. The Visual C++ runtime is bundled.

### SmartScreen warning

The build is **not code-signed**, so on first launch Windows SmartScreen shows *"Windows protected your PC"*.

> Click **More info → Run anyway**.

This is expected for any unsigned indie executable. Verify the download by checking its `SHA-256` against the value listed on the release page.

### Note on one-file startup

The `.exe` is a PyInstaller **one-file** build: on launch it unpacks to a temp folder (`%TEMP%\_MEIxxxxx`), so the **first** start is a little slower. Subsequent starts are faster.

## Option B — run from source

Requires **Python 3.11+** (developed on 3.12).

```powershell
git clone https://github.com/vesely-jiri/ImageCompressor.git
cd ImageCompressor
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Run the test suite (headless core, no GUI needed):

```powershell
python -m pytest
```
