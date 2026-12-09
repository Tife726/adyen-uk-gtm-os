# markitdown (install guide)

Open-source tool from Microsoft that converts PDFs, Word, PowerPoint, Excel and HTML into Markdown.
Repo: https://github.com/microsoft/markitdown (MIT licence)

## Why it is here

Adyen publishes long PDFs (annual report, half-year results, business updates). Converting a PDF to Markdown
locally and then grepping it costs far fewer tokens than pasting or fetching the whole document into the chat.

## Install

```bash
pip install 'markitdown[pdf]'
```

## Use

```bash
markitdown Adyen-Annual-Report-2025.pdf -o context/docs/research/raw/annual-report-2025.md
grep -n "Unified Commerce" context/docs/research/raw/annual-report-2025.md | head
```

Ask Claude Code: "Convert this PDF with markitdown, then grep it for [topic] instead of reading the whole file."

Keep raw conversions out of Git if they are large (add the folder to .gitignore).
