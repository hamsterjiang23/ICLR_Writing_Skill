# Mathematics and Experiments

## M1: Prose around equations

For each key formula group, state the objects, assumptions, and purpose before displaying it. After the group, explain the terms' operational roles, applicable conditions, and what the result enables next. Text is the primary explanation, not a sequence of labels saying that a formula is given below. Group intermediate algebra rather than paraphrasing every line.

A proof restates its assumptions and target claim before algebra. Define every symbol before use. Distinguish exact identities, local approximations with their expansion point or regime, and deliberately chosen surrogate objectives. Do not promote a surrogate's useful behavior into a theorem about the original problem.

## M2: Mathematical consistency audit

Compare main text, algorithm, captions, notation table, and appendix for variable meanings, indices, distribution endpoints, sign conventions, masks, normalizers, coefficients, and stop-gradient boundaries. Keep a fixed base model distinct from a moving or averaged teacher when both exist. State what is frozen and what is differentiated.

For log-density ratios and KL expressions, state support and positivity assumptions. Distinguish forward and reverse objectives. Audit a claimed update direction by differentiating the final loss with respect to the stated parameters or logits. Do not silently exchange probability displacement, log-density contrast, and logit direction.

When a paper uses projections or controllers, verify regularization residuals, zero-benefit and zero-weight cases, denominator conditions, limiting behavior, and the assumptions of monotonicity or boundedness claims. Correct only what follows from existing definitions. Do not invent a controller, regularizer, or theoretical guarantee to complete a narrative.

If the implementation truncates support, distinguish full-vocabulary identities from the implemented gradient. Document normalization, residual mass, frozen selection, and the measured approximation regime. Probability retention is not, by itself, evidence of gradient-angle or acceptance-decision agreement. Test a gradient identity numerically on a small example when useful, including nonzero residual, zero residual, full support, and zero weight. Report unavailable diagnostics honestly.

## M3: Main text and appendix ownership

Keep complete final objectives, core definitions, key mechanisms, final losses, and an end-to-end algorithm in the main text. Include a short derivation when it reveals why the mechanism works. The main text should support implementation at a high level.

Move exhaustive decompositions, exact gradients, support and normalization details, edge cases, full projection proofs, ideal-to-surrogate steps, property proofs, and limiting cases to the appendix. Also place detailed settings, prompts, compute, data processing, extra ablations, sensitivity studies, complete curves, qualitative examples, and failures there.

Preserve the project's appendix structure and letters. Use coherent ownership for theory, experimental details, additional results, ablations, and qualitative analysis without assigning mandatory letters. Do not duplicate a derivation or use the appendix as unsorted overflow. Every appendix section states its purpose and the main-text statement it supports. A cross-reference says what the destination provides, not merely see Appendix X.

## M4: Experimental questions and evidence

Tie research questions to every claimed link in the mechanism. As relevant, test final quality, retained behavior, mechanism alternatives, selection behavior, stability, robustness across models and tasks, geometry or hyperparameters, and time and memory cost. These are questions to answer with evidence, not required new experiments without authorization.

Use claim, evidence, and boundary units. Name the exact figure or table, matched baseline, metric, evaluation window, and comparison. Keep prose conclusions qualitative, ranking-based, or trend-based instead of hardcoding specific table or figure values or per-dataset sample counts into body text, so tables and figures remain the single source of exact numbers while prose stays robust to data updates. Keep each single-topic subsection or each distinct `\paragraph` block in both main text and appendices to strictly one cohesive paragraph and defer exact split counts and full hyperparameters to appendix tables and configuration blocks. Distinguish final from best performance, individual runs from seed-level conclusions, and an observed failure from its proposed mechanism. Preserve confirmed negative findings and missing-result states. Do not explain a missing cell as proof of a failure mechanism without separate evidence.

Recompute averages and differences from the authoritative supplied results. State the aggregation unit, task set, weighting, denominator, and rounding policy. Distinguish macro averages from token-weighted means. Preserve precision during calculation and round only for reporting. Do not silently treat a missing result as zero or as a complete evaluation. If 0.6 and 0.8 are the only two observed scores among three tasks, 0.70 describes the two observed tasks, not the full suite. Propagate corrected values to the abstract, prose, tables, and captions in scope.

Do not infer causality from correlation alone. A small signed average can conceal cancellation and does not establish a property for each token or sample. A high weight does not establish causal importance. A single trace cannot establish stability across random seeds. State the actual statistic and the claim it can support. Preserve uncertainty using precise conditions rather than strengthening an unsupported conclusion.

## M5: Reproducibility and costs

Experimental appendices identify comparison purpose, fixed settings, observed data, and applicable scope. Include datasets and splits, models, baseline variants and citations, evaluation, sampling, training settings, prompts, hyperparameters, seeds, and data processing when available. Preserve raw prompts, code, JSON, and generated examples exactly unless changing those artifacts is explicitly requested.

Verify hardware scope and timing definitions against available materials. Specify device count, workload, whether timing covers a component or end-to-end execution, and memory units when recorded. Do not invent settings, resolve conflicting hardware by guesswork, or add overlapping timings as if they were disjoint. Report uncertainty or ask for the missing fact. Respect an explicit user instruction to leave a disputed fact unchanged and do not claim it was verified.

## M6: Completion questions

Do abstract, introduction, method, and results make the same central claim? Does each contribution have a defined mechanism and evaluation or a clearly labeled proof? Do appendix assumptions recover the main statement? Can the documented settings reproduce sampling, training, and evaluation? Are any empirical numbers, guarantees, or citations unsupported? Resolve or report these issues rather than concealing them in stylistic edits.

## M7: Equation compression and recovered space

Short definitions, auxiliary quantities, and simple update rules can be inline when requested or when they improve flow. Keep central objectives, key conclusions, and long expressions displayed. Integrate inline math into sentences that define the object, state its domain, and explain its role. Do not merely remove display delimiters.

Resolve user-mentioned equation numbers by content and stable labels against the PDF they saw. Earlier conversions can change current numbers. State the old/current mapping when useful. Before dropping a numbered display, search all active inputs, captions, algorithm steps, and appendices for its label. Replace callers with a precise section reference or definition and allow remaining numbers to update continuously.

For a requested single-line display, remove unnecessary `aligned` breaks and alignment markers, then check actual width at normal font size. Preserve mathematical symbols, conditions, and coefficients. Do not silently simplify the mathematics or shrink the font to make it fit.

Use recovered space for necessary interpretation of conditions, masks, interpolation, frozen quantities, surrogate terms, and edge cases. Verify every addition against existing derivations or implementation. Retain the distinction between a local proxy and a guaranteed improvement. Do not add repeated explanation merely to fill the page.

## M8: Metric naming across the paper

Use one display name per evaluation metric throughout prose, captions, tables, appendices, and embedded plot labels. For example, when the user chooses `avg@16`, replace equivalent display forms such as `acc/mean@16` or `mean@16` after checking that they denote the same metric. Preserve different metrics and task-aggregation labels rather than blindly replacing every occurrence of accuracy or mean.

Search both source files and extracted compiled-PDF text. Old names can live inside a figure PDF even when no TeX source match remains. Regenerate affected plots from their scripts and original data. Change display strings only, retaining raw logging keys and computation. In ordinary LaTeX text, `avg@16` prints the intended name directly; verify the rendered spelling rather than adding an unnecessary escape before `@`.
