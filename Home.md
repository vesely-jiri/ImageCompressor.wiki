# PNG Compressor

A native Windows desktop app (PySide6 / Qt) for **lossy + lossless PNG compression**, with a live side-by-side preview, before/after slider, SSIM quality estimate, batch processing, and a single-file `.exe`.

## Get started

- **[Installation](Installation)** — download the `.exe` or run from source.
- **[Usage](Usage)** — load images, preview, tune settings, batch, export.
- **[Compression Guide](Compression-Guide)** — what every setting does and how to choose.
- **[Architecture](Architecture)** — how the app is built and why.
- **[Building the EXE](Building)** — PyInstaller one-file build and native bundling.

## The pipeline in one picture

```
PNG in
  │
  ├─ Stage 1  Colour quantization  (libimagequant)   ← lossy, optional
  │            max colours · dithering · min/max quality
  │
  ├─ Stage 2  Lossless re-encode   (oxipng)          ← lossless, optional
  │            opt level · Zopfli · strip · reductions · de-interlace
  │
  └─ guards:  transparent-pixel cleanup · never-larger-than-original
PNG out  (+ output size, % saved, SSIM vs original)
```

Both stages are independently toggleable: run **pure-lossless**, **quantize-only**, or the **full** pipeline.

## Links

- Latest release: **[v1.0.0](https://github.com/vesely-jiri/ImageCompressor/releases/latest)**
- Source: [vesely-jiri/ImageCompressor](https://github.com/vesely-jiri/ImageCompressor)
