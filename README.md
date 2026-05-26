# Curtin Thesis Review — Claude Code Skill

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that reviews and assesses engineering thesis drafts against **Curtin University ENGR6010** (Professional Engineering Research Design Project) requirements.

The skill produces a structured assessment in three layers:

1. **Rubric assessment** — scores each of the 6 weighted criteria (Problem Definition & Literature Review, Methodology & Implementation, Innovation & Novelty, Results & Critical Evaluation, Conclusions & Reflection, Structure & Technical Communication), with an estimated band and an overall mark out of 100.
2. **Structure & completeness check** — verifies required sections are present, missing, or thin (cover page, abstract, intro, lit review, methodology, results, discussion, conclusions, references, appendices, etc.).
3. **Technical formatting compliance** — checks A4 margins, body font/size, double spacing, justification, heading numbering, Australian spelling, figure/table caption format, page numbering, and more.

It ends with a **prioritised action list** so the student knows what to fix first to raise the mark before submission.

## What you get

- Estimated overall mark with per-criterion breakdown.
- Section-by-section completeness check.
- Programmatic formatting check (when input is a `.docx`).
- Concrete, actionable fixes — no padding, no manufactured praise.

## Inputs

- **`.docx`** (recommended) — enables full programmatic formatting check (margins, fonts, spacing, alignment, spelling).
- **`.pdf`** — content review + page-numbering / metadata check; other formatting items flagged as cannot-verify.
- **Pasted text or partial chapter** — content/rubric review only; formatting skipped.

## Install

Drop the `curtin-thesis-review/` directory into one of your Claude Code skills paths:

- **Personal (all projects):** `~/.claude/skills/`
- **Project-specific:** `<your-project>/.claude/skills/`

Resulting structure:

```
.claude/skills/curtin-thesis-review/
├── SKILL.md
└── references/
    ├── checklist.md
    ├── rubric.md
    ├── structure.md
    └── report_template.md
```

Claude Code will auto-discover the skill on next launch.

## Usage

Just upload or paste a thesis (or a chapter) and ask for a review. Example prompts:

- "Can you review my thesis against the Curtin rubric?"
- "How would this score? What's missing?"
- "Is this ready to submit for ENGR6010?"
- "Check the formatting compliance for my thesis."

Claude Code will load this skill automatically when the request matches.

## Files

| File | Purpose |
|---|---|
| `curtin-thesis-review/SKILL.md` | Skill manifest and workflow (entry point Claude reads first). |
| `references/rubric.md` | Full descriptors for the 6 weighted criteria and band definitions. |
| `references/structure.md` | Required section list and high-frequency gaps to check. |
| `references/checklist.md` | Technical formatting checklist + `python-docx` extraction snippet. |
| `references/report_template.md` | Output template for the in-chat review report. |

## Scope

Built for the WASM / Curtin Master of Professional Engineering thesis (ENGR6010 / ENGR6009). The rubric, checklist, and structure references are derived from the official Blackboard documents for the unit. Estimated marks are estimates — intended to direct revision priorities, not as a guaranteed grade.

## License

MIT — see [LICENSE](LICENSE).
