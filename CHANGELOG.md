# Changelog

**English** | [العربية](CHANGELOG.ar.md)

All notable changes to this repository, newest first.

## 2026-11-27 overhaul

A full review of the project. Each item below was checked against the code and data in this repository.

### What was wrong

- Python files were not importable as a package, so the app did not run from a clean checkout.
- Database connection settings were hard-coded.
- Seed data used personal names as users and a weak password (1234).
- A corrupt 1-byte Report.pdf and a VS Code temp file were committed.
- The report PDF had inaccuracies and its screenshots showed private details.

### What was fixed

- Repository renamed to hnu-secure-student-records-system.
- Sources moved into a flat src/ package so imports resolve.
- db.py reads connection settings from environment variables.
- Seed credentials replaced with neutral demo accounts and a documented demo password, easy to revert.
- Report inaccuracies corrected.

### What was removed

- The corrupt Report.pdf and the temp file.
- Personal-name seed users and the 1234 password.
- Private details in screenshots (cropped or redacted).

### What was added

- English and Arabic README with a language switch.
- docs/report.md and docs/report.ar.md, converted from the PDF.
- requirements.txt and .gitignore.

## Original version

Initial version (2026-02-22): Python source files, one SQL Server script, report PDF and project requirements uploaded in loose folders under an earlier repository name.
