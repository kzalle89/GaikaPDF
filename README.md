# GaikaPDF

<img src="icon128.png" width="72" alt="GaikaPDF app icon">

Free desktop PDF tools for Windows and macOS (Apple Silicon). Fast PDF and scan compression, accelerated parallel OCR, and efficient multi-page processing. Documents are processed locally; Microsoft Office is required for Office conversion.

[Українська](https://kzalle89.github.io/GaikaPDF/) · [English](https://kzalle89.github.io/GaikaPDF/en/) · [Deutsch](https://kzalle89.github.io/GaikaPDF/de/) · [Français](https://kzalle89.github.io/GaikaPDF/fr/) · [Español](https://kzalle89.github.io/GaikaPDF/es/)

[Download / Releases](https://github.com/kzalle89/GaikaPDF/releases) · [Microsoft Store](https://apps.microsoft.com/detail/9N05D6JJRQTH) · [Privacy](https://kzalle89.github.io/GaikaPDF/privacy.html)

## 2.1.1 (Windows and macOS) — direct downloads

- Native Rust desktop application; no embedded browser in 2.0.0.
- Batch PDF operations, parallel OCR, fast compression and document-photo scanning.
- **GPU acceleration on Windows:** compatible devices can accelerate document boundaries, perspective correction, whitening, orientation analysis and fast OCR (DirectML). Per-engine benchmarks select the fastest qualified route with manual choice and automatic CPU fallback. Mac uses CPU OCR and scanning.
- Live page preview, group reorder, cancelable background progress.
- Windows direct EXE; Apple Silicon macOS 15+. The previous release remains available for macOS 14.

[Windows EXE](https://github.com/kzalle89/GaikaPDF/releases/download/v2.1.1/GaikaPDF.exe) · [Mac DMG](https://github.com/kzalle89/GaikaPDF/releases/download/v2.1.1/GaikaPDF-M5.dmg) · [Windows release notes and checksums](https://github.com/kzalle89/GaikaPDF/releases/tag/v2.1.1) · [Mac release notes and checksums](https://github.com/kzalle89/GaikaPDF/releases/tag/v2.1.1)

GaikaPDF 2.1.0 adds balanced memory usage, background document analysis, automatic/manual engine selection, GPU OCR for compatible Windows hardware, hidden OCR replacement, boundary snapping, interactive watermark placement and batch PDF processing. GaikaPDF 2.1.1 updates PDF preview and rasterization, includes the new Studio icons, and improves GPU processing on compatible Windows hardware. The Mac version uses CPU for OCR and scanning; updates from 2.1.0 and 1.0.15 have been tested. Both direct downloads support signed updates; Store availability can differ.

## Screenshots — 2.0.0

![GaikaPDF tools in English](assets/en-home.webp)

![PDF Builder](assets/en-builder.webp)

### From a document photo to a scan

![Actual GaikaPDF 2.0.1 Windows document scanning: photo with detected corners on the left and the corrected document on the right](assets/scan-before-after.webp)

The comparison uses a fictional sample document, processed in the real desktop app. No cloud upload is required.

## Guides
- [Compress scanned PDF files offline](https://kzalle89.github.io/GaikaPDF/en/tools/compress-pdf/)
- [Merge PDF, Word, Excel and photos into one PDF](https://kzalle89.github.io/GaikaPDF/en/tools/merge-pdf/)
- [Make scanned PDFs searchable with OCR](https://kzalle89.github.io/GaikaPDF/en/tools/ocr-pdf/)
- [Extract selected pages from PDF files](https://kzalle89.github.io/GaikaPDF/en/tools/extract-pdf-pages/)
- [Automatically rotate PDF pages](https://kzalle89.github.io/GaikaPDF/en/tools/auto-rotate-pdf/)
- [Turn document photos into scanned PDFs](https://kzalle89.github.io/GaikaPDF/en/tools/photo-to-scan/)
- [Build and arrange PDFs with PDF Builder](https://kzalle89.github.io/GaikaPDF/en/tools/pdf-builder/)

The public website links to official builds. Help pages do not upload files or run PDF processing in the browser. The desktop application performs processing on the device.
