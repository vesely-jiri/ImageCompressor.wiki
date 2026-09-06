# Architecture

A clean split between a **headless core** and the **GUI**. The core imports no Qt and is fully unit-testable.

```
compression/            # headless core — NO Qt imports
  params.py             # CompressionParams dataclass (frozen, hashable)
  pipeline.py           # run_quantize / run_oxipng / compress -> bytes + metrics
  metrics.py            # lean NumPy SSIM (no scipy / scikit-image)
  proxy.py              # downscaled proxies for the live preview
  alpha.py              # transparent-pixel cleanup
  autotarget.py         # binary search over palette size
gui/                    # PySide6 layer on top of the core
  worker.py             # QThreadPool engine: debounce, cancel, proxy, cache
  preview_widget.py     # synchronized zoom/pan + split (custom paint)
  properties_panel.py   # live parameter controls
  results_table.py      # batch results model
  batch.py              # background batch/export worker
  main_window.py        # assembles everything
  app.py                # QApplication entry point
main.py                 # run-from-source & PyInstaller entry
tests/                  # pytest — exercises the core without a GUI
imagecompiler.spec      # PyInstaller one-file build
```

## Live-preview performance strategy

Re-compressing on every slider tick is expensive, so the app is designed around it:

- **Background threads only.** All compression + SSIM runs on a `QThreadPool`; the UI thread just receives finished results via Qt signals.
- **Debounce (150 ms).** A fast drag collapses to a single job on the final value.
- **Cancellation by generation.** Native calls can't be interrupted, so every job carries a generation number; any *stale* result is dropped on arrival. A slow old job can never overwrite a fresh one.
- **Downscaled proxy.** The preview and SSIM are computed on a proxy capped to 1600 px on the long edge, so they feel instant. File size **can't** be read off a proxy (bytes scale with area), so size is shown as a *provisional* estimate (`proxy_bytes ÷ scale²`) immediately, then refined to the **exact** full-resolution value by a second background job. Full-resolution encoding only ever runs for this refine and for export.
- **Stage-aware caching.** oxipng is lossless — it never changes pixels or SSIM, only final bytes. So oxipng-only changes (level/Zopfli/strip) reuse the cached quantized image and skip re-quantizing and re-scoring.
- **Zopfli excluded from live estimates** (slow, trims only a few final bytes) and applied on **export**. The UI flags this with *"Zopfli on export"*.

## Why a lean NumPy SSIM instead of scikit-image?

scikit-image pulls in scipy and many submodules — a notorious source of PyInstaller frozen-exe breakage and a much larger `.exe`. `compression/metrics.py` reproduces scikit-image's default SSIM (uniform 7×7 window, unbiased covariance, cropped border) in ~40 lines of pure NumPy, matching it to a few parts in `1e-3`. An optional cross-check test against scikit-image runs only if it happens to be installed.

## Testing

30 pytest cases exercise the core without a display: params validation and cache keys, SSIM (identical = 1, noise ≈ 0, size-mismatch raises, optional skimage cross-check), lossless pixel-identity, quantization palette/size reduction, monotonic more-colours→higher-SSIM, strip modes, Zopfli, staged == one-shot, proxy scaling, transparent-pixel cleanup, the never-larger guard, interlace/reduction toggles, and the two auto-target searches.
