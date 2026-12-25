# Paper Writing Rules

Adapt this fragment to the active project and merge it into existing instructions. Do not replace project-specific rules, a target conference template, or the user's explicit choices with this fragment. These are editorial defaults, not official ICLR requirements.

## Scope and evidence

- Preserve the active version, English research-paper style, template, anonymity settings, author edits, experimental data, stable labels, and appendix ownership unless a task requests changes.
- Audit requests authorize inspection and reporting, not manuscript edits. Editing does not authorize new experiments, uploads, or public pushes.
- Read the manuscript entry point, target section, neighboring sections, and included files. Search symbols, labels, citations, and supporting results before editing. Inspect the current PDF for layout work.
- Use reference papers for organization, not as evidence for the current method. Inspect layout source, do not copy sentences, and avoid dependencies on private reference directories.

## Language and argument

- Paper prose does not use semicolons, parenthetical asides, or em dashes. Write important explanations as complete sentences.
- Identify protected regions before style edits. Preserve required mathematical parentheses, braces, sets, minus signs, LaTeX commands, citation formatting, code, JSON, URLs, original prompts, and generated examples. Never apply global punctuation deletion.
- Eliminate repeated wording such as `is is`. Prefer concrete verbs and one term per concept. Remove filler, unsupported novelty or intuitive-language claims, internal workflow stage labels (`Stage 4`, `Phase 2`, `Round 3`, `Exp 1`, `v5`), and low-level hardware/dtype clutter (`FP32`/`BF16`, GPU models) from main-body prose.
- Apply information layering in the main body: anchor on 1–2 North-Star metrics, introduce single-section diagnostic notation Just-in-Time, isolate defensive sanity checks into one compact robustness paragraph, define specialized model families or paradigms before the first experiment, and centralize exact dataset split counts and full model repo IDs in one Appendix Setup section.
- Replace `may`, `some`, `several`, and `most` with supported conditions, scope, counts, or comparisons. Do not invent specificity when evidence is absent.
- Avoid unsupported absolutes. Preserve assumptions, uncertainty, negative findings, and limitations. Distinguish observed facts, mechanism explanations, hypotheses, and guarantees proved under stated assumptions.
- Use bold primarily for headings and short paragraph labels, not routine model, method, variant, keyword, or acronym emphasis. Preserve meaningful table-ranking marks.
- Keep the abstract citation-free. In main text, appendix prose, captions, and table descriptions, cite every external method immediately after its name. Verify bibliography entries and source support. Do not invent citation keys.
- Use present tense for paper content and past tense for completed experiments.
- Maintain one paper-level motivation. Each paragraph advances one local purpose with concrete actions, evidence, and a result or transition. Do not repeat Motivation headings. Use purpose-led openings without mechanically repeating a template.
- Abstract: problem, existing-practice limitation, method, mechanism, verified evidence. Introduce the method name once, do not introduce mathematical symbols, and state verified qualitative or ranking comparisons without hardcoding specific table numbers. Do not include citation commands, author-year references, numbered bibliography references, or citation footnotes. Keep method names and claims intact and retain supporting references in the main text and bibliography.
- Introduction: narrow to the research gap and mechanism. Keep the announced contribution count consistent and each contribution testable or explicitly theoretical.
- Related Work: organize by technical question and compare assumptions and mechanisms. End with a precise distinction, without new method equations, results, or contribution claims.
- Method: connect definitions, objectives, mechanisms, any controller, and the final training procedure. Experiments and appendices: keep each single-topic subsection or each distinct `\paragraph` block to strictly one cohesive paragraph rather than fragmenting one topic into multiple short paragraphs, omit raw per-dataset sample counts and hardcoded table or figure values from body prose while deferring exact splits and numbers to tables, figures, and appendix reference tables, and present claim, exact table or figure pointer, verified qualitative comparison, and scope, including negative results. Conclusion: keep it brief as a single compact paragraph without repeating specific numeric scores.

## Mathematics, results, and appendix

- Prose is primary. Before key formulas, state objects, assumptions, and purpose. After them, explain meaning, conditions, and downstream use. Group intermediate algebra.
- Distinguish exact identities, local approximations, and chosen surrogates. Define symbols before use and audit signs by differentiation when relevant.
- Check support, stop-gradient boundaries, masks, normalizers, and coefficients across method, algorithm, captions, notation, and proofs. Do not confuse probability displacement, log-density contrast, and logit updates.
- Recompute means and differences from authoritative results with explicit aggregation and rounding. Preserve missing values and update dependent prose in scope. Do not invent experimental settings or theory.
- Correlations, signed means, or large weights do not establish causality, per-sample properties, or cross-seed stability. Verify compute scope and timing definitions without adding overlapping component times.
- Run pre-submission fairness and transparency audits: match external-teacher or privileged-resource baselines to the strongest proposed variant, decouple multi-view aggregation algorithm from view source via matched-view scaling (`1→2→3` views), pair out-of-domain peaks with zero-leakage checkpoint selection (in-domain selection or selection-free `Last`), label strong baselines consistently across secondary-metric blocks without selective omission, report hindsight fixed-parameter controls and easy-vs-hard domain ablations transparently with recomputed bolding, verify every backfilled table cell against disk receipts, and synchronize Appendix setup text and configuration tables whenever main-table backbones change.
- Keep core definitions, complete objectives, key intuition, and the end-to-end algorithm in the main text. Put full proofs, support details, settings, extra results, and limitations in a coherent appendix.
- Preserve existing appendix letters. Maintain a linked appendix-only contents page listing every section and subsection with page numbers; in two-column ACL/ARR templates, render the Appendix Directory inside a single `\columnwidth` column with compact `\@dottedtocline` indentation (never a full-width `\twocolumn[...]` banner) and keep Appendix headings strictly 2–4 functional words with `RQ1:`–`RQ4:` anchors so every directory entry fits cleanly on one line. State each section's purpose and main-text connection. Proofs restate assumptions and target claims, and experimental sections explain fixed settings.
- Use stable semantic labels, continuous main equation numbers, and section-prefixed appendix equations where compatible. Number key definitions and conclusions rather than every algebra line. Explain what an appendix reference provides.

