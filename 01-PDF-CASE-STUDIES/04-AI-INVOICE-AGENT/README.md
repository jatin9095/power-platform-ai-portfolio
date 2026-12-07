# 04 - AI Invoice-to-Accounting Agent

Open [`case-study.pdf`](case-study.pdf) for the 7-slide case study.

A self-hosted LLM invoice agent that reads invoices (PDF, photo, email attachment), validates them against eight approval controls, auto-approves clean invoices and routes exceptions to a human reviewer, then exports a QuickBooks-style bill file with an audit trail.

- **Stack:** Python, FastAPI, SQLite, self-hosted LLM reader, Tesseract OCR, vanilla JavaScript interface
- **Controls:** totals, duplicates, VAT rate, known vendor, required fields, invoice date, approval limit, reader confidence
- **Tests:** 128/128 fields and 16/16 routing outcomes correct on synthetic invoices (rule-based baseline, not an LLM accuracy score)

All data is synthetic. Accounting handoff is file-based; live integration is a future extension.
