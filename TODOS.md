# Entities Vault — Infrastructure TODOs

Vault design, structure, and tooling improvements. Not personal/tax-year-specific.

## Encryption Plugin (obsidian-crypt)

- [ ] Auto-lock timer — lock folders after configurable idle period
- [ ] Per-entity locking (currently per-folder only)
- [ ] Passphrase change for already-locked folders (unlock old -> re-lock new)
- [ ] Integrity check command — verify manifest against actual files without full decrypt

## Document Management

- [ ] Document OCR / full-text search for encrypted docs
- [ ] CPA export command — zip all docs for a given entity or year, decrypted, ready to send
- [ ] Year scaffolding command — create new tax year folder structure with all entities pre-populated from templates

## Vault Structure

- [ ] Real estate / asset tracking module — deeds, purchase agreements, property taxes, mortgages
- [ ] Refine Bases view templates after more usage
- [ ] Prior year archival template and workflow — standardized process for backfilling historical years
- [ ] Return template improvements — more form types, better defaults, conditional sections

## Ingest Skill

- [ ] Entity-aware PDF content extraction — better classification from PDF contents, not just filenames
- [ ] Batch mode — process large drops (20+ files) with progress tracking
- [ ] Duplicate detection — warn if a file with similar name/content already exists in target folder

## Documentation

- [ ] Getting started walkthrough — step-by-step guide with screenshots
- [ ] Video or GIF demos of key workflows (ingest, lock/unlock, dashboard)
- [ ] Example vault template (empty vault with structure + templates, ready to clone)
