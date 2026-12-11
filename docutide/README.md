# DocuTide 1.0.1 — PDF Toolkit

DocuTide is a static, browser-based PDF utility. It requires no database, account system, PHP runtime, application server or API keys.

## Included tools
1. Merge PDF files in selection order.
2. Extract selected pages (for example, 1,3-5).
3. Rotate all or selected pages by 90°, 180° or 270°.
4. Add an adjustable-opacity text watermark.
5. Add centered page numbers.
6. Convert JPG and PNG images into a PDF.
7. Insert a drawn visual signature.
8. Add a text overlay to each page.

## Requirements
- A modern browser with JavaScript enabled.
- Internet access to load PDF-Lib 1.17.1 from jsDelivr, with unpkg fallback.
- HTTPS hosting recommended.

## Install
Upload the complete folder to a static HTTPS host, preserving assets/ and docs/. Open index.html and wait for “PDF engine ready”.

## Privacy
Documents are processed in the browser and are not uploaded to a DocuTide backend. The browser requests the PDF-Lib script from a public CDN; the CDN receives normal connection metadata, but not the selected documents.

## Limitations
No existing-text editing, OCR, Office conversion, certified e-signature, cloud storage, accounts, subscriptions, server APIs or multi-user features. The signature is a visual drawing only. Encrypted, malformed or very large PDFs may fail. JPG and PNG are supported for image conversion.

See docs/USER-GUIDE.md, docs/INSTALLATION.md and THIRD-PARTY-NOTICES.md.
