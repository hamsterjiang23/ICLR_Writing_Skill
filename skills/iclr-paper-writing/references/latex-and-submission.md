# LaTeX and Submission Checks

## T1: Before editing

Read the project instructions, manuscript entry point, target section, adjacent sections, and included files. Identify the active version and preserve the template, anonymity or author settings, existing experimental results, unrelated edits, and backups. Search with `rg` for existing labels, symbols, citations, and file callers before introducing replacements. Inspect the current compiled page for layout or long-equation changes. Do not turn a targeted revision into a manuscript restructuring without authorization.

Treat reference manuscripts as structural examples, not runtime dependencies. Inspect the source of a useful layout and implement it in the active manuscript. Avoid copied duplicate imports, manual section numbers, and commented historical blocks.

## T2: Numbering and appendix navigation

Use continuous ordinary equation numbering in the main text under the target template. After `\appendix`, section-prefixed equation numbering can be implemented with `\numberwithin{equation}{section}` where compatible. Preserve existing stable labels. Use semantic labels such as `eq:main-*` and `eq:app-*` for new equations when consistent with the project.

Number definitions, key identities, and conclusions. Group routine algebra in an `align` block or leave it unnumbered. Do not hard-code section or equation numbers into prose.

Maintain an appendix-only contents page immediately after the appendix begins. Include every appendix section and subsection with links and page numbers. Preserve the existing ownership and letters, and synchronize heading changes with the contents. Confirm the actual project's theory and experimental-detail sections retain their intended positions rather than imposing fixed A/B letters. Follow an explicit user or target-template instruction if it requires a different navigation convention, and report that conflict rather than silently treating this check as optional.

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
