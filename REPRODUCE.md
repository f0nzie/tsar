---
tags:
  - reproducibility/verified
verified: 2026-12-09
created: 2026-12-09
---
# Reproducing the HTML + PDF build

**Status: VERIFIED** (2026-12-09, Docker image built with `--no-cache`, fresh clone of commit `b43bdfa` on branch `repro-current`).

*Time Series Analysis: Lecture Notes with Examples in R* (Lyubchich and Gel), the 2025 edition (upstream `489d2b2`, 2025-11-16). A Quarto book with executable R code. Renders to HTML and PDF in `docs/`.

## Executive Summary

| | |
|---|---|
| **Tooling used** | Dockerfile (`docker/Dockerfile`), with `rocker/r-ver:4.5.1`, a CRAN snapshot, Quarto 1.8.25 and TeX Live from apt |
| **State of the tooling** | R, CRAN snapshot, Quarto and gamlss.util are pinned. The base image is pinned by tag, not digest, and the apt and TeX packages float. Committed on branch `repro-current` of the fork `f0nzie/tsar` |
| **Original state of the renders** | Upstream builds HTML only, on the authors' Windows machine (R 4.5.1, Quarto 1.8.25). It has no PDF format and no environment file. `docs/` and `refpackages.bib` are committed |
| **Last rendered** | 2026-12-09, `b43bdfa`, Docker (`--no-cache`): 19 HTML pages, a 442-page PDF, exit 0, no warnings |
| **Ways to reproduce now** | 1: Docker (verified) |
| **Declared level** | 7 (Docker, pinned, documented run step), the weaker form: tag not digest, apt unpinned |
| **Other** | The build needs network access to the CRAN archive, Posit Package Manager and GitHub. It takes about 6 min for the image and 10 min for the render. The claim expires on any change to `docker/`, `_quarto.yml` or the chapters |

Bottom line: a stranger with Docker can rebuild both formats from a clone of the `repro-current` branch with two commands (sections 1 and 2).

The 2023 edition (upstream `093bc3e`) has its own verified route on branch `repro-2023`, with R 4.3.1, Quarto 1.3.450 and knitr 1.42.

## Host / Environment

