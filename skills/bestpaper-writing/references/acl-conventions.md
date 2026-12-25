# ACL / ARR Two-Column Conventions

Concrete layout, appendix-navigation, and visual-pacing rules specifically for **ACL / EMNLP / NAACL / ARR** two-column submissions (8-page main body + unlimited Limitations/Ethics, References, and Appendix).

---

## 1. Main-Body Page Budget & Page-9 Limitations

- **Strict 8.0-page main body**: Keep Sections 1–5 (including a concise 1-paragraph **Conclusion**) strictly inside Pages 1–8, aiming for both columns on Page 8 to terminate flush near the bottom margin with zero trailing lines spilling onto Page 9.
- **Page-9 Limitations & Ethics**: Under ARR/ACL rules, `Limitations` and `Ethics Statement` are mandatory and do not count against the 8-page main-body cap. Insert `\clearpage` immediately after Conclusion so `\section*{Limitations}` and `\section*{Ethics Statement}` open cleanly at the top of **Page 9** right before `\bibliography{...}`.
- **No implementation or dataset-count clutter in the main body**: Keep numeric precisions (`FP32`/`BF16`), hardware specs, commit SHAs, and exact dataset split counts ($N$) centralized in one Appendix Setup subsection (`Datasets, Models & Setup`), using clean canonical dataset and model names in main prose, figures, and tables.

---

## 2. Main-Body Figures & Mixed-Float Paging

- **Full-width `width=\textwidth` multi-panel figures (zero side margins)**: Never shrink a spanning `figure*` to `0.75–0.84\textwidth` just to save vertical space—doing so leaves empty white gutters on both left and right sides misaligned with captions and table rules. Instead, set the Matplotlib `figsize` directly to the native ACL textwidth (`6.32 in` wide × `1.24–1.38 in` tall), or upgrade a `1×2` spanning bar chart to a cohesive **`1×3` three-panel row**, and always include it at `width=\textwidth`.
- **Mixed figure+table main-body pages**: Avoid all-figure or all-table pages in the main body (`\setcounter{dbltopnumber}{2}`, `\setcounter{topnumber}{2}`). Pair curve/trend figures with compact tables (including side-by-side single-column figure + compact table composites via `capt-of`) so every main results page blends visuals, tables, and prose cleanly.
- **Grid-free, title-aligned legends & flush captions**: Remove background gridlines (`ax.grid(False)`), center subplot titles with rectangular `1×N` / `N×N` top legends aligned on the exact same horizontal center right below each title, and balance every caption to a tight 2–3 line rectangular block whose final line fills `≥ 70%` of the width.

---

## 3. Single-Column Appendix Directory (`\columnwidth`)

In two-column ACL appendices, **do NOT use a full-width `\twocolumn[...]` directory banner**: stretching short titles across the full `6.32 in` page width creates long, sparse leader-dot lines and wastes half a page before Appendix A starts.

Instead, render the **Appendix Directory inside a single column (`\columnwidth`)** at the top of the left column of the first Appendix page, letting Appendix A begin immediately below or in the right column:

1. **Preamble helper (`main.tex`, inside `\makeatletter ... \makeatother`)** — tighten section/subsection TOC indentation so every entry fits cleanly on a single line inside `\columnwidth` (`3.03 in`):
```latex
\let\ACLOrigAddContentsLine\addcontentsline
\newcommand{\disablemaintoc}{\renewcommand{\addcontentsline}[3]{}}
\newcommand{\enableappendixtoc}{\let\addcontentsline\ACLOrigAddContentsLine}
\newcommand{\printappendixtoc}{%
  \begingroup
  \renewcommand*\l@section[2]{%
    \ifnum \c@tocdepth >\z@
      \addpenalty\@secpenalty
      \addvspace{0.35em \@plus\p@}%
      \setlength\@tempdima{1.15em}%
      \begingroup
        \parindent \z@ \rightskip \@pnumwidth
        \parfillskip -\@pnumwidth
        \leavevmode \bfseries
        \advance\leftskip\@tempdima
        \hskip -\leftskip
        ##1\nobreak\hfil \nobreak\hb@xt@\@pnumwidth{\hss ##2}\par
      \endgroup
    \fi}%
  \renewcommand*\l@subsection{\@dottedtocline{2}{1.15em}{1.75em}}%
  \renewcommand*\@pnumwidth{1.35em}%
  \renewcommand*\@tocrmarg{1.8em}%
  \@starttoc{toc}%
  \endgroup
}
```
Call `\disablemaintoc` right after `\begin{document}` so only Appendix entries populate the `.toc`.

