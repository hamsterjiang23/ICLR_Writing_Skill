# LaTeX and Submission Checks

## T1: Before editing

Read the project instructions, manuscript entry point, target section, adjacent sections, and included files. Identify the active version and preserve the template, anonymity or author settings, existing experimental results, unrelated edits, and backups. Search with `rg` for existing labels, symbols, citations, and file callers before introducing replacements. Inspect the current compiled page for layout or long-equation changes. Do not turn a targeted revision into a manuscript restructuring without authorization.

Treat reference manuscripts as structural examples, not runtime dependencies. Inspect the source of a useful layout and implement it in the active manuscript. Avoid copied duplicate imports, manual section numbers, and commented historical blocks.

## T2: Numbering and appendix navigation

Use continuous ordinary equation numbering in the main text under the target template. After `\appendix`, section-prefixed equation numbering can be implemented with `\numberwithin{equation}{section}` where compatible. Preserve existing stable labels. Use semantic labels such as `eq:main-*` and `eq:app-*` for new equations when consistent with the project.

Number definitions, key identities, and conclusions. Group routine algebra in an `align` block or leave it unnumbered. Do not hard-code section or equation numbers into prose.

Maintain an appendix-only contents page immediately after the appendix begins. Include every appendix section and subsection with links and page numbers. In two-column templates such as ACL or ARR, render the appendix directory inside a single column (`\columnwidth`) with tightened `\@dottedtocline` indentation rather than a full-width `\twocolumn[...]` banner, and keep every appendix `\section` and `\subsection` heading strictly 2–4 functional words (prefixing empirical subsections with `RQ1:`–`RQ4:` anchors) so every directory entry fits cleanly on one line without wrapping. Preserve the existing ownership and letters, and synchronize heading changes with the contents. Confirm the actual project's theory and experimental-detail sections retain their intended positions rather than imposing fixed A/B letters. Follow an explicit user or target-template instruction if it requires a different navigation convention, and report that conflict rather than silently treating this check as optional.

## T3: Build and visual validation

After substantive LaTeX edits, compile from the paper directory into a fresh temporary output directory, for example:

```sh
paper_build_dir=$(mktemp -d)
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir="$paper_build_dir" main.tex
```

Use the actual entry filename and a compatible toolchain. Run enough passes to resolve the bibliography and cross-references. Read the full relevant log and check undefined references and citations, multiply defined labels, missing files, overfull boxes, and other layout warnings. Check numbering and appendix ownership. Search for duplicated derivations, stale symbols, accidental Markdown fences, and references to assets marked invalid by the project.

Render affected pages and inspect equations, algorithms, tables, captions, prompt boxes, floats, whitespace, and appendix contents. Verify working citation and navigation links in the final PDF. Preserve an existing `hidelinks` preference: it hides decoration, not link functionality. Diagnose missing links separately from invisible colors or borders.

For a changed figure, inspect the final embedded version at 100% viewer zoom using the figure reference. Compare main text, algorithm, and derivation line by line for definitions, signs, frozen quantities, masks, normalizers, and coefficients. Do not claim validation from a successful compiler exit alone. Report unrun compilation, unavailable viewer inspection, and remaining warnings explicitly.

## T4: arXiv source package

Packaging and uploading are different actions. Create or upload a package only when authorized. Use the actual current submission requirements if the task requires external verification, and prefer official documentation. This skill does not pin a conference year or submission service's changing toolchain.

Build a dependency inventory from the active entry point, including input files, figures, bibliography or generated bibliography as required, and permitted local style files. Package only necessary files with portable relative paths. Exclude private data, credentials, absolute machine paths, backups, unused assets, logs, and unrelated compiled manuscripts. An ignore file is not a substitute for reviewing the archive inventory and licenses.

