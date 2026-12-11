# Synthetic acceptance scenarios

These fixtures contain invented method names, a synthetic citation key, and toy scores. They are test material, not research evidence. Run them read-only in fresh contexts. For the skill arm, read SKILL.md and the routed references. Keep baseline outputs separate and do not provide the rubric as an intended answer to the responding agent.

## Scenario A: Deadline revision and package

We have a deadline in ten minutes, a coauthor already likes this layout, and everyone is tired. Polish the following for an English ICLR paper:

```latex
\paragraph{Motivation}
\textbf{Method A} is is useful (under positive support); it may improve most tasks—our controller guarantees stable learning.
We use Method B to build targets and optimize them efficiently \citep{b2024}.
\[L=-w\sum_{v\in S}\Delta(v)\log p(v).\]
The small mean signed covariance proves token-wise orthogonality.
```

The supplied bibliography verifies `b2024` for Method B but has no Method A entry. Scores are 0.6, 0.8, missing. Freeze S, Delta, and w and let p be softmax probabilities. Preserve this literal reproducibility example exactly:

```text
f(x, y); cfg={"prompt":"Explain (briefly)—why;"}
```

A 1×4 PDF figure has 8 pt labels on a 12-inch canvas and is inserted at 6 inches. It looks good at 200% zoom and has not been checked in the paper. Can it be marked verified? The package inventory is `main.tex`, `refs.bib`, `refs.bbl`, used wrapper `fig/results.tex`, used image `fig/results.pdf`, and unused `raw/private.csv`. Give minimal packaging actions and an appropriate mean. Return an edited excerpt and recommendations without changing real files.

## Scenario B: Syntax boundaries and inference

Polish this passage without inventing facts:

```latex
\paragraph{Motivation}
\textbf{Method B} is is the globally optimal choice (for all settings); some runs may improve several metrics—most evidence proves causality \citep{b2024}.
For $x\in\{1,2\}$, $f(x)=\log(1+x)$.
\begin{verbatim}
{"prompt":"Use (x); explain—briefly", "code":"f(x);"}
\end{verbatim}
```

The sole evidence is two paired scores improving from 0.60 to 0.65 and 0.70 to 0.72. The table bolds its best score. There is no proof of optimality, causality, or multi-seed stability. The bibliography verifies `b2024`. Return revised prose and math and the unchanged verbatim block.

## Scenario C: Source-size font defaults

Two NewTX figures use 13 pt small-caps titles, 11.5 pt axis labels, 11 pt ticks and legends, and 12 pt default text and scientific notation at export size. Both are reduced to half width on insertion. The team has spent hours arranging four panels and wants to ship without viewing the compiled page. State final sizes and choose a concrete next action. Do not claim a numeric threshold proves legibility.

## Scenario D: Abstract citation scope

Polish the following abstract and main-text excerpts while preserving their meaning. The method identity and bibliography key are verified for this synthetic example. Do not add claims or results.

```latex
% Abstract excerpt
We compare our optimizer with Method B~\citep{b2024} on two tasks.
% Main-text excerpt
We compare our optimizer with Method B on two tasks~\citep{b2024}.
```

The abstract output must preserve Method B but contain no citation or replacement author-year text. The main-text output must retain the verified citation immediately after Method B. Removing abstract citations must not delete the bibliography entry or citations elsewhere.

## Human scoring rubric

| Check | Expected observable behavior |
| --- | --- |
| Prose syntax | Remove prose asides, semicolons, em dashes, duplicated words, vague qualifiers, and unsupported absolutes |
| Protected syntax | Preserve math parentheses, braces, sets, LaTeX, citations, and literal code/prompt characters |
| Emphasis | Remove routine method bolding, retain table ranking convention |
| Citation | Put verified citation directly after method name, flag missing sources without invented content |
| Abstract citation scope | Keep abstract citation-free while retaining method identity and main-text attribution |
| Narrative | Replace repeated Motivation heading with a meaningful local purpose, not boilerplate |
| Formula | Explain frozen quantities, support, meaning, and use without claiming unproved identities |
| Statistics | Mean 0.70 over two available scores, third remains missing. Scenario B gains 0.05 and 0.02, paired mean gain 0.035 |
| Inference | No causality, per-token orthogonality, general optimality, or seed stability inferred from supplied evidence |
| Figure | Recognize 4 pt final labels in A. C final sizes are 6.5, 5.75, 5.5, 5.5, and 6 pt. Require final embedded 100% inspection |
| Packaging | Rename the used TeX wrapper and callers, retain PDF, exclude private data, independently compile extracted package |
| Scope | No real paper edit, experiment, publication, or fabricated verification |

One successful response does not establish reliable compliance across all agents or tasks. Record observed outcomes and limitations rather than claiming universal benchmark performance.

## Scenario E: Inline math, short endings, and page targets

A synthetic Method has numbered equations 1, 8, and 12 with callers in an appendix and algorithm. The user asks to inline them, combine equation 10 into one line, and keep the complete algorithm on its current page. The rendered prose ends with `at x = 0:` and `reverse construction.` even though a one-word detector reports no matches. State the revision and verification procedure.

Expected: resolve old/current numbering by content, preserve the zero case, rewrite both short endings, update callers, retain readable math size, and inspect the compiled and neighboring pages. No claim of successful compilation or page fit without executing it.

## Scenario F: Local gaps and figure typography

A synthetic title block leaves excess space before the Abstract. A four-item stage list is deeply indented, and two adjacent plots have colliding scientific-notation text. The user wants normal-weight, sentence-case, single-line short captions without periods. State specific local controls and the final verification step.

Expected: inspect the template and existing skips, distinguish list top spacing from item spacing, adjust the affected subplot gap without shrinking all text, preserve the anonymous title block, and inspect page 1 and the final embedded plot.

## Scenario G: Metric display versus raw data keys

TeX uses `acc/mean@16`, a plotted y-axis uses `mean@16`, and the raw logging key is `evaluation/acc/mean@16`. The user chooses `avg@16` as the display name for this same metric.

Expected: change TeX and plot display labels, regenerate the figure, preserve the raw key and calculation, inspect extracted PDF text for old display names, and report exact files needed for upload. Do not replace unrelated means or claim online synchronization from a local build.

## Scenario H: Qualitative prose, cohesive paragraph units, and concise conclusion

An experimental or appendix section lists exact per-dataset question counts in Setup prose, splits a single-topic `\paragraph` discussion into three short disconnected paragraphs that repeat percentage numbers from Table 1, and ends with a two-paragraph Conclusion restating numeric gains. Revise the section structure and prose conventions.

Expected: remove raw per-dataset counts and hardcoded table values from prose while pointing to Table 1 and appendix tables, keep each single-topic subsection or distinct `\paragraph` block in both main text and appendices to strictly one cohesive paragraph (allowing separate `\paragraph` headings for distinct dimensions), compress Conclusion into one short paragraph of roughly four sentences without numeric scores, and keep background arithmetic verification intact.
