# Figures, Tables, and Algorithms

## F1: Purpose and placement

A main figure explains the mechanism or supports a central result. A method diagram exposes data flow and stop-gradient boundaries instead of copying prose into boxes. Preserve editable diagram sources when available. Do not reuse an asset known to contain incorrect formulas. Leave the original asset untouched unless repair is in scope.

Use aggregate decision-making comparisons in the main text and put dense per-dataset tables and complete curves in the appendix. Place figures and algorithms close to their discussion without breaking the intended reading order. Inspect source LaTeX when diagnosing floats, rather than guessing from a screenshot.

## F2: PDF and final-size readability

Deliver scientific figures as PDF. Preserve vector text, paths, and markers for data plots, and embed fonts. A PDF container alone does not establish that an embedded screenshot is vector artwork. Raster content that is intrinsic to an image can remain raster. An optional PNG preview does not replace the PDF deliverable.

Design at the final insertion width and height. In the compiled paper PDF at 100% viewer zoom, ticks, legends, titles, annotations, panel labels, and formulas must be readable without further magnification. Check the embedded figure, not only its standalone export. Record the inspected page and viewing scale. A rendered-page check helps detect clipping but does not replace a viewer check when the display scaling cannot be established.

Calculate the effect of scaling: final text size equals source text size multiplied by inserted width divided by source width. For example, 8 pt labels on a 12-inch canvas become 4 pt at a 6-inch insertion width. This fails a credible final-size design check even when an enlarged preview looks crisp. A numeric font threshold alone is not the acceptance criterion.

Do not shrink fonts to force multiple panels onto one row. Reorganize panels, shorten labels, use a shared legend or axis label, enlarge the figure within template limits, or split it. Honor a user's requested panel arrangement when possible and report a readability conflict rather than quietly producing unreadable text.

## F3: Visual consistency and data integrity

Use the following source-size plotting baseline for NewTX manuscripts. It is this skill's default, not an official ICLR requirement. Match a different target template when the user or project requires it.

| Element at original export size | Baseline |
| --- | --- |
| Panel title | 13 pt, normal weight, sentence case |
| Axis label | 11.5 pt |
| Tick label | 11 pt |
| Legend | 11 pt |
| Default text and scientific-notation annotation | 12 pt |
| Text and mathematics | NewTX Text and NewTX Math |

These sizes scale with the inserted image. They are starting values, not a minimum-size proof or an exemption from the 100% final-paper check. Keep corresponding text roles consistent across related figures and adjust dimensions or layout if scaling makes them unreadable. Use the installed font resources without redistributing font files unless their license permits it.

Match the manuscript's font family and math style. Keep a stable semantic color mapping for each task or method across figures. Use distinguishable line styles or markers as well as color. Verify legends, contrasts, overlapping lines, and symbols at final size.

Retain raw data and reproducible plotting settings when they are in scope. Describe smoothing method and window, evaluation range, missing-data handling, and uncertainty. Do not silently hide valid early behavior, impute missing points, or connect gaps. Treat zero-count aggregates as invalid observations when the metric's denominator requires valid tokens. A smoothed visualization must not replace raw values for reported statistics without disclosure.

## F4: Captions and tables

Captions are interpretable without neighboring prose. State the comparison purpose, variants and settings, metric, direction of improvement, aggregation, and uncertainty where available. Explain the scientific message, not just panel letters. Define panel mappings when necessary for interpretation. Put citations immediately after external method names in captions and table descriptions.

Tables compare matched settings, state units and improvement arrows, preserve missing entries, and distinguish best checkpoint from final performance. Preserve meaningful best-result emphasis but remove decorative bold in surrounding prose. Explain unmatched protocols and other comparison limits. Verify rankings against the actual values rather than copying old highlights after a result update. Keep main-body tables clean and compact: use pure `booktabs` without vertical rules, enforce one number per cell (no slash-packed multi-metric cells or cryptic invented column codes), keep leading zeros before decimal points across main and appendix tables (`0.542`, `+0.088`, omitting leading zeros only when strictly needed in ultra-dense sub-tables), and avoid horizontal overflow by keeping compact summary cells inside wide `tabular*{\textwidth}` configuration tables while offloading verbose per-family model-ID mappings to the table caption.