2. **Appendix directory file (`Appendix/Appendix_Menu.tex`)**:
```latex
\enableappendixtoc
\noindent{\large\bfseries Appendix Directory}
\par\vspace{0.2em}
\noindent\rule{\columnwidth}{0.6pt}
\par\vspace{0.15em}
\begingroup
\footnotesize
\renewcommand{\baselinestretch}{0.94}\selectfont
\setlength{\parskip}{0pt}
\hypersetup{linkcolor=AppRed,linktoc=all}
\printappendixtoc
\endgroup
\par\vspace{0.25em}
\noindent\rule{\columnwidth}{0.6pt}
\par\vspace{0.45em}
\label{app:menu}
```

---

## 4. Glance-Readable Appendix Headings (2–4 Words + RQ Anchors)

An ACL appendix is a **lookup reference**, not a prose essay—reviewers scan the Appendix Directory to jump straight to proofs, settings, or tables backing a specific claim. Verbose 7–10 word headings wrap across 2–3 lines in both the single-column directory and two-column section headers, hurting scannability.

Apply three strict naming rules:
1. **Hard 2–4 word budget (`≤ 28–32` characters)**: State the functional purpose directly with plain nouns and `&` (never filler words like *Complete*, *Comprehensive*, *Detailed Analysis of*, or *Across All Five Paradigms*).
   - *Bad*: `Controlled Exposure Setup and Four-Capability Evaluation Taxonomy`
   - *Good*: `Setup & Capability Taxonomy`
   - *Bad*: `Fold-Safe Confound Residualization for Linear and Nonlinear Probes`
   - *Good*: `Probe Residualization`
   - *Bad*: `Cross-Domain Benchmark Generalization Across 1.5B and 7B External Models`
   - *Good*: `RQ3: Cross-Domain & 7B`
2. **Explicit RQ anchors on empirical appendix sections**: Prefix experimental-detail subsections with the main-body research question they substantiate (e.g., `RQ1: Boundary & Base Controls`, `RQ2: Bias Split & CoT Verify`, `RQ3: Probes, MLPs & Transfer`, `RQ4: Lightweight Scoring & Merging`) so a reviewer can map every appendix subsection back to the main text in under one second.
3. **Single-line verification gate**: After compiling 3× `pdflatex`, visually inspect the rendered PNG of the Appendix Directory page to verify that **every single section and subsection entry fits on one crisp line** inside `\columnwidth` with zero wrapping and zero overfull boxes.

---

## 5. Compact Appendix Tables & Post-Edit Ripple Audit

- **One line per row** in extended literature-comparison and notation summary tables (`tabular*{\textwidth}` with `llll` / `lll` and `\multicolumn{N}{@{}l@{}}{\makebox[0pt][l]{...}}` for spanning group sub-headers so wide labels never crush left columns).
- **No section-ending `\FloatBarrier` walls**: Let appendix floats pack continuously without leaving half-empty pages; align side-by-side appendix tables via `\savebox{\subtabbox}` in counter order.
- **Post-edit ripple audit**: After any edit to headings, figures, or spacing, recompile (`pdflatex` → `bibtex` → `pdflatex` ×2), verify `0` errors / `0` warnings / `0` Overfull boxes, and visually inspect rendered PNGs of Page 8, Page 9, the Appendix Directory page, and the final Appendix page.
