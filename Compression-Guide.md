# Compression Guide

The pipeline has two stages. Each is independently toggleable, so you can run **pure-lossless**, **quantize-only**, or **both**.

---

## Stage 1 — Colour quantization (lossy)

Reduces the image to an indexed palette using **libimagequant** (the pngquant engine). This is where most of the savings come from for photos, gradients, and detailed art — at the cost of some fidelity.

| Setting | Range | Effect |
|---|---|---|
| **Max colours** | 2–256 | Palette size. Fewer = smaller file, lower SSIM. The single biggest lever. |
| **Dithering** | 0.0–1.0 | Scatters quantization error to hide banding. Higher looks smoother but can add a little size. |
| **Min / Max quality** | 0–100 | Quality window (pngquant semantics). If the result can't reach **min quality**, quantization is skipped and the original pixels are kept. |

**Tip:** start at 256 colours and drag down while watching SSIM. Icons/logos often survive at 32–64; photos usually want 128–256 or lossless.

---

## Stage 2 — Lossless re-encode (oxipng)

Re-packs the PNG with **oxipng**. Never changes a pixel — only the file bytes. SSIM stays 1.0 for this stage on its own.

| Setting | Range | Effect |
|---|---|---|
| **Optimization level** | 0–6 | Higher tries more filter/deflate strategies. Slower, slightly smaller. |
| **Zopfli** | on/off + iterations | A much slower deflater that squeezes a few extra %. **Applied on export only** — excluded from the live estimate. |
| **Strip metadata** | none / safe / all | `safe` drops non-essential chunks while keeping colour correctness; `all` removes everything non-critical. |
| **Reductions** | bit-depth · colour-type · palette · grayscale | Let oxipng down-convert to a cheaper encoding when lossless to do so. On by default. |
| **De-interlace** | keep / off | Non-interlaced (`off`) is smaller; on by default. |

---

## Extra byte-savers

- **Transparent-pixel cleanup** — zeroes the invisible RGB under fully-transparent pixels. Visually lossless, often a big win for icons/sprites. Works even on the pure-lossless path (libimagequant only does this while quantizing).
- **Never larger than original** — if compression would *grow* the file, the original bytes are kept instead. The estimate and the export can never make a file bigger.

---

## Choosing settings quickly

| Goal | Try |
|---|---|
| Smallest file, quality can dip | Quantize on, drop max colours, dithering ~0.5, oxipng level 4, strip `safe` |
| Keep it perfect (lossless) | Quantize **off**, oxipng level 6, transparent-pixel cleanup on |
| Hit a quality bar | **Auto-target → Minimize size (SSIM ≥ floor)** |
| Fit a size budget | **Auto-target → Maximize quality (≤ budget)** |
| Squeeze the last bytes on export | Turn on **Zopfli** |

## How the estimate works

The live SSIM and preview are computed on a downscaled **proxy** so they feel instant. File size can't be read off a proxy (bytes scale with area), so the size shows a **provisional** estimate immediately, then a background job refines it to the **exact** full-resolution value. See **[Architecture](Architecture)**.
