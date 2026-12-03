# JAISP Paper II: the Photometry head (draft)

Outline stage: section files hold bullets only. Text is written as each part is discussed.

- `main.tex`: the document (AASTeX v7, ApJ). It inputs `macros.tex` and `sections/*.tex`.
- **Markers** (defined in `macros.tex`):
  - blue bullets: what a section has to establish;
  - red `\discuss{}`: an open question, numbered as in `Build_with_AI/photometry_head/foundation_photo_head_benchmark/TO_DISCUSS.md`;
  - teal `\figplan{}` / `\tabplan{}`: a planned figure or table.
- `figures/`: figures are copied here (not linked). Write each one's source path in the commit message or in a comment next to `\includegraphics`.
- `references.bib`: Paper I's 65 entries (from its arXiv source) plus a Paper I entry (`JaispPaperI`). New ADS entries go below the Paper II marker.

## Conventions from Paper I
- `\jaisp{}` in small caps; *Euclid* in italics.
- Bands: "Rubin $ugrizy$", "VIS", "NISP $Y$, $J$, $H$".
- Units: `\arcsecpx` (″ px⁻¹), `\mas`.
- Paper I sections: Data → Architecture → Detection → Astrometry → Out-of-distribution transfer → Public products → Summary and Discussion.
- Paper I is set `[twocolumn]`; it has an evaluation-samples table (Table 1) and acknowledges the use of Claude.
- Repository: https://github.com/lin00025/JAISP_photometry_head

## Template
These files come from the official AAS repository: https://github.com/AASJournals/AASTeX7, commit a22d749 (2025-08-27), version 7.0.1.

| File | SHA256 |
|---|---|
| `aastex701.cls` | 00d6bb959cfb3937e8df76a51b2f5b1d3586ccf14ffa6dd15a3cf25ecaf9ee60 |
| `aasjournalv7.bst` | ac5d72dbf3ecb36cd6c651fb514935ccd32f1365bb91085bbfb4de941ebc99a8 |
| `orcid-ID.png` | 66b7982dca35f151c5836ba97dde7635d66e0c41126cffae5e808a226c8e1dbb |

## Compiling
- **On ipacgpu2:** Tectonic is in the conda env `tex` (installed 2026-12-02). It fetches the TeX packages it needs and runs BibTeX itself:
  ```bash
  ~/miniforge3/envs/tex/bin/tectonic -X compile main.tex
  ```
  This writes `main.pdf`, which git ignores.
- **On Overleaf:** use pdfLaTeX with `main.tex` as the main document.
- **Expected warnings:**
  - "requested `aastex701` but the class provides `aastex7`" comes from the AAS file itself; Paper I gets it too.
  - The invalid-UTF-8 note in `lineno.sty` comes from the package.

