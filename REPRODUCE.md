---
tags:
  - reproducibility/renders
created: 2026-12-09
---
# Reproducing the HTML + PDF build

**Status: RENDERS, WITH DEVIATIONS** (2026-12-09, Docker image `tsar-book`, fresh clone of commit `093bc3e` plus the uncommitted changes listed below).

*Time Series Analysis: Lecture Notes with Examples in R* (Lyubchich and Gel) is a Quarto book with executable R code. It renders to HTML and PDF in `docs/`.

## Executive Summary

| | |
|---|---|
| **Tooling used** | Dockerfile (`docker/Dockerfile`), with `rocker/r-ver:4.3.1`, a CRAN snapshot, Quarto 1.3.450 and TeX Live from apt |
| **State of the tooling** | R, CRAN snapshot, Quarto, knitr and gamlss.util are pinned. Base image is pinned by tag, not digest, and the apt and TeX packages float. All new files and fixes are **uncommitted** |
| **Original state of the renders** | HTML only, built on the authors' Windows machine (R 4.2.2, Quarto 1.3.450). There was no PDF format and no environment file, and the README had no build instructions |
| **Last rendered** | 2026-12-09, `093bc3e` + overlay, Docker: 17 HTML pages, a 420-page PDF, exit 0 |
| **Ways to reproduce now** | 1: Docker (renders) |
| **Declared level** | 7 (Docker, pinned, documented run step), the weaker form: tag not digest, apt unpinned |
| **Other** | The build needs network access to the CRAN archive, Posit Package Manager and GitHub. The claim reaches VERIFIED only after a commit and a `--no-cache` build from a clean clone |

Bottom line: a stranger with Docker can rebuild both formats with two commands (section 2), once the files below are committed.

## Host / Environment

| Item | Value | Set in |
|---|---|---|
| Base image | `rocker/r-ver:4.3.1` (tag; digest seen `sha256:bbb32869…7bbb6`) | `docker/Dockerfile` |
| R | 4.3.1 (2023-06-16) | base image |
| CRAN | Posit Package Manager snapshot `jammy/2023-09-14` (date of the last upstream commit), binaries | `docker/Dockerfile`, `CRAN_SNAPSHOT` |
| R packages | list in `docker/packages.txt`; 326 installed in total | `docker/packages.txt` |
| knitr | 1.42 from the CRAN archive, sha256-checked | `docker/Dockerfile` |
| gamlss.util | 4.3-4 from the CRAN archive (removed from CRAN), sha256-checked | `docker/Dockerfile` |
| Quarto | 1.3.450 (the version that built the committed `docs/`) | `docker/Dockerfile`, `QUARTO_VERSION` |
| TeX | XeTeX, TeX Live 2022/dev/Debian (Ubuntu 22.04 apt) | `docker/Dockerfile` |
| PDF class | `scrbook`, `xelatex` | `_quarto.yml` |

The host needs only Docker. It does **not** need R, Quarto or TeX: R is not installed on the test host. Versions reported inside the image:

```
1.3.450
R version 4.3.1 (2023-06-16) -- "Beagle Scouts"
XeTeX 3.141592653-2.6-0.999993 (TeX Live 2022/dev/Debian)
forecast 8.21.1   gamlss 5.4-18   gamlss.util 4.3-4   ggplot2 3.4.3   rmarkdown 2.24
knitr 1.42  (after the pin)
```

## 1. Build the image

From the project root:

```bash
docker build -f docker/Dockerfile -t tsar-book .
```

The build context is the project root, because the Dockerfile copies `docker/packages.txt`. Most R packages come as binaries from the snapshot, so the build takes a few minutes.

## 2. Render HTML and PDF

```bash
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/book tsar-book quarto render
```

