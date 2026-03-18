# Markdown to PDF Pipeline

For generating CPA-ready PDFs from markdown files (organizer responses, summaries).

## Pipeline

1. **pandoc** converts markdown to standalone HTML with embedded CSS
2. **Python post-processor** classifies tables and wraps them in styled divs
3. **Browser print-to-PDF** (File → Print → Save as PDF, letter size, default margins)

## Step 1: Pandoc to HTML

Write the base CSS to a temp file (see below), then run:

```bash
pandoc "input.md" \
  -o /tmp/output.html \
  --standalone \
  --css=/tmp/print.css \
  --metadata title="" \
  --self-contained
```

`--self-contained` inlines the CSS so the HTML is portable. `--metadata title=""` suppresses the default title block.

## Step 2: Post-Process Tables

The raw pandoc HTML has plain `<table>` elements. The Python script below parses each table, classifies it by structure, and wraps it in a `<div class="table-wrap {type}">` so CSS can target each type differently.

### Table Types

| Type | Trigger | Layout |
|------|---------|--------|
| `qa-short` | 2-col, first header is Question/Field/Item, max answer length <= 20 chars | 85/15 fixed, answer col centered |
| `qa-mixed` | 2-col, longer answers (or default fallback) | 45/55 auto, both cols wrap |
| `data-numeric` | 3+ cols with `$` in any cell | Auto layout, non-first cols right-aligned, first col wraps |
| `data-info` | 3+ cols, no dollar signs | Auto layout, first col wraps, others nowrap |

### Python Script