## Figures and algorithms

- Deliver scientific figures as PDF with vector plot elements and embedded fonts. Design for final insertion dimensions.
- In the compiled paper PDF at 100% viewer zoom, all tick labels, legends, titles, annotations, and mathematical text must be readable without extra magnification. Inspect the embedded figure, not just the source export.
- NewTX plotting baseline at original export size: panel titles 13 pt in normal weight and sentence case, axis labels 11.5 pt, ticks and legends 11 pt, default text and scientific-notation annotations 12 pt. Use NewTX Text and NewTX Math for matching manuscripts. These source sizes scale after insertion and do not replace the final-size check.
- Do not shrink fonts to force a multi-panel figure to fit. Reorganize, shorten labels, enlarge, or split. Keep fonts and task or method colors consistent, with line styles or markers aiding distinction.
- Main figures explain the mechanism or central evidence. Method diagrams expose data flow and frozen quantities. Do not reuse known-invalid assets.
- Captions define comparison purpose, settings, variants, metrics, improvement direction, smoothing, missingness, and uncertainty where available, formatted as balanced 2–3 line justified rectangular blocks (final line filling roughly 70%+ of width, symmetric `(a)`/`(b)` clauses). Tables use matched settings, units, arrows, uniform leading zeros, one number per main-body cell, and verified rankings, distinguishing best from final results; pack related compact sub-tables into top/bottom-aligned multi-subtable grids (`\savebox`), wrap `tabular*` group sub-headers in `\makebox[0pt][l]`, keep appendix literature/notation tables single-line per entry, and offload verbose config-table model-ID lists into captions to preserve `0pt` Overfull `\hbox`.
- Render two-column plots at full print-native `\textwidth` (adjusting `figsize` height or upgrading a sparse `1×2` spanning bar chart to a cohesive `1×3` row rather than shrinking width), remove background gridlines except minimal semantic reference lines, place title-aligned rectangular (`1×N`/`N×N`) top-strip legends beneath subplot titles without occluding data, and prefer overview-first Figure 1 plus mixed figure+table main results pages.
- Keep dense tables and complete curves in the appendix. Place algorithms near their discussion, declare inputs and outputs before steps, and use a Return when a value is returned. Match all steps to the prose and use LaTeX syntax, not Markdown fences inside algorithms.

## Verification and delivery

- Compile substantive LaTeX edits with `latexmk -pdf` into a temporary directory and resolve references. Check missing files, undefined citations and references, duplicate labels, overflow, stale symbols, duplicated proofs, and numbering.
- Inspect affected pages, long formulas, tables, algorithms, prompt boxes, captions, floats, whitespace, and appendix links. Preserve `hidelinks` when requested without disabling hyperlinks.
- For authorized arXiv packaging, include only necessary dependencies and licensed resources. Resolve same-basename TeX/PDF collisions by renaming wrappers and updating callers, not deleting required images. Check case-insensitive basenames across directories.
- Compile an extracted source package independently. Do not ship private data, credentials, backups, or unrelated files.
- Report modified files, checks actually performed, unverified facts, and remaining warnings. Never call a paper, plot, or package verified on the basis of an unrun check.

## Layout refinement

- Treat one-word, two-word, and short math-containing paragraph endings as visual review candidates. Rewrite locally without losing conditions, then compile and inspect again.
- Consider inline math for short definitions and auxiliary rules. Keep key displays readable and update all references when removing equation numbers.
- Tune `itemize` indentation and vertical spacing locally. Inspect title-to-Abstract and run-in heading gaps without globally modifying the template or shrinking fonts.
- Use recovered space for necessary explanation rather than padding. Track explicit page targets for figures and the complete algorithm.
- Use readable serif figure text, normal-weight sentence-case short panel captions, and balanced subplot gaps. Keep axes visible when removing grids and check numeric annotations for clipping.
- Unify metric display names across prose, tables, appendices, and embedded graphics, preserving raw logging keys and data. Cap wide top floats (`dbltopnumber=2`) for even `1–2` floats/page pacing, make late main-body edits line-budget-neutral (keeping Conclusion inside Page 8 and ACL Limitations on Page 9), and run a post-edit cross-page ripple check after every layout change. Compilation alone does not verify final-page layout.
