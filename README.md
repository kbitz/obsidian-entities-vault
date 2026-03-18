# Entities Vault — Obsidian for Tax Prep & Entity Management

An Obsidian vault system for managing annual tax filings across multiple entities (LLCs, corps, trusts, personal return). Designed for someone who coordinates with a CPA, files a few returns themselves, and needs to wrangle dozens of documents per year across a multi-entity structure.

## What It Does

- **Entity management**: Permanent pages for each legal entity (LLCs, corps, trusts, personal) with formation docs, EINs, compliance tracking
- **Return tracking**: Per-year return pages for each entity — document checklists, CPA summaries, open questions, status tracking
- **Document ingestion**: AI-powered Claude Code skill that classifies dropped documents (W-2s, K-1s, 1099s, etc.) and moves them to the right entity/year folder with standardized naming
- **Encryption at rest**: Per-folder encryption of binary documents via [obsidian-crypt](https://github.com/kbitz/obsidian-crypt) — markdown stays readable, PDFs and scans get locked
- **Task surfacing**: Tasks plugin queries that aggregate open items across all entities and returns into a single view
- **CPA workflow**: Markdown-to-PDF pipeline for generating print-ready organizer responses and summaries to send to your CPA
- **K-1 chain visualization**: Dashboard showing how income flows between entities (partnerships -> trusts -> personal return)
- **Estate planning**: Separate section for estate plan tracking, account inventory, and document management

## Vault Structure

```
_dashboard.md              Landing page: filing status, entity table, K-1 chain, critical path
_dashboard/                Bases views (.base files for frontmatter-driven tables)
_tasks.md                  Tasks plugin queries: doc gathering, entity returns, compliance
_ingest/                   Filesystem-only drop zone (Obsidian-ignored via .obsidianignore)
_ingest-log.md             Audit trail of all ingested documents
_templates/                Templates for entities and returns (1040, 1065, 1120, 1041)
_entities-vault-meta/      This repo — vault design docs, skills, and infrastructure TODOs
_meta/                     Personal reference docs (not committed to public repo)
Entities/                  Permanent entity pages
Entities/docs/{slug}/      Entity formation/compliance docs (not year-specific)
Tax Returns/
  {year}/{slug}/           Return page + docs/ folder per entity per year
Estate/                    Estate planning docs
```

### Two Types of Documents

1. **Entity docs** (`Entities/docs/{slug}/`): Formation documents, operating agreements, EIN letters, BOIRs, biennial filings — permanent, not tied to a tax year
2. **Year docs** (`Tax Returns/{year}/{slug}/docs/`): W-2s, 1099s, K-1s, filed returns, CPA correspondence — tied to a specific tax year

## Entity Pages

Each entity gets a permanent page in `Entities/` with structured frontmatter:

```yaml
---
entity_name: "Example LLC"
entity_type: LLC
tax_treatment: partnership
state: NY
tax_form: 1065
ein: "12-3456789"
status: active
---
```

The entity page holds permanent info (address, CPA, accounting method), notes, and links to all its return pages. Bases views on the dashboard query this frontmatter to build live tables.

### Entity Types Supported

| Type | Tax Form | Notes |
|------|----------|-------|
| Individual (joint) | 1040 | Personal return — K-1s, Schedule C entities flow here |
| LLC (partnership) | 1065 | Issues K-1s to partners |
| LLC (disregarded) | Schedule C | No separate return — tracked as section on personal return |
| C-Corp | 1120 | Standalone corporate return |
| Trust (irrevocable) | 1041 | Receives K-1s, may distribute or retain income |
| DAF / Inactive | — | Reference only, no filing |

## Return Pages

Each entity-year combination gets a return page: `Tax Returns/{year}/{slug}/{year} - {Entity} - Return.md`

Return pages are **master tracking documents** with:
- CPA summary (brief for your accountant — what's new, what changed)
- Document checklists (`- [ ]` tasks, surfaced by Tasks plugin)
- CPA organizer questions (for personal return)
- Open questions for CPA
- Submission checklist
- Status lifecycle via frontmatter: `in-progress` -> `submitted` -> `filed`

Templates exist for each form type (1040, 1065, 1120, 1041) with sensible defaults you customize per entity per year.

## Document Ingestion (`/ingest`)

The vault includes a Claude Code skill (`.claude/commands/ingest.md`) that automates document filing:

1. Drop files into `_ingest/` (PDFs, scans, whatever)
2. Run `/ingest` in Claude Code
3. The AI reads filenames (and PDF contents if ambiguous) to classify each document by year, entity, doc type, and detail
4. Presents a classification table for approval before moving anything
5. Moves files to the correct `docs/` folder with standardized names
6. Logs every move to `_ingest-log.md` for audit trail

A generic version of the skill is included in this repo at [`skills/ingest.md`](skills/ingest.md). To use it, copy it to your vault's `.claude/commands/` directory and customize the entity slug mapping and paths for your setup.

### Naming Convention

```
{year}-{entity-slug}-{doctype}-{detail}.{ext}
```

All lowercase, hyphens only. Examples:
- `2025-personal-w2-acme-corp.pdf`
- `2025-personal-k1-some-fund.pdf`
- `2025-personal-1099-composite-schwab.pdf`

The skill knows common doc types (w2, k1, 1099-int, 1099-div, 1099-b, 1099-nec, 1098, pl, schedule-h, return-completed, etc.) and which entities typically receive which documents.

## Encryption — obsidian-crypt

Binary document encryption is handled by [obsidian-crypt](https://github.com/kbitz/obsidian-crypt), a standalone Obsidian plugin. It provides per-folder encryption of binary files — markdown is never encrypted.

### Threat Model

This is **archival encryption**, not active-session security. The goal is that if someone accesses your filesystem or sync account, they can't read prior-year tax docs. Completed years get locked; the active year stays unlocked while you're gathering documents.

### How It Works

- **Passphrase-based**: PBKDF2 key derivation (100,000 iterations)
- **AES-GCM encryption**: Standard Web Crypto API — works on desktop and iOS
- **Per-folder scope**: Lock/unlock operates on year folders (pattern-matched, default `^\d{4}$`)
- **Metadata tracking**: `.vault-meta.json` in each folder stores salt, IVs, and file manifest
- **Passphrase never stored on disk**

### Commands

| Command | What It Does |
|---------|-------------|
| Crypt: Lock Folder | Encrypt all binary files in a year folder |
| Crypt: Unlock Folder | Decrypt with original passphrase |
| Crypt: Add File | Import a file into a year/entity docs/ folder |
| Crypt: Status | Overview of all year folders + lock state + doc counts |

See the [obsidian-crypt README](https://github.com/kbitz/obsidian-crypt) for full documentation, configuration, and installation instructions.

## Markdown to PDF Pipeline

For generating CPA-ready PDFs from markdown (organizer responses, summaries):

1. **pandoc** converts markdown -> standalone HTML with embedded CSS
2. **Python post-processor** classifies tables by structure (Q&A short, Q&A mixed, numeric data, info tables) and applies targeted CSS for each
3. **Browser print-to-PDF** (Cmd+P -> Save as PDF, letter size)

No LaTeX required — the browser's print engine handles all PDF rendering. Full pipeline details in [`md-to-pdf.md`](md-to-pdf.md).

## Plugins Used

| Plugin | Type | Purpose |
|--------|------|---------|
| [Bases](https://obsidian.md) | Core | Frontmatter-driven tables on dashboard |
| Templates | Core | Entity and return page templates |
| [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | Community | Checkbox queries — aggregates open items across vault |
| [obsidian-crypt](https://github.com/kbitz/obsidian-crypt) | Community | Per-folder binary file encryption |

## Task Aggregation

The `_tasks.md` page uses Tasks plugin queries to surface open items across the vault:

- **Document gathering**: All unchecked items on the personal return page, grouped by heading (W-2s, K-1s, 1099s, etc.)
- **Entity returns**: Open items across all entity return pages for the current year
- **Estate plan**: Tasks from the estate planning section
- **Entity compliance**: Outstanding compliance items (BOIRs, biennial filings, franchise tax) from entity pages

The dashboard also has a "Critical Path" query that filters to just the items blocking the personal return (K-1s, W-2s, 1099s).

## Filing Workflows

### CPA-Prepared Returns

1. Create return page from template for the year
2. Collect documents — check off items on the return page as they arrive
3. Fill out CPA organizer (personal return) in markdown -> convert to PDF
4. Write CPA summary on each return page
5. Submit package to CPA (organizer + summary + supporting docs)
6. Update status: `submitted` -> `filed` when CPA confirms

### Self-Filed Returns

For simple returns (e.g., zero-activity C-corp):
1. Generate filled PDF using pypdf with a field map
2. Print, sign, mail
3. Scan signed copy -> ingest back into vault
4. Update status to `filed`

## Design Decisions

- **Disregarded entities** (single-member LLCs taxed on personal return) don't get separate return pages — they're tracked as Schedule C sections on the personal return page. Their year docs go in the personal folder (slug in filename identifies the source). Entity formation docs still go in `Entities/docs/{slug}/`.
- **EINs in plaintext** in markdown — acceptable when vault sync is E2E encrypted and machines are physically secure. Adjust for your threat model.
- **`_ingest/` is Obsidian-ignored** — it's a filesystem-only drop zone so Obsidian doesn't index temp files.
- **Completed tasks stay checked** (`[x]`) rather than deleted — preserves history for building next year's template.
- **Return page naming** uses `{year} - {Entity} - Return.md` for good display in the Tasks plugin sidebar.
- **Entity docs vs year docs**: Formation/compliance docs -> `Entities/docs/{slug}/`. Tax year docs (W-2s, K-1s, returns) -> `Tax Returns/{year}/{slug}/docs/`.

## Getting Started

1. **Create the folder structure**: `_templates/`, `_meta/`, `Entities/`, `Entities/docs/`, `Tax Returns/`, `_ingest/`
2. **Set up `.obsidianignore`**: Add `_ingest/` so Obsidian doesn't index it
3. **Install plugins**: Tasks (community), optionally [obsidian-crypt](https://github.com/kbitz/obsidian-crypt)
4. **Create entity pages**: One per entity using the entity template, fill in permanent info
5. **Create return templates**: Customize the 1040/1065/1120/1041 templates for your entities
6. **Build the dashboard**: Create `_dashboard.md` with your entity table, filing status, and Tasks queries
7. **Set up ingest skill**: Copy `skills/ingest.md` to `.claude/commands/`, customize entity slugs and paths
8. **Start a tax year**: Create `Tax Returns/{year}/` and return pages from templates, begin collecting docs

## Requirements

- [Obsidian](https://obsidian.md) (desktop + mobile)
- [Tasks plugin](https://github.com/obsidian-tasks-group/obsidian-tasks) (community plugin)
- [Claude Code](https://claude.ai/claude-code) (for the `/ingest` skill)
- [pandoc](https://pandoc.org) (for markdown-to-PDF, optional)
- Python 3 (for table post-processor, optional)
