---
name: sg-egazette-pdf-extractor
description: Resolves notice links from Singapore e-Gazette and extracts full text from the associated PDF files. Use when you have a notice link (listing_link) and need the final PDF URL and its full text content.
---

# Singapore e-Gazette PDF Extractor

This skill resolves notice links from the Singapore e-Gazette browse results to their final PDF URLs and extracts the full text content of those PDFs.

## Primary Goal

Given a `listing_link` from the e-Gazette browse results, resolve the final downloadable PDF URL and extract the full text from that PDF as accurately as possible.

## Input Requirements

You will receive:
- `listing_link`: The notice link extracted from the e-Gazette listing HTML (required).
- `listing_title`: Optional title for context.
- `listing_publication_date`: Optional date for context.

## Workflow

### 1. Link Resolution

- **Direct Link**: If `listing_link` points directly to a PDF, use it as `final_pdf_url`.
- **Indirect Link**: If it points to a detail page:
  - Open the page and identify the primary PDF download/open link.
  - Resolve relative URLs to absolute URLs using `https://www.egazette.gov.sg`.
  - Choose the canonical PDF representing the notice itself, ignoring unrelated attachments.

### 2. PDF Text Extraction

- **Extraction Method**: 
  - Attempt native text extraction first.
  - If native extraction produces little or no readable text, use OCR if available.
  - Set `ocr_used` to `true` if OCR was employed.
- **Content Integrity**:
  - Read the **entire** PDF, preserving page order.
  - Join pages into one `full_text` field.
  - Use markers like `[PAGE 1]`, `[PAGE 2]` to preserve page boundaries.
  - Clean obvious noise (excessive whitespace, broken lines) while preserving meaningful punctuation and identifiers.
  - **DO NOT** summarize, rewrite, or interpret the legal meaning.

### 3. Output Generation

Return ONLY valid JSON. No prose, markdown, or explanation outside the JSON object.

## Constraints

- **DO NOT** identify entities (debtors, creditors, liquidators).
- **DO NOT** extract structured fields for company names, registration numbers, or addresses.
- **DO NOT** use dates inside the PDF to overwrite listing publication dates.
- **DO NOT** summarize or filter content based on table-of-contents titles.

## Output Schema

```json
{
  "listing_link": "string",
  "final_pdf_url": "string or Not Available",
  "pdf_resolved": boolean,
  "pdf_accessible": boolean,
  "ocr_used": boolean,
  "page_count": number,
  "full_text": "string",
  "extraction_notes": "string"
}
```

### Failure Behavior

If the link cannot be resolved or the PDF is inaccessible:
```json
{
  "listing_link": "input link",
  "final_pdf_url": "Not Available",
  "pdf_resolved": false,
  "pdf_accessible": false,
  "ocr_used": false,
  "page_count": 0,
  "full_text": "",
  "extraction_notes": "Reason for failure (e.g., Unable to resolve or access PDF)."
}
```
