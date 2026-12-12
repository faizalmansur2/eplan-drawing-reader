# ePlan Drawing Reader

Open EPLAN `.zw1` project backups in the browser, without EPLAN.

- **Overview**: job number, customer, editors, dates and the EPLAN version needed to restore the backup.
- **Drawings check**: warns when the PDF stored in the backup is older than the last project change, or when there is no PDF at all.
- **Drawings**: searchable drawing PDFs with bookmarks and clickable cross-references.
- **Lists**: I/O lists and other spreadsheets, filterable, saveable as .xlsx.
- **Images** and **All files**: every file in the backup, saveable one by one or as a .zip.

For a backup split into parts (`.000.zw1`, `.001.zw1` …), select all the parts together.

## Privacy

The `.zw1` file is opened inside your browser and is never uploaded anywhere. No drawing or project data is stored in this repository.

## Limits

The schematics are shown from the PDFs stored in the backup. If a backup has no PDF, the drawings exist only in EPLAN's own database; ask the EPLAN owner to export a PDF and attach it to the project's `DOC` folder before making the backup.

## Libraries

Bundled in `lib/` so the tool works without access to public CDNs:

- [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174, Apache License 2.0 (`lib/LICENSE-pdfjs.txt`)
- [SheetJS Community Edition](https://sheetjs.com) 0.18.5, Apache License 2.0 (`lib/LICENSE-sheetjs.txt`)

---

Created by Faizal Mansur with AI.
