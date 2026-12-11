# DocuTide User Guide

## Start
Open DocuTide using a modern browser. Wait until the status indicator reports that the PDF engine is ready. The first load requires an internet connection to retrieve the PDF processing library.

## Use a tool
1. Choose one of the eight tool cards.
2. Add files by dropping them into the upload area or using Browse files.
3. Review the selected files and remove any that are not needed.
4. Set the options shown for that tool.
5. Select **Process and download**.

## Tool notes
- **Merge PDFs:** select at least two files; their displayed order is used.
- **Extract pages:** use comma-separated page numbers and ranges, for example `1,3-5`. Pages are exported in ascending order.
- **Rotate pages:** choose 90, 180 or 270 degrees. Leave the page field empty to rotate all pages.
- **Watermark:** enter text and opacity from 0.05 to 1.
- **Page numbers:** choose the first number; numbering continues on each page.
- **Images to PDF:** select JPG or PNG images. One image is placed on each PDF page.
- **Sign PDF:** draw with mouse, pen or touch, then export. This creates a visual signature image only.
- **Add text:** enter the text, font size and vertical position measured from the bottom edge in PDF points.

## Privacy and limitations
Documents are processed in browser memory and are not uploaded to a DocuTide server. The browser does contact the CDN to load PDF-Lib; the CDN receives normal connection metadata, not your document contents. This tool is not an existing-text PDF editor, OCR engine, Office converter or certified electronic-signature service. Encrypted, malformed or very large PDFs may fail.