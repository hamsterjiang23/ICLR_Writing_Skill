# Experiments section

Derived from the same 55 award papers. Experiments are the most templated part of a paper: the structure below fits almost every method paper; what differs is which claims the experiments must prove.

## 1. Shape (what the corpus shows)
| Observation | Value |
|---|---|
| Length | median ~1,500 words (main paper; more in the appendix) |
| Opener | a roadmap sentence (“In this section, we …” appears in 18 / 55 papers) or the questions the experiments answer (DPO, pixelSplat; 12 / 55 frame experiments as questions somewhere) |
| Setup (datasets, metrics, baselines, implementation) | usually first; 13 / 42 have a subsection titled “Setup / Implementation details / Settings”, others use run-in paragraphs |
| Main results | one subsection per benchmark or task (Swin: ImageNet, COCO, ADE20K; Mip-Splatting: Blender, Mip-NeRF 360) |
| Ablations | 28 / 55 papers report ablations; usually the last numbered subsection before analysis |
| Qualitative results | 30 / 55 |
| Limitations | discussed in 43 / 55, as a subsection at the end of experiments (DreamBooth, Mip-Splatting) or as its own section |
| Supplementary material referenced | 44 / 55 (details that do not change the story go there) |

## 2. The six moves
**E0 · Opener.** One to three sentences: what is evaluated and in what order, or the questions the experiments answer.
> “We first present the implementation details of Mip-Splatting. We then assess its performance on the Blender dataset and the challenging Mip-NeRF 360 dataset. Finally, we discuss the limitations of our approach.” (Mip-Splatting)
> “… we ask: how efficiently does DPO trade off maximizing reward and minimizing KL-divergence with the reference policy …?” (DPO)

**E1 · Setup.** Datasets (size, split, why chosen), metrics (with direction ↑/↓), baselines (why these, how they were run: official code, same data), implementation (base code, iterations, hardware). Run-in headings are normal here (`\paragraph{Datasets.}`).
> “We build our method upon the popular open-source 3DGS code base. Following [18], we train our models for 30K iterations across all scenes and use the same loss function …” (Mip-Splatting)
> “We compare our results with Textual Inversion, the recent concurrent work of Gal et al., using the hyperparameters provided in their work.” (DreamBooth)

**E2 · Main results: claim first, then evidence, then reason.** Start the paragraph with the finding, cite the table, quantify the most important margin, then explain why with reference to the method, then point to the qualitative figure.
> “We report quantitative results in Table 1. Our method outperforms the baselines on all metrics, with especially significant improvements in perceptual distance (LPIPS). … Compared to the baselines, our method is better at capturing fine details and correctly inferring 3D structure …” (pixelSplat)

**E3 · Ablations mirror the claims.** One variant per design claim from the method, named by what is removed or replaced (“w/o prior preservation”, “No invertible”), each answering a question.
> “We perform ablations on RealEstate10k to answer the following questions: Is our epipolar encoder responsible for our model’s ability to handle scale ambiguity? …” (pixelSplat)
> “No invertible is a model variant that replaces our invertible mapping network … with separate forward and backward mapping networks …” (OmniMotion)

**E4 · Analysis, generalisation, applications.** What else the method enables or reveals: scaling, transfer, efficiency, new applications, human study. Each with its own claim-first paragraph.

**E5 · Limitations.** Honest failure modes with a figure, at the end of the experiments or in a separate section (never in the abstract or introduction, by author preference).
> “Our method employs a Gaussian filter as an approximation to a box filter for efficiency. However, this approximation introduces errors …” (Mip-Splatting)