| Item | Value | Set in |
|---|---|---|
| Base image | `rocker/r-ver:4.5.1`, Ubuntu 24.04 (tag; digest seen `sha256:03b023fb…1c2aa`) | `docker/Dockerfile` |
| R | 4.5.1 (2025-06-13), the authors' version | base image |
| CRAN | Posit Package Manager snapshot `noble/2025-11-16` (date of the last upstream commit), binaries | `docker/Dockerfile`, `CRAN_SNAPSHOT` |
| R packages | list in `docker/packages.txt`; 300 installed in total; knitr 1.50, the authors' version | `docker/packages.txt` |
| gamlss.util | 4.3-4 from the CRAN archive (removed from CRAN), sha256-checked | `docker/Dockerfile` |
| Quarto | 1.8.25 (the version that built the authors' `docs/`) | `docker/Dockerfile`, `QUARTO_VERSION` |
| TeX | XeTeX, TeX Live 2023/Debian (Ubuntu 24.04 apt) | `docker/Dockerfile` |
| PDF class | `scrbook`, `xelatex` | `_quarto.yml` |

The host needs only Docker. Versions reported inside the image, before rendering:

```
1.8.25
R version 4.5.1 (2025-06-13) -- "Great Square Root"
XeTeX 3.141592653-2.6-0.999995 (TeX Live 2023/Debian)
knitr 1.50   gamlss.util 4.3-4   300 packages
```

## 1. Build the image

From the project root:

```bash
docker build -f docker/Dockerfile -t tsar-book-current .
```

## 2. Render HTML and PDF

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/book \
    tsar-book-current quarto render
```

- Output: `docs/index.html` and the other pages, plus `docs/Time-Series-Analysis.pdf`.
- Plain `quarto render` builds both formats. A render with `--to html` or `--to pdf` alone empties `docs/` first, which deletes the other format's output.
- `docs/`, `refpackages.bib`, `Time-Series-Analysis.tex` (`keep-tex`) and a root `site_libs/` (htmlwidget libraries that Quarto leaves behind) are build outputs. They are git-ignored.
- `refpackages.bib` is written by `software.qmd` (`knitr::write_bib`). The pre-render script `ensure-refpackages.R` creates an empty one in a fresh clone, because Quarto stops at the start when a listed bibliography file is missing.

## Verified

On 2026-12-09, commit `b43bdfa`, from a fresh clone of branch `repro-current` on CachyOS (Linux 7.3.8) with Docker 29.10.1.

1. `git clone -b repro-current` into an empty scratch folder. The clone had no `docs/`, `refpackages.bib`, `_freeze/` or `*_cache/`, so every chunk ran.
2. `docker build --no-cache -f docker/Dockerfile -t tsar-book-current .`: exit 0, in 5 min 42 s.
3. The versions inside the image, checked before rendering (see above). All match the declared pins.
4. The render command from section 2, with the log kept outside the clone: exit 0, in 10 min 13 s, `Output created: docs/index.html`.

Result:

- 19 HTML pages in `docs/`.
- `docs/Time-Series-Analysis.pdf`: 442 pages, `xdvipdfmx (20220710)`.
- `pdftotext` with `grep -e 'Error in' -e 'could not find' -e '??'` gives 0 hits. No unresolved `?@` references in the HTML. No `WARN` or `Error` lines in the log.
- `refpackages.bib` regenerated with 64 entries.
- `git status --short`: only `?? site_libs/`. It is now ignored, in the commit after `b43bdfa`, which changes only `.gitignore` and this file.
- Checked by eye: PDF page 43 (the static consumer-sentiment figure). The table of contents lists the new chapter "10. Forecasting and Model Evaluation".

Known limits:

- The base image is pinned by tag, not digest. The apt packages (TeX Live, fonts, system libraries) are not pinned, and they move with Ubuntu 24.04 updates.
- The authors render on Windows. Numbers and figures were not compared with their published site.
- In the PDF table of contents, chapter numbers of 10 and above touch the title ("10.Forecasting"). This is cosmetic.
- The VERIFIED tag is text in this file. It applies to commit `b43bdfa` and expires on any change to the build.

## Problems hit and fixes

Fixes carried over from the 2023 work on `repro-2023`. Each failure was seen there, and each fix was applied here before the first render:

| # | Problem | Fix |
|---|---|---|
| 1 | No PDF format in `_quarto.yml` | Added `pdf:` with `scrbook` and `xelatex` |
| 2 | `gamlss.util` is not on CRAN | Install 4.3-4 from the CRAN archive, sha256-pinned |
| 3 | PDF: `Functions that produce HTML output found in document targeting pdf output` (l02) | `if (knitr::is_html_output()) plotly::ggplotly(p) else p` |
| 4 | LaTeX: `Erroneous nesting of equation structures` (`align` inside `$$`) | `align` → `aligned` in l01, l03, l04 and l05 |
| 5 | LaTeX: `Class scrbook Error: undefined old font command '\rm'` | `classoption: [enabledeprecatedfontcommands]` |
| 6 | `File refpackages.bib not found in resource path` once the file is untracked | Pre-render `ensure-refpackages.R` |

New in this edition:

| # | Problem | Fix | Seen failing? |
|---|---|---|---|
| 7 | Untracked root `site_libs/` after the render (Quarto 1.8.25) | Ignored in `.gitignore` | Yes, clean-clone render |

No longer needed: the knitr 1.42 pin of `repro-2023`. knitr 1.50 writes `R-dynlm`, `R-funtimes` and `R-lmtest` correctly. This was tested in the image.

## Fingerprints of a previous build

- Upstream `docs/index.html`: `<meta name="generator" content="quarto-1.8.25">`, committed on 2025-11-16.
- Upstream `docs/software.html`: "R version 4.5.1 (2025-06-13 ucrt)", which is Windows.
- Upstream `refpackages.bib`: `R-knitr` note "R package version 1.50".
- No Dockerfile, renv, conda or `BUILD.md` upstream.

## Not yet done

- Pin the base image by digest. Pin or record the apt package versions.
- Compare numbers and figures with the authors' published site.
- Offer the PDF fixes (3, 4 and 5) to the authors as a pull request from `f0nzie/tsar`.
