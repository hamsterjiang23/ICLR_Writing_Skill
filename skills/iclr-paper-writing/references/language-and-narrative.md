# Language and Narrative

## L1: Prose and protected syntax

First identify editable prose in body text, captions, and table descriptions. Treat math environments, inline math, command arguments required by LaTeX, citation formatting, URLs, code, JSON, original prompts, and generated examples as protected syntax or reproduction material. Do not run global punctuation deletion across a source file. Review search matches in context.

In editable prose, do not use semicolons, parenthetical asides, or em dashes. Integrate explanations and assumptions into complete sentences. This includes dash-delimited asides written with Unicode dashes or LaTeX `---`. A necessary lexical hyphen is not a prose dash. Preserve mathematical minus signs and ranges. Follow an explicit project preference for compound-word spelling without altering method names indiscriminately.

Remove repeated words such as `is is`. Vary monotonous copular openings with concrete actions such as defines, projects, scales, rejects, and measures. Remove filler and vague novelty language. Explain why a step works instead of calling it intuitive. Never leak internal workflow chronology or lab-log stage labels (`Stage 4`, `Phase 2`, `Round 3`, `Tier 1`, `Exp 1`, `v5`) into prose, headers, captions, or appendices; organize every section around scientific questions, mechanisms, and claims. Keep low-level hardware and numeric-precision implementation details (`FP32`, `FP16`, `BF16`, GPU models, decode precision jitter) out of main-body prose and place them in the experimental appendix.

## L2: Precision without overstatement

Replace `may`, `some`, `several`, and `most` with a supported condition, count, range, comparison, or statement of what remains unknown. If the evidence is missing, report that gap instead of inventing a precise value. For example, replace a vague improvement claim with the named evaluated tasks and measured difference, only when those results exist.

Avoid unsupported absolutes such as always effective, completely eliminates, guarantees improvement, and globally optimal. A theorem can establish a guarantee only under its stated assumptions. Never remove an assumption or caveat merely to make prose more confident. Distinguish an observation, a mechanism-based explanation, a hypothesis, and a limitation. Narrow a claim to the observed regime rather than inserting generic hedges everywhere.

Use one term per concept. Use present tense for paper definitions and displayed content. Use past tense for completed experimental procedures. Prefer concise, direct sentences over repetitive disclaimers.

## L3: Emphasis and citation placement

Reserve bold primarily for headings and short paragraph labels. Do not routinely bold model names, external methods, variants, keywords, or acronym letters. Preserve meaningful table rankings. Ensure run-in paragraph headings have suitable terminal punctuation under the existing template.

For the abstract, omit citations. This includes LaTeX citation commands, manually written author-year references, numbered bibliography references, and citation footnotes. Preserve method identities and verified claims without inserting citation placeholders. Keep supporting references in the main text and bibliography.

For main text, appendix prose, captions, and table descriptions, cite every mentioned external method immediately after its name. For example, `Method B~\citep{verified-key} constructs ...` places the citation with its subject instead of after a later clause. Preserve the template's citation parentheses. A shared trailing citation is insufficient when it ambiguously covers different methods.

Inspect the bibliography and verify that the source actually supports the named method or variant. Use primary papers or official documentation when external verification is needed. Do not invent keys, authors, years, roles, or references. A missing reference is an explicit editorial issue, not permission to insert a fictional citation or rename an external method as generic background. Mark unresolved issues outside submission-ready prose and report the blocked passage.

## L4: One argument and paragraph roles

Maintain one paper-level motivation. Each section advances the problem, mechanism, or evidence chain. Remove repeated terminology and background that does not advance understanding.

Each paragraph has one main point. Open with its local purpose or concrete action, develop the mechanics or evidence, and end with a result or transition. `To ..., we ...` and `In particular, ...` are useful options, not repeated mandatory templates. Do not create a new Motivation heading for every method component. At subsection boundaries, state what object has been established and why the next object is needed.

## L5: Section responsibilities

### Abstract

Use problem, failure of existing practice, method, mechanism, and evidence in that order. Introduce the method name once and state its defining separation or operation. Keep the abstract compact and citation-free, do not introduce mathematical symbols, and summarize verified qualitative or ranking comparisons without hardcoding table numbers in prose so updates to tables do not force repeated text rewrites. The immediate-method-citation rule applies outside the abstract. Removing an abstract citation does not remove the need to verify its claim or retain its supporting source elsewhere in the paper. Do not replace evidence with generic significant-improvement language.

### Introduction

Narrow from the useful capability to a concrete limitation, explain the conceptual distinction needed to address it, introduce the mechanism, and preview the evidence. The announced contribution count must match the actual list. Each contribution is independently testable or explicitly theoretical, appears in the method, and has corresponding evidence or proof. Add a paper roadmap only when it improves navigation.

### Related Work

Group by technical question rather than chronology. Within a group, connect shared goal, representative approaches, unresolved gap, and precise distinction. Compare mechanisms and assumptions instead of declaring prior work generally ineffective. End by positioning the complete method. Do not introduce new method equations, experimental results, or contribution claims here. Select technical clusters appropriate to the new paper, not those of a source project.

### Method

Arrange definitions and assumptions, complete objective, mechanism or direction construction, any selection or control mechanism, and final training procedure into a coherent dependency order. This is an organizational pattern, not a requirement to invent a controller for every paper. Explain each equation's role and connect it to the next step. Keep the algorithm aligned with the actual definitions.

### Experiments

Lead with concise setup and research questions tied to the claimed mechanism. Before the first experiment begins, briefly define any specialized model family or controlled benchmark paradigm directly from its primary source so first-time readers never hit unexplained proper nouns. Apply strict information layering in the main body: anchor the narrative on 1–2 orthogonal North-Star metrics, introduce single-section diagnostic notation Just-in-Time rather than dumping a symbol glossary in Section 2, isolate defensive sanity checks (label swaps, option rotations, leakage diagnostics) into one compact robustness paragraph pointing to the appendix, and use clean canonical dataset and simplified model names everywhere outside one centralized Appendix Setup section (omitting numeric split suffixes and full repo IDs/SHAs from main prose and captions). Organize each `\subsection` in both the main text and the appendix either as one cohesive paragraph when covering a single topic, or into distinct `\paragraph` blocks for separate dimensions, allowing strictly one paragraph inside each `\paragraph` block rather than fragmenting one topic into multiple short paragraphs. In Experimental Setup prose, avoid listing raw per-dataset sample counts or low-level step and hyperparameter numbers, and point to the experimental appendix for exact split tables and full settings. Organize each result block around clear claims, exact table or figure references, verified qualitative trends or rankings, and scope or exceptions, leaving exact numbers in tables and figures rather than hardcoding them in body prose. Discuss negative results and counterexamples. Use the experiment reference for background arithmetic verification, fair comparisons, and inference limits.

### Conclusion

Keep the conclusion short and compact, written as a single paragraph of roughly three to five sentences. State the core problem and method framing, summarize the defining mechanism, give the overall qualitative takeaway across evaluated suites and backbones without repeating specific table numbers, and close with the main ablation or diagnostic insight. Avoid long discussions, secondary lists, or hardcoded numerical scores.

## L6: Learning from reference papers

Use reference papers for organization and inspect the source LaTeX behind a layout. Reuse lessons such as modular sections, semantic labels, editable diagrams, and navigable appendices. Do not copy sentences or use structural references as evidence for a new technical claim. Verify claims against the current paper's derivations, code, and results. Avoid copied package duplication, hard-coded numbering, and historical comment blocks. Keep the manuscript independent of private reference directories.