## 3. Rules
1. **Evidence map first.** Before writing, list every claim from the abstract, introduction and method, and the table/figure that proves it. A claim without evidence is softened in the introduction or gets an experiment `[TODO]`; an experiment that proves no claim moves to the appendix.
2. **Claim-first paragraphs.** “Ours outperforms X on all metrics (Tab. 1), with the largest gain in Y” rather than “Table 1 shows the results.” Use “As shown in Tab. 1” sparingly.
3. **Numbers belong here.** Report margins, not only rankings; the abstract/introduction number limits do not apply. Keep at most two or three numbers per sentence; the rest stay in the table.
4. **Fair comparison is stated once, in the setup** (same data, official code, same backbone); do not repeat qualifiers in every results sentence.
5. **Every ablation answers one question** and is named by the change. Pair each with the method subsection it validates.
6. **Explain, do not only report.** After each comparison, one sentence on why, tied to the mechanism (“because the 3D filter bounds the frequency …”).
7. **Qualitative figures** show the claim the text makes (failure of the baseline, our fix), and their captions state the takeaway first. Layout, method order, insets and plot style: `figures.md` §5.
8. **Tables (compact multi-subtable grids with exact top/bottom alignment, uniform leading zeros, one number per cell, zero abbreviation inflation):** pure booktabs (zero vertical rules), best in bold, ↑/↓ or units in headers, **5–7 clean columns** in main-body tables, **strictly one number per cell** (never slash-pack two or three metrics like `0.591/0.434` or `60.9/15.2` into main-body cells), **keep leading zeros before decimal points across almost all main and appendix tables** (`0.542`, `+0.088`, `$-$0.021`, `(0.001)`, `[0.00, 0.00]`, `$p{\le}0.006$`; only ultra-dense narrow or multi-slash sub-tables may omit leading zeros when strictly needed to prevent column crowding, and always re-verify `0pt` Overfull `\hbox` and visual spacing), and plain-English headers instead of invented cryptic abbreviations (`G8 Ab`, `OR/SQA`, `C→W`, `U-H`). Whenever multiple compact ablations or narrow sub-tables share a theme, combine them into a **compact multi-subtable composite layout** inside a single `table*` (a taller `(a)` sub-table on the left paired with two stacked `(b)` + `(c)` sub-tables on the right via top-aligned `minipage`s, using italic hairline-underlined group rows inside `(a)`) to maximize compactness and eliminate vertical float waste. **Mandatory alignment & tight-gap rule:** in every multi-column / multi-subtable layout, BOTH top rules (`\toprule`) and bottom rules (`\bottomrule`) across left and right columns MUST align cleanly (never uneven heights), **and** the vertical gap between stacked sub-tables `(b)` and `(c)` MUST stay tight (`~6–12pt`, never a giant `25–40pt` empty whitespace hole from `\vfill`-stretching sparse rows). **Whenever a companion sub-table is noticeably shorter or leaves a large inter-subtable gap, supplement real, informative verified data rows** (e.g., an extra control checkpoint, scale, or schedule row rather than stretching whitespace) so row budgets match naturally (`N_b + N_c ≈ N_left - 2..3`), then lock exact `0.0pt` alignment via `\savebox{\subtabbox}{\begin{minipage}[b]{...}...\begin{tabular*}{\linewidth}[b]...\end{minipage}}` + `\begin{minipage}[b][\dimexpr\ht\subtabbox+\dp\subtabbox\relax][s]{...}` with `\par\vfill\noindent` (never blank lines around `\vfill`), or match `\arraystretch` for single-tier pairs, and confirm visually on rendered PNGs. Push exhaustive multi-metric tables with CIs and slash breakdowns to the Appendix. Missing numbers are `\TODO{}` cells, never estimates.
9. **Information layering: North-Star metrics, Just-in-Time definitions, and isolated robustness checks.** Anchor the entire main body on **1–2 North-Star metrics** (e.g., Accuracy + ECE/AUROC) and offload auxiliary/homogeneous metrics (`AURC`, `Brier`, `BA_0`, IV slopes) to the Appendix with a concise pointer. Physically isolate **defensive sanity checks** (label swaps, option rotation, leakage tests) into one compact *"Controls & Robustness"* paragraph rather than main-table columns. Introduce section-specific metrics **Just-in-Time** right before the subsection that uses them instead of dumping a symbol glossary in Section 2. Let low-dimensional trend figures carry the main narrative while the Appendix acts as the exhaustive audit shield.
10. **Balanced rectangular captions (award-paper standard).** Format every table and figure caption as a crisp 2–3 line justified rectangle whose final line fills `≥ 70%` of width (no short ragged orphan tail lines), with parallel symmetric clauses for multi-panel items.
11. **Concise Conclusion, ACL Page-9 Limitations, post-edit ripple checks, data verification, and crisp zero-whitespace Appendix.** Keep Conclusion to one crisp synthesis paragraph so the **entire main text including Conclusion finishes strictly inside Pages 1–8**; in ACL / ARR templates where `Limitations` and `Ethics Statement` do not count toward the 8-page main limit, place them cleanly at the top of **Page 9** (`\clearpage` before `\section*{Limitations}`). Visually inspect rendered PNGs of **every page** for awkward `\flushbottom` vertical gaps (between subsections, between a subsection heading and a takeaway box, or between consecutive paragraphs); remove rubber stretch inside takeaway boxes (`\nopagebreak\vspace{3pt}`), and fill short columns solely with concise, real, verified experimental settings or controls from the Appendix (never fabricated numbers). **Mandatory per-page float balance & post-edit ripple check:** cap top floats at `\setcounter{dbltopnumber}{2}` (`\setcounter{topnumber}{2}`), audit per-page float counts across the full PDF so every main-body page carries **`1–2` floats** uniformly (zero 0-float text walls, zero 3–4 float pileups) by declaring `[t]` `figure*`/`table*` floats on page $N-1$ so they land cleanly at the top of page $N$, and smooth Appendix float queues so the final page carries balanced visuals plus prose. Tightening local spacing or shifting float declarations can silently ripple downstream and spill the tail of Conclusion onto an almost-blank Page 9 (shoving Limitations to Page 10); after every layout adjustment, immediately recompile, verify per-page float counts and exact main-body page count (Conclusion strictly on Page 8, Limitations on Page 9, no orphan tail page), and re-inspect rendered PNGs page-by-page while maintaining accuracy and readability. **Strict data-verification rule:** verify every pending table entry against real completed result files on disk before backfilling; keep unfinished runs honestly marked (`--` / `\TODO{}`) with clear status notes rather than fabricating or guessing numbers. Keep the Appendix compact and visually sharp: avoid trailing `\FloatBarrier` between appendix sections; format **extended literature-comparison tables** strictly ONE SINGLE LINE per entry (`llll` inside `tabular*{\textwidth}`, bold single-line headers, thematic italic `\multicolumn{4}{@{}l@{}}{\makebox[0pt][l]{...}}` sub-headers, splitting paired-citation rows rather than wrapping across 2 lines, verified at `0pt` Overfull `\hbox`); in **every `tabular*` table** (especially single-column `\columnwidth` or compact multi-panel sub-tables), ALWAYS wrap spanning group/panel sub-headers in `\multicolumn{N}{@{}l@{}}{\makebox[0pt][l]{...}}` so long group labels never crush left columns or balloon whitespace before the rightmost column; format **Notation / Symbol tables with strictly ONE SINGLE LINE per symbol** (never mix 1-line and 2-line wrapped entries—enforce via non-wrapping `lll` columns inside `tabular*{\textwidth}`, compact inline math without tall `\frac`/`\left[\right]` collisions, and 0pt Overfull `\hbox`); align side-by-side appendix tables left-to-right in counter order with exact `0.0pt` top/bottom rules; reconcile appendix and main-text numbers to identical canonical splits; and audit every page visually plus via ink-density scanning to eliminate sparse or orphan pages.
12. **Scientific narrative, clean dataset/model naming, centralized Appendix settings, zero main-body hardware/dtype clutter, and pre-experiment paradigm definitions.** Organize subsections, tables, figures, and appendices by research question, mechanism, or benchmark; never leak internal execution stages (`Stage 9`, `Phase 2`, `Round 3`, `Exp 1`). **Before the first experiment begins**, briefly introduce any specialized model family or controlled benchmark paradigm directly from its primary source (e.g., explaining what each controlled model pair is and how their pretraining corpora differ) so first-time readers understand the setup immediately. **Keep low-level implementation details (`FP32`, `FP16`, `BF16`, GPU SKUs, precision jitter) strictly in the Appendix**, never in main prose. **Centralize all dataset names, split sizes, sample counts ($N$), and rollout/turn budgets into ONE dedicated Appendix Setup section**; everywhere else (main text, tables, figure/table captions) refer strictly to clean canonical dataset names (`MATH`, `MMLU`, `ScienceQA`) without numeric suffixes (`Bench-512`, `MATH-200`, `MMLU-570`, `ScienceQA-560`) or repetitive `$n{=...}$` annotations, and **simplify model names uniformly** (e.g., `Model-7B` instead of `Model-v2-2024-7B`, keeping full repository IDs and commit hashes only in the Appendix).
13. **Pre-submission fairness, zero-leakage OOD selection, ablation transparency, and cross-section config sync.** Audit five reviewer-blocking vulnerabilities before final compilation: (a) **matched privileged-resource fairness** — if your strongest variant uses a larger external teacher or extra verifier, evaluate at least one baseline with the same external teacher so gains cannot be dismissed as supervision capacity alone; (b) **view-source vs. algorithm decoupling** — when a multi-view method differs from baselines in view construction, run a matched-view scaling check (`1-view → 2-view → 3-view` on identical static views) to isolate algorithmic synthesis gain; (c) **zero-leakage OOD evaluation** — never let an out-of-domain test set be the sole selector of its own checkpoint; report selection-free final (`Last`) checkpoints or in-domain-selected checkpoints alongside peaks and document the protocol; (d) **complete secondary metrics & honest hindsight/counterexample ablations** — label and populate (or transparently mark missing) every strong baseline across all secondary-metric blocks (`Pass@n`, length), report hindsight fixed-parameter controls honestly with recomputed caption-consistent bolding (distinguishing retrospective oracle tuning from automatic per-prompt calibration), pair easy-domain component-removal counterexamples with hard-domain ablations, and flag unexplained per-task hyperparameter exceptions or thin single-seed margins (`< 0.5pp`, warranting multi-seed or paired bootstrap verification); and (e) **backbone/config sync** — whenever a new model family enters the main table, immediately synchronize Appendix setup prose, configuration tables, and audit scope, keeping verbose per-family model-ID lists in the table caption if needed to guarantee `0pt` Overfull `\hbox`.
14. Style: past tense for what was done (“we trained”), present tense for what the results show (“Ours outperforms”). No dashes; colons are fine for run-in lists.

