# ENGR6010 Thesis — Technical Formatting Checklist

Verify each item. For a `.docx`, check programmatically (snippet below). For PDF/pasted text, mark items you cannot confirm as **cannot-verify** — never fake a pass.

## Checklist items

| Area | Item | Requirement |
|---|---|---|
| Overall | Spelling | **Australian** spelling (organise, analyse, behaviour, metre, colour, etc.) |
| Paper | Size | A4 |
| Paper | Colour | White |
| Margins | Top | 2.5 cm |
| Margins | Bottom | 2.5 cm |
| Margins | Left | 3 cm |
| Margins | Right | 2.5 cm |
| Body text | Font type | Serif (Times New Roman / Times). Only **one** font for body text. |
| Body text | Font size | 12 pt |
| Body text | Spacing | Double-spaced |
| Body text | Alignment | Justified |
| Body text | Indentation | No indenting of text |
| Body text | Heading gap rule | No content between X.x and X.x.1 (and between X.x.x and X.x.x.1) |
| Style | Person | Write in 3rd person |
| Style | Tense | Past tense for completed actions; present tense for time-invariant elements and published knowledge |
| Style | Abbreviations | Do not use English abbreviations (e.g. "don't", "it's") |
| Style | Acronyms | Spell out at first use, then acronym thereafter. If acronyms exceed ~1 page and are unusual, use a nomenclature list. |
| Source code | Font / size / spacing | Serif, 10 pt, single-spaced; indentation per language standard; supplied on flash drive |
| Headings | Font | Sans-serif (Arial / Helvetica) preferred, not essential |
| Headings | Size | 12 pt preferred |
| Headings | Spacing | Double-spaced |
| Headings | Alignment | Left-justified |
| Headings | Capitals | ALL CAPS for chapter title; normal case for the rest |
| Headings | Bold | Yes |
| Headings | Numbering | 1.0, 2.0 for chapters; 1.1, 1.2 for subchapters; 1.1.1 for sub-subchapters |
| Sub-headings | Indentation | 1 cm per sub-heading level |
| Chapters | Page break | Each chapter begins on a new page |
| Figures & Tables | Location | Preferably top of page |
| Figures & Tables | Alignment | Centred or right margin |
| Figures & Tables | Numbering | 1.1 = first item in Chapter 1; 2.3 = third item in Chapter 2 |
| Figures & Tables | Caption format | `Figure 2.3: Title (reference)` |
| Page numbers | Front matter | Roman numerals from after the intro letter until Chapter 1 |
| Page numbers | Body | Arabic 1..N from Chapter 1, including all appendices |
| Page numbers | Punctuation | None |
| Page numbers | Alignment | Centre |
| Page numbers | Margin | 1.5 cm from bottom edge |
| Appendices | Appendix 1 | Updated plan |
| Appendices | Appendix 2 | Directory structure of attached flash drive |

## Priority

When reporting, lead with the items that (a) are easy to verify and (b) most visibly signal non-compliance to an examiner: **margins, body font + size, double spacing, justification, heading numbering, Australian spelling, figure/table caption format, and the roman→arabic page-numbering switch.** The fine style rules (3rd person, tense, no English abbreviations) are worth a sample check but rarely fully machine-verifiable — sample a few paragraphs and report findings as indicative.

## .docx extraction snippet

```python
from docx import Document
from docx.shared import Cm, Pt

doc = Document("thesis.docx")

# Margins (first section)
sec = doc.sections[0]
print("Margins cm — top:", round(sec.top_margin.cm,2),
      "bottom:", round(sec.bottom_margin.cm,2),
      "left:", round(sec.left_margin.cm,2),
      "right:", round(sec.right_margin.cm,2))
print("Page size cm:", round(sec.page_width.cm,2), "x", round(sec.page_height.cm,2))  # A4 = 21.0 x 29.7

# Body font / size / spacing / alignment — sample the Normal style + first real paragraphs
normal = doc.styles["Normal"].font
print("Normal font:", normal.name, "size:", normal.size.pt if normal.size else "inherit")

from collections import Counter
fonts, sizes, aligns, spacings = Counter(), Counter(), Counter(), Counter()
for p in doc.paragraphs:
    if not p.text.strip():
        continue
    pf = p.paragraph_format
    aligns[str(pf.alignment)] += 1
    if pf.line_spacing is not None:
        spacings[round(pf.line_spacing,2)] += 1
    for r in p.runs:
        if r.font.name: fonts[r.font.name] += 1
        if r.font.size: sizes[r.font.size.pt] += 1
print("Top body fonts:", fonts.most_common(5))
print("Top body sizes:", sizes.most_common(5))
print("Alignments (WD_ALIGN_PARAGRAPH):", aligns.most_common())  # JUSTIFY = 3
print("Line spacings:", spacings.most_common())  # double = 2.0

# Heading numbering — check heading paragraphs
for p in doc.paragraphs:
    if p.style.name.startswith("Heading"):
        print(p.style.name, "|", p.text[:80])

# Australian-vs-US spelling quick scan
import re
text = "\n".join(p.text for p in doc.paragraphs).lower()
us_flags = ["organize","analyze","behavior","color","meter ","optimize","modeling","labeled","center "]
hits = {w: len(re.findall(rf"\b{re.escape(w.strip())}\b", text)) for w in us_flags}
print("Possible US spellings:", {k:v for k,v in hits.items() if v})
```

Interpret results against the table. `WD_ALIGN_PARAGRAPH.JUSTIFY` is value 3; double spacing is `line_spacing == 2.0`. Note that fonts/sizes may be inherited from the style rather than set on runs — if runs return nothing, fall back to the paragraph/style definitions before concluding "fail".
