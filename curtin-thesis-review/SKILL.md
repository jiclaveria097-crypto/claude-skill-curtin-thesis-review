---
name: curtin-thesis-review
description: "Review and assess engineering thesis drafts against Curtin University ENGR6010 requirements. Use this skill whenever the user uploads or pastes a thesis (or thesis chapter/draft) and asks to review, check, assess, grade, mark, critique, or get feedback on it, especially for the WASM / Curtin Master of Professional Engineering thesis (ENGR6010 / ENGR6009 Professional Engineering Research Design Project). Also trigger when the user mentions the thesis rubric, thesis checklist, formatting compliance (margins, fonts, spacing, numbering), or asks how it would score, whether it is ready to submit, or what is missing from their thesis. Handles three layers - technical formatting compliance, rubric-based scoring with estimated marks per criterion, and prioritised improvement suggestions."
---

# Curtin ENGR6010 Thesis Review

Review an engineering thesis draft against the three official Curtin University ENGR6010 documents: the **structure template**, the **assessment rubric**, and the **technical formatting checklist**. Produce a structured assessment that tells the student where they stand, what would lose marks, and what to fix first.

## What this skill produces

A review with three layers, in this order:

1. **Rubric assessment** — score each of the 6 weighted criteria, with an estimated band (Excellent / Good / Unsatisfactory), a justified rationale, and an estimated overall mark out of 100.
2. **Structure & completeness check** — which required sections are present, missing, or thin, against the template.
3. **Technical formatting compliance** — the checklist items, marked as pass / fail / cannot-verify, with the most impactful fixes called out.

End with a **prioritised action list** (highest-impact fixes first), since the student's goal is to raise the mark before submission.

## Workflow

### Step 1 — Read the thesis

**The expected input is a `.docx` file** — this is the primary path and the only format where all three review layers (including the formatting checklist) can be fully delivered. Read it with `python-docx` AND inspect formatting (margins, font, spacing, numbering) programmatically. Always do both: read the content for the rubric/structure assessment, and extract formatting attributes for the checklist.

Fallback inputs:
- A `.pdf` file → read content; verify formatting only where visually evident (page numbering, fonts via metadata). Flag checklist items you cannot confirm as "cannot-verify". Mention that a `.docx` would allow a full formatting check.
- Pasted text or a partial chapter → assess content/rubric only; state clearly that formatting was not checked and that the assessment covers only the supplied portion.

Always read the whole document before assessing. Do not score from the abstract alone.

If the input is a partial draft (e.g. only the literature review), scope the review to what was supplied and say so explicitly — do not penalise missing chapters that the student did not claim to have finished.

### Step 2 — Assess against the rubric

Load `references/rubric.md` for the full criterion descriptors and band definitions. Score each criterion, weighted as below. For every criterion: state the band, give 2–4 sentences of evidence-based justification (quote or point to specific parts of the thesis), and note what would move it up a band.

| Criterion | Weight |
|---|---|
| Problem Definition and Literature Review | 20% |
| Methodology and Implementation | 20% |
| Innovation and Novelty | 15% |
| Results and Outcomes with Critical Evaluation | 25% |
| Conclusions, Recommendations, and Reflection | 10% |
| Structure and Technical Communication | 10% |

Compute the estimated overall mark as the weighted sum of the per-criterion midpoints (use the band midpoint unless evidence justifies the high or low end: Excellent ≈ 90, Good ≈ 65, Unsatisfactory ≈ 25, but adjust within band based on evidence).

Be honest and specific. A useful review identifies real weaknesses, not reassurance. Tie every judgment to something concrete in the text. Where the thesis builds on ENGR6009 (the rubric repeatedly rewards demonstrated extension/refinement from ENGR6009), check explicitly whether that growth is shown or merely asserted.

### Step 3 — Check structure & completeness

Load `references/structure.md` for the required section list. Mark each section: present / missing / thin. The most common gaps in this cohort are: scope and limitations, research questions stated separately from aims, validation of results against literature/benchmarks, lessons learned, and a project-management reflection. Call these out specifically if absent.

### Step 4 — Check technical formatting (if .docx)

Load `references/checklist.md` for the full list. For a `.docx`, verify programmatically where possible:
- Page size A4, margins (top 2.5, bottom 2.5, left 3.0, right 2.5 cm)
- Body font serif (e.g. Times New Roman), size 12, double-spaced, justified
- Headings sans-serif, numbered 1.0 / 1.1 / 1.1.1, chapters starting on a new page
- Australian spelling (sample-check common words: organise, analyse, behaviour, metre, etc.)
- Figure/table numbering and caption format (Figure 2.3: Title)
- Page numbering: roman numerals for front matter, arabic from Chapter 1

See `references/checklist.md` for a snippet to extract `.docx` formatting attributes. Report each item as pass / fail / cannot-verify. Do not invent a pass — if you could not check it, say so.

### Step 5 — Deliver

Default output is a structured report **in chat** using the template in `references/report_template.md`. Lead with the estimated overall mark and the per-criterion table, then structure/formatting, then the prioritised action list.

Offer at the end: "I can also produce this as a downloadable .docx report, or mark up your thesis with comments — want either?" Only build the .docx if the user asks (use the `docx` skill for that).

## Tone and standards

- Assess as a fair but rigorous examiner would. The student benefits from knowing the real gaps now, not after submission.
- Every criticism must be actionable: name the section, say what's wrong, say what "good" looks like.
- Do not pad with praise. A short note on genuine strengths is fine; do not manufacture them.
- Estimated marks are estimates — say so. The point is direction and priority, not a guaranteed grade.
- Use Australian spelling in the report itself (the thesis requires it).