Check same-basename `.tex` and `.pdf` pairs before packaging. A used wrapper `fig/results.tex` and used image `fig/results.pdf` are a collision risk, not two redundant files. Rename the wrapper in the submission copy, for example to `fig/results_caption.tex`, and update its callers. Retain the actual image and stable document labels. Check names case-insensitively and flag duplicate basenames across directories for review rather than assuming directory separation is safe. Distinguish the generated main manuscript PDF from required image PDFs.

Extract the archive to a fresh temporary directory and compile it independently. Check dependencies, fonts, bibliography, links, and figure output. A build against the original workspace cannot prove package completeness. Report package contents and remaining limitations. Do not claim acceptance or compatibility with a remote compiler that has not been tested.

## T5: Handoff

Report modified files, relevant evidence checks, compilation outcome, visual inspection scope, and unresolved issues. Use an explicit file list for any authorized version-control commit. Do not include the original paper or private experimental material in a reusable writing-skill repository. Publishing requires the user's authorization and must preserve remote history.

## T6: Local spacing and page targets

Inspect the actual template definitions of `\paragraph`, `\parskip`, display skips, and list settings. For a selected group of short run-in labels, ordinary body line spacing can replace heading skips while preserving label emphasis. Do not globally redefine headings to solve a local gap.

For `itemize`, consider `leftmargin`, `labelsep`, `topsep`, `partopsep`, `itemsep`, and `parsep` separately. Use local options supported by the project's packages. Check bullet alignment, the gap after the introductory sentence, and spacing between items in the compiled page.

For title-to-Abstract whitespace, inspect `\maketitle`, the anonymous author block, explicit skips, and the Abstract environment. Remove redundant spacing first, then use a measured local adjustment if appropriate. Preserve the template, font sizes, anonymity, and page geometry. Render page 1 to check crowding and overlap. Do not copy a fixed negative skip across papers or present an editorial adjustment as an official venue rule.

Track user-specified page targets for figures, tables, and the complete algorithm. They are project constraints, not universal conference rules. Prefer prose and avoidable-gap edits over smaller fonts. Cap wide top floats (`\setcounter{dbltopnumber}{2}`, `\setcounter{topnumber}{2}`) to maintain even per-page float pacing (`1–2` float bands per page in the main body) and exploit LaTeX `twocolumn`'s one-page-ahead rule when positioning `[t]` wide floats. Avoid rubber stretch glue inside callout/takeaway boxes (`\nopagebreak\vspace{3pt}`) and avoid trailing `\FloatBarrier` between appendix sections so pages remain compact without `\flushbottom` whitespace holes. In ACL/ARR templates where Limitations and Ethics do not count toward the 8-page main limit, keep Conclusion strictly inside Page 8, place Limitations cleanly at the top of Page 9 via `\clearpage`, render the Appendix Directory in a single `\columnwidth` column, and keep Appendix headings to 2–4 functional words with `RQ` anchors so every TOC row fits on one line. When adding a sentence to a near-full conference main body, make the edit line-budget-neutral by tightening redundant wording in the same paragraph. Always recompile and inspect neighboring and downstream pages after every spacing, float, or prose tweak to catch cross-page ripples early.

## T7: Short final lines and widow words

The layout check includes one- and two-word final lines and short fragments containing math, not just the technical definition of a page widow. A line such as `at x = 0:` or `reverse construction.` warrants review even if a single-word regex passes.

Inspect paragraph endings before equations, beside wrapfigures, and at page bottoms. Flag endings occupying roughly less than one quarter of the available line width as candidates for visual review, not automatic errors. Use the local column width and exclude intentional headings, standalone equations, and labels.

Rephrase the preceding sentence or add a useful clarification to give the final line sufficient substance. Preserve edge conditions, references, and meaning. Avoid forced breaks, broad nonbreaking boxes, font shrinking, or letter-spacing tricks as the default fix. Compile again and inspect all affected endings because a rewrite can introduce a new short line or move a float. Word counts and a clean compiler exit do not establish good line composition.
