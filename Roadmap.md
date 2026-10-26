# Roadmap

pdfcpu2 evolves driven by real pipeline needs. Status of the fork-specific features:

| Feature | Command | Status |
| --- | --- | --- |
| Plain-text extraction (PDFBox-compatible) | `extract -m text` | ✅ Available — [[Text Extraction]] |
| Embedded offline OCR (PP-OCRv6 tiny) | `ocr` | ✅ Available — [[OCR]] |
| Page rendering / rasterization | `render` | ✅ Available — [[Render]] |
| Content freezing (image-only pages) | `solidify` | ✅ Available — [[Solidify]] |
| Glyph obfuscation (anti text extraction) | `obfuscate` | ✅ Available — [[Obfuscate]] |

## Ideas under consideration

- JPX (JPEG 2000) and JBIG2 image decoding in the rasterizer (currently a gray placeholder + warning).
- OCR model upgrades (PP-OCRv6 small/medium) behind the same `ocr` interface.

Nothing here is promised; priorities follow real pipeline needs.

## Everything else

All upstream pdfcpu commands (validate, optimize, encrypt, stamp, form, …) are inherited, maintained and documented in this wiki. Feature requests that fit the project's direction are welcome via [issues](https://github.com/huzpsb/pdfcpu2/issues).
