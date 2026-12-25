---
name: iclr-paper-writing
description: Use when drafting, revising, or auditing an English ICLR-style research paper, its mathematical or experimental appendix, publication figures, or LaTeX submission package. Also use for widow words, inline equation compression, itemize or title-to-Abstract spacing, subplot readability, and consistent metric names.
---

# ICLR Paper Writing

Make one research argument precise, traceable, and readable. Prose carries the explanation. Equations and experiments support it. These are this skill's editorial conventions, not official ICLR rules.

## Scope and preparation

Follow the user's requested scope and the project's instructions. Preserve the target template, review anonymity, author edits, experimental values, stable labels, and appendix ownership unless explicitly asked to change them. Auditing does not authorize editing. Editing does not authorize publishing or rerunning experiments.

Read the manuscript entry point, target section, adjacent sections, and included files. Search existing symbols, labels, citations, and relevant results before changing them. For layout work, inspect the current compiled page.

## Read the relevant references before editing

| Task | Required reference |
| --- | --- |
| Any prose revision, abstract, introduction, related work | [Language and narrative](references/language-and-narrative.md) |
| Method, equations, proofs, results, numerical claims, appendices | [Mathematics and experiments](references/mathematics-and-experiments.md), plus language for prose |
| Figures, captions, tables, algorithms | [Figures and tables](references/figures-and-tables.md), plus language for prose and mathematics for claims |
| LaTeX changes, numbering, layout, compilation, submission packaging | [LaTeX and submission](references/latex-and-submission.md) |

## Reusable layout priorities

- Avoid very short final lines, including two words or a short phrase with math.
- Use inline formulas for compact definitions when appropriate, and update callers when numbering changes.
- Adjust list indentation, paragraph-label gaps, and title-to-Abstract whitespace locally.
- Spend recovered space on necessary explanation, not filler.
- Inspect figure text and subplot spacing at the final insertion size.
- Unify metric notation across prose, tables, appendices, and embedded plot text.
- Keep prose free of hardcoded table numbers and dataset sample counts, keep each experimental or appendix subsection (or each distinct `\paragraph` block) to one cohesive paragraph, and keep the conclusion short and single-paragraph.
- Never leak internal workflow or chronological stage labels (`Stage 4`, `Phase 2`, `Round 3`, `Exp 1`, `v5`) or main-body hardware/dtype clutter (`FP32`/`BF16`, GPU SKUs) into paper prose; organize by scientific question and centralize splits and low-level settings in the appendix.
- Enforce information layering (1–2 North-Star metrics, isolated Controls & Robustness summary, Just-in-Time definitions, one number per main-table cell) and symmetric multi-subtable grids (`\savebox` exact top/bottom alignment, uniform leading zeros, single-line appendix literature/notation tables, balanced 2–3 line rectangular captions).
- Keep two-column plots at full print-native `\textwidth` (upgrading sparse `1×2` spanning bars to cohesive `1×3` rows rather than shrinking width) with zero background gridlines and title-aligned rectangular top-strip legends, balance per-page floats (`1–2` per page, mixed figures and tables on main results pages), offload wide config-table model mappings to captions to maintain `0pt` Overfull `\hbox`, render two-column ACL/ARR appendix directories inside a single column (`\columnwidth`) with concise 2–4 word `RQ`-anchored single-line headings, and run a post-edit cross-page ripple check after every layout change.

Read T6–T7 for layout, M7–M8 for formulas and metrics, and F6 for subplot details.
Compile and inspect actual pages before claiming these checks passed.

## Working contract

Separate editable prose from protected mathematical, citation, code, and verbatim-prompt syntax before applying style rules. In prose, remove semicolons, parenthetical asides, and em dashes. Replace vague qualifiers with supported scope, not stronger claims. Keep the abstract citation-free. In main text, appendix prose, captions, and table descriptions, place verified citations immediately after external method names. Keep emphasis restrained. Keep prose claims qualitative and trend-based rather than hardcoding table or figure numbers or per-dataset sample counts, keep each single-topic subsection or distinct `\paragraph` block in both main text and appendices to one cohesive paragraph, and keep the conclusion brief and single-paragraph.

Connect each paragraph's purpose to the paper's single motivation. Explain objects and assumptions before key equations, then interpret the result and its next use. Distinguish identities, approximations, and chosen surrogates. Preserve uncertainty and missing results. Verify means, differences, and inference boundaries against supplied evidence. Audit pre-submission fairness before declaring results complete: include matched external-teacher or privileged-resource baselines when the strongest proposed variant uses stronger supervision, decouple view source from aggregation algorithm via matched-view scaling, report zero-leakage OOD checkpoint selection (in-domain selection or selection-free `Last`) alongside peaks, label strong baselines consistently across secondary-metric blocks without selective omission, report hindsight fixed-parameter and easy-vs-hard domain ablations transparently with recomputed bolding, and keep Appendix setup text and configuration tables synchronized whenever backbones change.

Deliver scientific figures as PDF at their final insertion size. Check labels, legends, annotations, and math in the compiled paper at 100% viewer zoom. A standalone export, a large source font, or a 200% preview does not establish readability.

## Verification and handoff

After substantive LaTeX edits, compile into a temporary directory and inspect affected pages. Check cross-references, bibliography, labels, numbering, overflow, and appendix navigation. For submission, compile an extracted dependency-only package and resolve same-basename TeX/PDF collisions without deleting required figures.

Report files changed, claims or arithmetic checked, tests actually run, and unresolved facts or warnings. Do not label a paper or figure verified when compilation or final-page inspection was unavailable. Deadline pressure does not supply missing evidence. Do not upload private material or publish without explicit authorization.
