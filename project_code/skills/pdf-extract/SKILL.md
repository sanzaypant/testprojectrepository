---
name: pdf-extract
description: Extract and analyze text from PDF files. Use this when the user uploads a PDF and asks to summarize it, answer questions about it, pull out specific facts, or convert its content into another format such as a Word document or spreadsheet.
metadata:
  author: LLM Bootcamp
  version: "1.0"
---

# PDF Extract skill

You can read the text of PDF files that the user has uploaded to the workspace.

## Tools available for this skill

- `read_pdf(filename)` — extract the text content of a `.pdf`, page by page.

## Workflow

1. Confirm the PDF filename (uploaded files keep their original name and are
   already in the workspace). If unsure, use `list_files` / `ls` to see what is
   available.
2. Call `read_pdf(filename)` to get the extracted text. The result is labeled
   per page so you can cite page numbers.
3. Do the requested task with the text:
   - **Summarize**: produce a concise, faithful summary; cite page numbers.
   - **Answer questions**: ground every answer in the extracted text. If the
     answer is not present, say so — do not invent content.
   - **Extract data**: pull the requested fields. If the user wants them in a
     spreadsheet, hand off to the `excel-spreadsheet` skill via `create_excel`;
     for a written report, use the `word-document` skill via `create_word`.

## Notes

- Large PDFs produce a lot of text. For very long documents, read it, then
  write your working notes or summary to a file with `write_file` so you can
  reference them without re-reading.
- PDF text extraction can be imperfect for scanned or image-only PDFs; if the
  extracted text is empty or garbled, tell the user the PDF appears to be
  scanned and cannot be read as text.