When combining related compact sub-tables into a multi-column `table*` composite, keep left and right top rules (`\toprule`) and bottom rules (`\bottomrule`) aligned to `0.0pt` (using `\savebox` height matching on the taller left side so independent table counters increment left-to-right) and keep vertical gaps between stacked companion sub-tables tight (`6–12pt`); fix height mismatches by adding real, verified informative rows rather than stretching blank whitespace. In any `tabular*` table, wrap spanning group sub-headers in `\multicolumn{N}{@{}l@{}}{\makebox[0pt][l]{...}}` so long labels do not crush left columns. Format extended literature-comparison tables and notation tables cleanly as one single line per entry (`llll` / `lll` inside `tabular*{\textwidth}`, verified at `0pt` Overfull `\hbox`). Format figure and table captions as balanced 2–3 line justified rectangular blocks whose final line fills at least roughly 70% of the column width (avoiding ragged 2–5 word orphan tails), using mirror-symmetric parallel clauses for `(a)` and `(b)` panels without repeating axis labels or legends.

Short panel titles and captions use normal weight and sentence case by default, with acronyms and proper names preserved. Prefer a single line when it remains readable. Omit terminal periods from short `(a)`, `(b)`, `(c)` panel captions. Full figure captions retain normal sentence punctuation. Follow a user's explicit alternative style.

## F5: Algorithms

Keep the algorithm close to its method discussion. Declare inputs and outputs before the executable steps using the project's algorithm package. An Ensure entry specifies an output or postcondition, not a final executable statement. Add an explicit Return at the end when the algorithm returns a model or value. Do not return inside a training loop unless intended. Avoid a redundant return for a procedure whose only specified effect is an in-place update, or explain the returned state clearly.

Spell out branches, construction of intermediate objects, controller or selection steps if present, masks, normalizers, coefficients, parameter updates, and stopping conditions. Match symbols and frozen quantities to the prose. Use LaTeX algorithm syntax without Markdown fences inside the source environment.

## F6: Subplot spacing, axes, and annotations

Tune horizontal and vertical gaps at the final insertion size. Leave room for axis labels, scientific notation, legends, and captions without excessive blank bands. If one pair of panels needs more space, adjust that gap locally while keeping panel widths balanced. Recheck the whole figure for clipping and overlap.

Regenerate scientific plots from editable scripts. Render two-column `figure*` plots at full print-native `width=\textwidth` and control vertical footprint via matplotlib `figsize` height (or upgrade a sparse `1×2` spanning bar chart to a cohesive `1×3` three-panel row) rather than shrinking width to `0.70–0.84\textwidth`. Disable background gridlines (`ax.grid(False)`) while keeping required axis spines, ticks, and minimal essential semantic reference lines (such as chance or zero) visible. Place color-swatch legends directly beneath each subplot title and above the data frame on the exact same horizontal alignment axis as the title, using strictly rectangular `1×N` or `N×N` column layouts (never ragged uneven rows or legends that occlude data or force artificial `ylim` inflation). For framework or audit papers, prefer overview-first Figure 1 ordering in the Introduction and pair figures with compact tables across main results pages rather than stacking all-figure or all-table pages in the main body. For nonnegative bars starting at zero, remove an unintended negative-axis range that creates empty space between the axis and bars. Preserve meaningful reference lines, data, and scales.

Fit numbers inside bars by adjusting placement, bar width, or panel layout. Apply an explicitly requested font-size adjustment only to the targeted annotations, not all text. Report source-size points separately from the effective inserted size. Check all labels at the final paper scale, not just a large standalone PNG.
