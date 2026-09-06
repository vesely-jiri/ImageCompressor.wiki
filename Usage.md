# Usage

## 1. Load images

- Click **Add** and pick one or more `.png` files, **or**
- **Drag & drop** PNGs onto the window.

Loaded files appear in the list on the left. Select one to preview and tune it.

## 2. Preview

The centre shows **ORIGINAL vs RESULT**. Zoom and pan are locked between the two so you always compare the same region.

| Control | Action |
|---|---|
| Mouse wheel | Zoom to cursor |
| Drag | Pan |
| **Side-by-side** | Original and result next to each other |
| **Split** | One image, drag the divider for a before/after wipe |
| **Result** / **Original** | Show just one |
| **Fit** / **100%** | Fit to window / actual pixels |

## 3. Tune settings

The **Properties** panel on the right has live sliders/spinboxes. As you change them, the preview, the estimated size, and the SSIM score update — computed in the background so the UI stays responsive.

The readout shows **original size → estimated new size → % saved**, plus **SSIM** (1.0 = identical to the original).

See the **[Compression Guide](Compression-Guide)** for what each control does.

## 4. Auto-target (optional)

Let the app pick the palette size for you:

- **Minimize size (SSIM ≥ floor)** — smallest file that still meets a quality floor you set.
- **Maximize quality (≤ size budget)** — best quality that fits under a size you set.

Click **Find**. The search runs on the fast proxy (~8 tries) and writes the result into the controls, where you can tweak or reset it.

## 5. Batch & export

- **Apply to all** — run the current settings across every loaded image; results fill the table (name, original KiB, new KiB, saved %, SSIM) with totals.
- **Export current** — save the selected result.
- **Export all** — save every result to a chosen folder, keeping filenames.

## 6. Reset

Changed something you don't like? Every section has its own **↺ Reset**, and there's a global **Reset all** — so any change is revertible.
