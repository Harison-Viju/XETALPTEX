# CVIP 2026 Presentation — Paper 245

Editable 16:9 LaTeX Beamer deck for “Road Damage Detection Using Class-wise Ensemble Fusion and Confidence Recalibration.” The main talk contains 14 slides, followed by 5 technical backup slides and a selected-references slide (20 pages total). A separate speaker script is included.

## Files

- `road_damage_cvip2026.tex` — Beamer source.
- `road_damage_cvip2026.pdf` — compiled presentation.
- `speaker_script.md` — slide-by-slide speaker prompts.
- `figures/` — manuscript-supplied qualitative detection and confusion-matrix images used in the deck.

## Build

From this directory, run:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build road_damage_cvip2026.tex
```

The PDF is built with pdfLaTeX and standard Beamer/TikZ packages. The deck does not assume a specific talk duration.