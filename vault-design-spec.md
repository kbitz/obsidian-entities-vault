# Entities Vault — Original Design Spec

> **Status**: Implemented. This was the original design spec that guided construction of the vault and the [obsidian-crypt](https://github.com/kbitz/obsidian-crypt) encryption plugin. Kept as a reference for design decisions and future development. Some details (folder names, frontmatter schema, plugin features) evolved during implementation — the [README](README.md) reflects current state.

## Summary

An Obsidian plugin that provides per-year lock/unlock encryption for tax document management across a multi-entity business structure. Documents (PDFs, scans, spreadsheets) are encrypted at rest when a tax year is "locked" and decrypted for active use when "unlocked." Markdown metadata files stay unencrypted always.

## Context

### Who this is for

Someone managing tax filings for multiple entities — a mix of LLCs, corps, trusts, and a personal return. Example structure:

| Entity Type | Tax Form | Notes |
|-------------|----------|-------|
| Individual (joint) | 1040 | Personal return — K-1s, Schedule C entities flow here |
| LLC (partnership) | 1065 | Issues K-1s to partners |
| Trust (irrevocable) | 1041 | Receives K-1s, may distribute or retain income |
| C-Corp (Delaware) | 1120 | Standalone corporate return |
| LLC (disregarded) | Schedule C | No separate return — on personal |
| DAF / Inactive | — | Reference only, no filing |

Each entity has its own documents (articles of organization, tax returns, K-1s, etc.). Partnership K-1s (potentially 20+) arrive late, so extensions are common.

### Threat model

This is **archival encryption**, not active-session security. Machines are secure and the vault syncs via Obsidian Sync (E2E encrypted). The goal is:

- Completed tax years are locked down — if someone gets access to your filesystem or Obsidian Sync account, they can't read prior-year tax docs
- Active year can be unlocked while gathering documents, then locked once filed
- Passphrase-based, simple and memorable

This is NOT about protecting against: live-session theft, key loggers, or nation-state actors. Keep the crypto solid but don't over-engineer the threat model.

### Tech environment

- macOS primary, also access from iOS (Obsidian mobile)
- Obsidian Sync for vault sync
- Comfortable with TypeScript, familiar with Obsidian plugin development patterns

## Vault Structure

```
EntitiesVault/
+-- _dashboard.md                  <- Bases-powered status overview
+-- _templates/
|   +-- entity.md                  <- Template for new entities
|   +-- return-{form}.md           <- Templates per form type
+-- Tax Returns/
|   +-- {year}/
|       +-- .vault-meta.json       <- Lock state + crypto metadata + file manifest
|       +-- {entity-slug}/
|           +-- {year} - {Entity} - Return.md  <- Master tracking doc (plaintext always)
|           +-- docs/
|               +-- {year}-{slug}-{doctype}-{detail}.pdf  <- Plaintext when unlocked
|               +-- {year}-{slug}-{doctype}-{detail}.pdf.enc  <- Encrypted when locked
+-- Entities/
|   +-- {Entity}.md                <- Permanent entity page
|   +-- docs/{slug}/               <- Formation/compliance docs (not year-specific)
```

### Rules

- **Markdown files (`.md`) are NEVER encrypted.** Entity metadata, return pages, dashboard, templates — all stay plaintext. They contain entity names and status info but no sensitive financial data.
- **Document files ARE encrypted when locked.** Target extensions: `.pdf`, `.csv`, `.xlsx`, `.xls`, `.png`, `.jpg`, `.jpeg`, `.heic`, `.tiff`
- When a year is **unlocked**, doc files are plaintext with their original extensions — Obsidian can preview PDFs natively.
- When a year is **locked**, doc files have `.enc` appended and contain ciphertext. The plaintext version is deleted.

## Plugin Features (v1)

> Implemented as [obsidian-crypt](https://github.com/kbitz/obsidian-crypt). The plugin was generalized — no tax-specific logic in the plugin itself.

### 1. Lock Folder

**Command palette:** "Crypt: Lock Folder"

**Flow:**
1. Show modal listing available folders (auto-detected from folders matching configurable pattern, default `/^\d{4}$/`)
2. User selects a folder
3. If already locked, show notice and abort
4. Prompt for passphrase (with confirmation field)
5. Derive encryption key from passphrase
6. Find all document files (by extension) under the folder recursively
7. Encrypt each file -> write `.enc` version -> delete plaintext
8. Update `.vault-meta.json` with state, salt, file manifest
9. Show completion notice

### 2. Unlock Folder

**Flow:**
1. Show modal listing locked folders only
2. Prompt for passphrase
3. Derive key from passphrase + stored salt
4. Decrypt each `.enc` file -> write plaintext -> delete `.enc`
5. Update `.vault-meta.json` state to "unlocked"
6. If decryption fails (wrong passphrase), abort cleanly — no partial state

### 3. Add File

**Flow:**
1. Open native file picker
2. Show modal: select folder -> select subfolder
3. Optional: tag document type
4. Copy file into target `docs/` folder
5. If folder is locked: encrypt the file immediately after copying
6. If unlocked: copy as plaintext
7. Update `.vault-meta.json` manifest

### 4. Status

Ribbon icon opens a status modal showing all managed folders and their lock state + document counts.

### 5. Settings

- **Scope pattern:** Regex matching folder names to manage (default: `^\d{4}$` for year folders)
- **Target extensions:** File types to encrypt (default: pdf, csv, xlsx, xls, png, jpg, jpeg, heic, tiff)
- **PBKDF2 iterations:** Default 100,000, configurable

## Cryptography

### Algorithm

- **Key derivation:** PBKDF2 with SHA-256, 100k iterations, 16-byte random salt (per folder)
- **Encryption:** AES-256-GCM (authenticated encryption)
- **Per-file:** Random 12-byte IV per file, stored in manifest
- **Implementation:** Web Crypto API (native in Electron/Node — no external dependencies)

### `.vault-meta.json` schema

```json
{
  "version": 1,
  "state": "locked",
  "salt": "<base64-encoded-16-byte-salt>",
  "pbkdf2_iterations": 100000,
  "locked_at": "2026-03-03T14:30:00Z",
  "files": {
    "entity-slug/docs/2025-slug-w2-employer.pdf.enc": {
      "original_name": "2025-slug-w2-employer.pdf",
      "iv": "<base64-encoded-12-byte-iv>",
      "added": "2026-02-15",
      "doc_type": "W-2",
      "entity": "entity-slug",
      "size_bytes": 245000
    }
  }
}
```

### Key security requirements

- **Passphrase is never stored.** Not on disk, not in Obsidian settings, not in `.vault-meta.json`.
- **Salt is stored** in `.vault-meta.json` — this is fine, salt is not secret.
- **IVs are stored** per-file in the manifest — also fine, IVs are not secret.
- **Wrong passphrase must fail cleanly.** AES-GCM authentication tag verification catches wrong passphrases. On failure: show error, don't modify any files, don't corrupt state.
- **Atomic operations.** If lock/unlock is interrupted midway, the plugin should be able to recover. Strategy: process files one at a time, update manifest after each successful file, track which files have been processed. On next run, detect partial state and offer to resume.

## Entity Metadata (Frontmatter)

Each entity page uses structured frontmatter:

```yaml
---
entity_name: "Example LLC"
entity_type: LLC
tax_treatment: partnership
state: NY
tax_form: 1065
ein: "xx-xxxxxxx"
status: active
---
```

## Templates

### Entity template

```markdown
---
entity_name: ""
entity_type: ""
tax_treatment: ""
state: ""
tax_form: ""
ein: ""
status: active
---

## Overview

## Ownership

## Returns

## Compliance

## Notes
```

## Out of Scope (v1)

- Auto-lock timer
- Per-entity locking (only per-folder)
- Changing passphrase for an already-locked folder (unlock with old, re-lock with new)
- PDF text extraction / FTS5 search

## Future Ideas (v2+)

- **Passphrase change:** Unlock -> re-lock with new passphrase
- **Integrity check:** Verify all files in manifest exist and decrypt successfully without fully decrypting
- **CPA export:** Generate a zip of all docs for a given entity or year, decrypted, ready to send
- **Document OCR:** On ingest, extract text from PDFs and store in a searchable index
- **Year scaffolding:** Command to create a new tax year folder structure with all entities pre-populated from templates