- Output: `docs/index.html` and the other pages, plus `docs/Time-Series-Analysis.pdf`. `keep-tex: true` also leaves `Time-Series-Analysis.tex` in the root.
- Plain `quarto render` builds both formats. A render with `--to html` or `--to pdf` alone empties `docs/` first, which deletes the other format's output.
- `docs/` is **tracked in git** (it is the GitHub Pages site), so a render rewrites tracked files. `software.qmd` also rewrites the tracked `refpackages.bib` on every render (`knitr::write_bib`).
- Harmless warnings that are expected: `citation R-splines not found` (the authors' bib never had that entry), and `Unable to resolve crossref @sec-evalforecast` (it points to `l12_forecast.qmd`, which `_quarto.yml` comments out).

## Renders (what was run)

On 2026-12-09, on CachyOS (Linux 7.3.8) with Docker 29.10.1:

1. `docker build -f docker/Dockerfile -t tsar-book .`: exit 0. The image was built with the layer cache, not `--no-cache`.
2. `git clone` of the local repo at `093bc3e` into an empty scratch folder. The uncommitted source changes (`git diff -G. HEAD`) were applied, `docker/` was copied in, and `docs/` and `.quarto/` were removed.
3. The render command from section 2, with the log kept outside the clone: exit 0, `Output created: docs/index.html`.

Result:

- 17 HTML pages in `docs/`. The plotly widget is present in `l02_tsintro.html`.
- `docs/Time-Series-Analysis.pdf`: 420 pages, `xdvipdfmx (20210609)`.
- `pdftotext` with `grep -e 'Error in' -e 'could not find' -e '??'` found 0 hits. The only `error:` matches are "Residual standard error" in model output.
- No unresolved `?@` references in the HTML.
- `software.html` reports "R version 4.3.1 (2023-06-16)".
- Spot-checked by eye: PDF page 17 (the Durbin–Watson `aligned` equations) and page 45 (the static consumer-sentiment figure).

Why this is not VERIFIED: the clone needed uncommitted files, and the image was not built with `--no-cache`.

## Uncommitted changes the build depends on

| File | Change |
|---|---|
| `docker/Dockerfile` | new: the environment |
| `docker/packages.txt` | new: R packages to install |
| `_quarto.yml` | new `pdf:` format (`scrbook`, `enabledeprecatedfontcommands`, `xelatex`, `keep-tex`) |
| `l02_tsintro.qmd` | `plotly::ggplotly(p)` only for HTML, plain `p` for PDF |
| `l01`, `l03`, `l04`, `l05` | `$$\begin{align}` changed to `$$\begin{aligned}` (9 blocks) |
| `REPRODUCE.md` | this file |

The working tree also holds changes that are **not** from this work: file-mode changes 644→755 on almost every file, a later authors' render of `docs/` and `refpackages.bib` (dated 2023-09-18, R 4.2.2 ucrt), and untracked `pkg/`, `gamlss.util*/` and `gamlss.ggplots/`. The build does not use any of them.

## Problems hit and fixes

| # | Problem | Fix | Seen failing? |
|---|---|---|---|
| 1 | No PDF format in `_quarto.yml` | Added `pdf:` with `scrbook` and `xelatex` | n/a |
| 2 | `gamlss.util` not on CRAN or in the snapshot | Install 4.3-4 from the CRAN archive, sha256-pinned | Yes (absent from snapshot index) |
| 3 | PDF: `Functions that produce HTML output found in document targeting pdf output` (l02) | `if (knitr::is_html_output()) plotly::ggplotly(p) else p` | Yes, render 1 |
| 4 | Citations `R-dynlm`, `R-lmtest`, `R-mgcv` and 9 others not found | Pin knitr 1.42 (see note 1) | Yes, render 2 |
| 5 | LaTeX: `Erroneous nesting of equation structures` at `\end{align}` | `align` → `aligned` inside `$$` | Yes, render 2 (`index.log`) |
| 6 | LaTeX: `Class scrbook Error: undefined old font command '\rm'` | `classoption: [enabledeprecatedfontcommands]` | Yes, render 3 |

1. knitr 1.44 (in the snapshot) and 1.45 both write no `R-<pkg>` entry when a package's DESCRIPTION has no `URL` field: `write_bib(c("dynlm","lmtest"))` gave only `@Article{lmtest2002,`. knitr 1.42, the version recorded in the authors' `refpackages.bib`, writes `R-dynlm`, `R-funtimes` and `R-lmtest`. All three versions were tested in throwaway containers.

The bare `\begin{align}` in `l08_tsreg1.qmd` sits outside `$$` and is valid LaTeX, so it was left alone. The `\rm` uses (in l01, l07 and s4_trendsync) were left as written.

## Fingerprints of a previous build

- `docs/index.html`: `<meta name="generator" content="quarto-1.3.450">`.
- `docs/software.html`: "R version 4.2.2 (2022-10-31 ucrt)", which is Windows.
- `refpackages.bib`: `R-knitr` note "R package version 1.42".
- `_quarto.yml`: a commented `csl: C:/Users/Slava/...` and `downloads: [pdf, epub]` commented out. `s5_tscluster.qmd` (not in the book) points to `C:/Users/Slava/Dropbox/...`.
- No Dockerfile, renv, conda or `BUILD.md`. The README holds only future-work notes and style conventions.
- Local `gamlss.util_4.3-4.tar.gz` (untracked) differs from the CRAN archive tarball: sha256 `69beca0f…` vs `12b10453…`. The archive copy is used.

## Not yet done

- Commit the changes, then build with `docker build --no-cache` from a clean clone and render. That would earn VERIFIED.
- Pin the base image by digest. Pin or record the apt package versions (TeX Live comes from Ubuntu 22.04 updates).
- Compare numbers and figures with the authors' published site. Not done.
- R is 4.3.1 here, while the authors used 4.2.2. Results may differ in small ways.