```python
#!/usr/bin/env python3
"""Post-process pandoc HTML: classify tables and apply targeted CSS."""

import re
import sys
from html.parser import HTMLParser

html_path = sys.argv[1] if len(sys.argv) > 1 else "/tmp/output.html"

with open(html_path) as f:
    html = f.read()


class TableClassifier(HTMLParser):
    def __init__(self):
        super().__init__()
        self.tables = []
        self.in_table = False
        self.in_th = False
        self.in_td = False
        self.current_cell = ""
        self.current_row = []
        self.current_table_headers = []
        self.current_table_rows = []

    def handle_starttag(self, tag, attrs):
        if tag == "table":
            self.in_table = True
            self.current_table_headers = []
            self.current_table_rows = []
        elif tag == "th":
            self.in_th = True
            self.current_cell = ""
        elif tag == "td":
            self.in_td = True
            self.current_cell = ""
        elif tag == "tr":
            self.current_row = []

    def handle_endtag(self, tag):
        if tag == "table":
            self.in_table = False
            self.tables.append({
                "headers": self.current_table_headers,
                "rows": self.current_table_rows,
            })
        elif tag == "th":
            self.in_th = False
            self.current_table_headers.append(self.current_cell.strip())
        elif tag == "td":
            self.in_td = False
            self.current_row.append(self.current_cell.strip())
        elif tag == "tr" and self.current_row:
            self.current_table_rows.append(self.current_row)

    def handle_data(self, data):
        if self.in_th or self.in_td:
            self.current_cell += data


def classify_table(t):
    headers = t["headers"]
    rows = t["rows"]
    ncols = len(headers)

    if ncols == 2 and headers[0] in ("Question", "Field", "Item"):
        answer_vals = [r[1] if len(r) > 1 else "" for r in rows]
        max_answer = max((len(v) for v in answer_vals), default=0)
        if max_answer <= 20:
            return "qa-short"
        else:
            return "qa-mixed"
    elif ncols >= 3:
        all_vals = [v for r in rows for v in r]
        if any("$" in v for v in all_vals):
            return "data-numeric"
        else:
            return "data-info"
    else:
        return "qa-mixed"


parser = TableClassifier()
parser.feed(html)

# Wrap each <table> in a classified div
table_pattern = re.compile(r"<table[^>]*>.*?</table>", re.DOTALL)
matches = list(table_pattern.finditer(html))

assert len(matches) == len(parser.tables), (
    f"Found {len(matches)} tables in regex but {len(parser.tables)} parsed"
)

result = html
offset = 0
for i, match in enumerate(matches):
    cls = classify_table(parser.tables[i])
    start = match.start() + offset
    end = match.end() + offset
    original = result[start:end]
    replacement = f'<div class="table-wrap {cls}">{original}</div>'
    result = result[:start] + replacement + result[end:]
    offset += len(replacement) - len(original)

# Replace CSS with the full version including table-type rules
css = """
@page {
  size: letter;
  margin: 0.75in;
}

html { color: #1a1a1a; background-color: white; }

body {
  font-family: -apple-system, "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-size: 10pt;
  line-height: 1.35;
  max-width: none;
  margin: 0;
  padding: 0;
}

h1 { font-size: 15pt; border-bottom: 2pt solid #333; padding-bottom: 4pt; margin: 20pt 0 8pt; }
h2 { font-size: 12pt; border-bottom: 1pt solid #aaa; padding-bottom: 3pt; margin: 18pt 0 6pt; }
h3 { font-size: 10.5pt; margin: 12pt 0 4pt; }
p { margin: 4pt 0; }
ol, ul { margin: 4pt 0; padding-left: 20pt; }
li { margin: 2pt 0; }
hr { border: none; border-top: 1pt solid #ccc; margin: 14pt 0; }
blockquote { margin: 6pt 0; padding: 4pt 10pt; border-left: 3pt solid #bbb; color: #444; font-size: 9.5pt; }
del { color: #999; text-decoration: line-through; }
strong { font-weight: 600; }

/* === Base table styles === */
table {
  border-collapse: collapse;
  width: 100%;
  margin: 6pt 0;
  font-size: 9.5pt;
}
th, td {
  border: 1pt solid #aaa;
  padding: 3pt 6pt;
  text-align: left;
  vertical-align: top;
}
th {
  background-color: #f0f0f0;
  font-weight: 600;
}

/* === Q/A tables with short answers (No, Yes, N/A) === */
.qa-short table { table-layout: fixed; }
.qa-short th:first-child, .qa-short td:first-child { width: 85%; }
.qa-short th:last-child, .qa-short td:last-child { width: 15%; text-align: center; white-space: nowrap; }

/* === Q/A tables with mixed-length answers === */
.qa-mixed table { table-layout: auto; }
.qa-mixed th:first-child, .qa-mixed td:first-child { width: 45%; white-space: normal; }
.qa-mixed th:last-child, .qa-mixed td:last-child { width: 55%; white-space: normal; }

/* === Numeric data tables (wages, taxes, expenses) === */
.data-numeric table { table-layout: auto; }
.data-numeric td { white-space: nowrap; }
.data-numeric td:first-child { white-space: normal; }
.data-numeric td:not(:first-child), .data-numeric th:not(:first-child) { text-align: right; }

/* === Info tables (names, dates, etc.) === */
.data-info table { table-layout: auto; }
.data-info td { white-space: nowrap; }
.data-info td:first-child { white-space: normal; }

/* === Print === */
@media print {
  table { page-break-inside: avoid; }
  h2, h3 { page-break-after: avoid; }
  blockquote { page-break-inside: avoid; }
  .table-wrap { page-break-inside: avoid; }
}
"""

result = re.sub(r"<style>.*?</style>", f"<style>{css}</style>", result, flags=re.DOTALL)

with open(html_path, "w") as f:
    f.write(result)

for i, t in enumerate(parser.tables):
    cls = classify_table(t)
    print(f"Table {i:2d}: {cls:14s} | {len(t['headers'])} cols | {t['headers']}")
print("\nDone.")
```

Save as `_meta/postprocess-tables.py` or run inline via heredoc.

## Step 3: Browser Print-to-PDF

Open the post-processed HTML in a browser, then:
- File → Print (or Cmd+P)
- Destination: Save as PDF
- Layout: Portrait
- Paper size: Letter
- Margins: Default (the CSS `@page` rule handles margins)
- Uncheck headers/footers

## Notes

- The base CSS file (`/tmp/print.css`) is only needed for the initial pandoc run. The post-processor replaces it with the full version including table-type rules. A minimal base CSS works fine since it gets overwritten.
- `--self-contained` is deprecated in newer pandoc — use `--embed-resources` if pandoc complains.
- No LaTeX engine required. The browser's print engine handles all PDF rendering.
- Tested with pandoc 3.x on macOS.
