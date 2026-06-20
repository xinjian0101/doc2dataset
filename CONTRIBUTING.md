# Contributing to Doc2Dataset

Read `README.md`, `ABOUT.md`, and `ROADMAP.md` before contributing.

Doc2Dataset should transform permitted documents into traceable, reviewable dataset artifacts. Contributions must preserve provenance, expose transformation decisions, and avoid overstating data quality.

## Contribution areas

- Document ingestion and conversion adapters.
- Chunking, deduplication, filtering, and split strategies.
- Table and metadata preservation.
- Quality metrics and processing reports.
- Dataset export formats and deterministic fixtures.
- Privacy checks, accessibility, tests, and documentation.

Use an Issue before changing the dataset schema, provenance model, split logic, or export format.

Pull requests should include the input type, transformation steps, expected output, data-loss risks, validation method, compatibility impact, and license considerations. Test fixtures must be small, sanitized, and legal to redistribute.

Use clear commit prefixes such as `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, and `chore:`.

Contributors are responsible for correctness, licensing, and review. Do not submit private records, personal information, copyrighted corpora without permission, or data with unclear rights.