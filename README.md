# HEIC to WebP Converter

A client-side web tool that converts HEIC images to WebP format. Everything runs in your browser: no server, no uploads, no data leaves your machine.

## How to use

1. Open 'heic-to-webp.html' in any browser (Chrome, Safari 16+, Firefox)
2. Drop your .heic files onto the page or click to browse
3. Set your quality target (75-90) using the slider
4. Click Convert
5. Click Download: single files save as .webp, multiple files save as a .zip

## Limits

- Up to 10 files per batch
- 20 MB max per file
- Quality range: 75-90 (default 80)

## How it works

Files are processed one at a time to keep memory usage low:

1. HEIC decoded to PNG via 'heic2any' (WASM-based, runs in-browser)
2. Multi-frame HEIC files (Live Photos, bursts) are handled automatically: the first frame is extracted
3. PNG rendered to a canvas element
4. Canvas exports to WebP at your chosen quality
5. Bitmaps released after each conversion to free memory

Bulk downloads are bundled into a zip using JSZip.

## Safety

- **No data leaves your machine.** All conversion happens client-side in the browser.
- **XSS-safe.** All user-controlled strings (filenames, error messages) are escaped before rendering.
- **UI locks during conversion.** The drop zone, file input, and Clear All button are disabled while files are being processed. This prevents race conditions from adding or removing files mid-batch.
- **CDN dependency check.** If the required libraries fail to load (e.g. no internet), the tool shows a clear error instead of silently breaking.

## Browser support

- Chrome: full support
- Safari 16+: full support (WebP export added in Safari 16)
- Firefox: full support

## Dependencies

Both loaded from pinned CDN versions. No build step required.

- [heic2any@0.0.4](https://github.com/nicolo-ribaudo/heic2any): HEIC decoding via libheif compiled to WASM
- [JSZip@3.10.1](https://stuk.github.io/jszip/): Zip bundling for bulk downloads

## Licence

MIT
