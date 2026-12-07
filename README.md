# advanced-control-engineering

LaTeX sources of two sets of lecture notes by Davide Bagnara, both compiled as `book`
documents with the shared settings in `AAA_template_latex_settings/`:

- **Advanced Control Engineering: from state-space to nonlinear and optimal methods** —
  the theory and the worked case studies behind the MATLAB/Simulink projects of the
  companion repository
  [lectures-on-advanced-control-engineering](https://github.com/pwr-control/lectures-on-advanced-control-engineering)
  (the same project names are used for the figure folders here);
- **Theory of Electromechanical Devices: collection of main results** — a compact review of
  Maxwell's equations, field analysis and the energy method for electromechanical devices.

Compiled PDFs are tracked next to the sources.

## Repository layout

| Folder | Content |
|---|---|
| [`advanced_control_engineering`](advanced_control_engineering) | `advanced_control_engineering.tex` + PDF: linear system theory, Lyapunov, optimal control, least squares, Kalman, MPC, adaptive control, model derivations and eleven control case studies; `figures/` by topic |
| [`electromechanical_devices`](electromechanical_devices) | `electromechanical_devices.tex` + PDF: Maxwell's equations, magnetostatic field analysis, magnetic circuits, electromechanical energy conversion |
| `AAA_template_latex_settings` | `settings.tex`: packages, page geometry, title-page macros (`\DocTitle`, `\DocAuthor`, `\MetaLabel*`), theorem environments (`defn`, `thm`, `lemma`, `example`, ...) shared by both documents |

Each document folder has its own README with the table of contents.

## Building

From the document folder, e.g. `advanced_control_engineering/`:

```
pdflatex advanced_control_engineering.tex
pdflatex advanced_control_engineering.tex
```

`settings.tex` is included with a relative path (`\input{../AAA_template_latex_settings/settings}`),
so keep the folder structure. Figures are EPS (converted by `epstopdf` at build time) and
PDF; auxiliary files are ignored by git.

## Print edition (metal spiral binding)

`advanced_control_engineering_print.tex` and `electromechanical_devices_print.tex` build the
files for the print shop (Pixartprinting, *spirale metallica*, A4 portrait, printed on both
sides, spiral on the left). Compile them like the main files, from the document folder:

```
pdflatex advanced_control_engineering_print.tex
pdflatex advanced_control_engineering_print.tex
```

The output, e.g. `advanced_control_engineering_print.pdf`, is the single PDF to upload (cover
and inner pages together). The layout is set in `settings.tex`, section PAGE GEOMETRY:

- PDF page 216 × 303 mm: A4 trim plus 3 mm bleed on every side, with TrimBox and BleedBox
  set and no crop marks;
- two-sided layout, text block 3 cm from the spiral and 2 cm from the outer edge. The text
  width stays 16 cm, so line and page breaks are those of the screen edition; text and
  figures stay inside the safe area (5 mm from the trim, 15 mm from the spiral side);
- running head and foot mirrored on even pages; chapters open on odd pages, and the blank
  page before them has no head or foot;
- page 1 is the front cover (title page) and page 2 the inside front cover (blank); the last
  two pages are the inside back cover (blank) and the back cover (logo). The page count is
  even, and the inner pages are all the others (total − 4);
- CMYK and greyscale only: xcolor colours (boxes, tables, TikZ) in CMYK, links in black, the
  logo in greyscale (`pwr-control_logo_doc_gray.png`). Figures are included as they are, so
  a new figure must be CMYK or greyscale too (from MATLAB: `print -depsc -cmyk`).
