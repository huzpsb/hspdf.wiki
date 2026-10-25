# Roadmap

pdfcpu2 evolves driven by real pipeline needs. Status of the fork-specific features:

| Feature | Command | Status |
| --- | --- | --- |
| Plain-text extraction (PDFBox-compatible) | `extract -m text` | ✅ Available — [[Text Extraction]] |
| Embedded offline OCR (PP-OCRv6 tiny) | `ocr` | ✅ Available — [[OCR]] |
| Page rendering / rasterization | `render` | 🚧 **Planned — not yet implemented** |

## render (planned)

Rasterize PDF pages to images (PNG/JPEG) with configurable DPI, page selection and output naming — the missing piece for fully self-contained PDF→image→OCR and PDF→thumbnail workflows, without poppler/mupdf dependencies.

Planned shape:

```sh
pdfcpu2 render -pages 1-10 -dpi 200 in.pdf ./pages
```

## Everything else

All upstream pdfcpu commands (validate, optimize, encrypt, stamp, form, …) are inherited, maintained and documented in this wiki. Feature requests that fit the project's direction are welcome via [issues](https://github.com/huzpsb/pdfcpu2/issues).