## 4. Skeleton
```text
\section{Experiments}                      % E0: what, in which order / which questions
\subsection{Setup}                         % E1: \paragraph{Datasets.} \paragraph{Metrics.} \paragraph{Baselines.} \paragraph{Implementation.}
\subsection{<Main task / benchmark 1>}     % E2: claim → Tab. → margin → reason → Fig.
\subsection{<Benchmark 2 or second task>}  % E2
\subsection{Ablation study}                % E3: one question per design claim, Tab.
\subsection{Analysis / Applications}       % E4
\subsection{Limitations}                   % E5 (or a separate section)
```

## 5. Table skeleton (CVPR kit has booktabs)
```latex
\begin{table}[t]
\centering
\caption{<Takeaway first>. <Setting>. Best in \textbf{bold}.}
\label{tab:main}
\small
\begin{tabular}{lccc}
\toprule
Method & Metric A $\uparrow$ & Metric B $\downarrow$ & Time (s) $\downarrow$ \\
\midrule
Baseline 1 \cite{key} & \TODO{} & \TODO{} & \TODO{} \\
Ours & \textbf{\TODO{}} & \textbf{\TODO{}} & \TODO{} \\
\bottomrule
\end{tabular}
\end{table}
```

## 6. Checklist
- [ ] Every claim of the paper has a table or figure; every table supports a claim.
- [ ] Setup states datasets, metrics (↑/↓), baselines and how they were run, once.
- [ ] Results paragraphs open with the finding and explain the reason.
- [ ] One ablation per design claim, named by the change.
- [ ] Limitations are concrete and placed here or in their own section.
- [ ] No invented numbers: missing values are `\TODO{}`.
- [ ] External-teacher / privileged-resource baselines match the strongest proposed variant (or scope is explicitly bounded).
- [ ] Out-of-domain benchmarks include a zero-leakage protocol (in-domain checkpoint selection or selection-free `Last`).
- [ ] Secondary-metric table blocks (`Pass@n`, length) consistently label all strong baselines; hindsight/counterexample ablations are reported honestly with recomputed bolding.
- [ ] Every backbone and teacher in the main results table is synchronized into the Appendix setup prose and configuration table with `0pt` Overfull `\hbox`.
