# DocuTide 1.0.1 — Test report

Date: 2026-12-11

## User acceptance checks
The owner reports that the public demo successfully generated downloadable PDFs for the Merge PDFs and Extract Pages workflows, and that the downloaded files opened successfully.

## Local checks completed
- JavaScript syntax validation (node --check).
- Chromium UI smoke test for tool selection, options, file selection, processing callbacks and download events. This test uses a deterministic PDF-Lib test double.
- Independent PDF fixture checks using pypdf and ReportLab for merge, extraction, rotation, watermark overlay, page-number overlay and image-to-PDF fixture generation.
- ZIP integrity and required-file checks.

## Not verified
- A complete end-to-end pass against the actual PDF-Lib 1.17.1 runtime for every tool in a clean browser.
- All image, signature and text-overlay edge cases across browsers and devices.
- Marketplace review or acceptance.

The UI smoke test double is not evidence that the actual PDF-Lib runtime was executed in the local test environment. Do not interpret these checks as a guarantee that every PDF or browser combination will work.
