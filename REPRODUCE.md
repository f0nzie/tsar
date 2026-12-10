---
tags:
  - reproducibility/verified
verified: 2026-12-09
created: 2026-12-09
---
# Reproducing the HTML + PDF build

**Status: VERIFIED** (2026-12-09, Docker image built with `--no-cache`, fresh clone of commit `2f8c0e6`).

*Time Series Analysis: Lecture Notes with Examples in R* (Lyubchich and Gel) is a Quarto book with executable R code. It renders to HTML and PDF in `docs/`.

## Executive Summary

| | |
|---|---|
| **Tooling used** | Dockerfile (`docker/Dockerfile`), with `rocker/r-ver:4.3.1`, a CRAN snapshot, Quarto 1.3.450 and TeX Live from apt |
| **State of the tooling** | R, CRAN snapshot, Quarto, knitr and gamlss.util are pinned. Base image is pinned by tag, not digest, and the apt and TeX packages float. All files and fixes are committed in `2f8c0e6` |
| **Original state of the renders** | HTML only, built on the authors' Windows machine (R 4.2.2, Quarto 1.3.450). There was no PDF format and no environment file, and the README had no build instructions |
| **Last rendered** | 2026-12-09, `2f8c0e6`, Docker (`--no-cache`): 17 HTML pages, a 420-page PDF, exit 0 |
| **Ways to reproduce now** | 1: Docker (verified) |
| **Declared level** | 7 (Docker, pinned, documented run step), the weaker form: tag not digest, apt unpinned |
| **Other** | The build needs network access to the CRAN archive, Posit Package Manager and GitHub. It takes about 15 min for the image and 10 min for the render. The claim expires on any change to `docker/`, `_quarto.yml` or the chapters |

Bottom line: a stranger with Docker can rebuild both formats from a clone with two commands (sections 1 and 2).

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
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":/book \
    tsar-book quarto render
```

- Output: `docs/index.html` and the other pages, plus `docs/Time-Series-Analysis.pdf`. `keep-tex: true` also leaves `Time-Series-Analysis.tex` in the root.
- Plain `quarto render` builds both formats. A render with `--to html` or `--to pdf` alone empties `docs/` first, which deletes the other format's output.
- `docs/`, `refpackages.bib` and `Time-Series-Analysis.tex` are build outputs. They are git-ignored, so a render leaves `git status` clean.
- `refpackages.bib` is written by `software.qmd` (`knitr::write_bib`). The pre-render script `ensure-refpackages.R` (declared in `_quarto.yml`) creates an empty one in a fresh clone, because Quarto stops at the start when a listed bibliography file is missing.
- Harmless warnings that are expected: `citation R-splines not found` (the authors' bib never had that entry), and `Unable to resolve crossref @sec-evalforecast` (it points to `l12_forecast.qmd`, which `_quarto.yml` comments out).

## Verified

On 2026-12-09, commit `2f8c0e6`, from a fresh clone on CachyOS (Linux 7.3.8) with Docker 29.10.1.

1. `git clone` of the local repo into an empty scratch folder. `docs/` and `.quarto/` were deleted, and there are no `_freeze/` or `*_cache/` folders, so every chunk ran.
2. `docker build --no-cache -f docker/Dockerfile -t tsar-book .`: exit 0, in 15 min 16 s.
3. The versions inside the image, checked before rendering: Quarto 1.3.450, R 4.3.1, XeTeX (TeX Live 2022/dev/Debian), knitr 1.42, gamlss.util 4.3-4, 326 packages. All match the declared pins.
4. The render command from section 2, with the log kept outside the clone: exit 0, in 10 min 17 s, `Output created: docs/index.html`.

Result:

- 17 HTML pages in `docs/`. The plotly widget is in `l02_tsintro.html`.
- `docs/Time-Series-Analysis.pdf`: 420 pages, `xdvipdfmx (20210609)`.
- `pdftotext` with `grep -c -e 'Error in' -e 'could not find' -e '??'` gives 0. No unresolved `?@` references in the HTML.
- Log warnings: only the two expected ones (`R-splines`, `@sec-evalforecast`).
- `git status --short` after the render: 156 tracked files in `docs/` rewritten (expected; none deleted), `refpackages.bib` rewritten by `software.qmd`, and an untracked `Time-Series-Analysis.tex` (`keep-tex`). The PDF is git-ignored (`*.pdf`).

An earlier render on the same day (layer-cached image, clone of `093bc3e` plus the then-uncommitted fixes) gave the same counts. PDF pages 17 (the Durbin–Watson `aligned` equations) and 45 (the static consumer-sentiment figure) were checked by eye in that render.

The same image was then used to render in the project folder itself (2026-12-09, 19:54), with the commands from section 2. It gave the same results: 17 HTML pages, a 420-page PDF, no `ERROR` or `!` lines in the log, and only the two expected warnings. This replaced the authors' uncommitted 2023-09-18 build in `docs/`.

### Outputs untracked (later commit)

Afterwards `docs/` and `refpackages.bib` were removed from git and ignored, together with `Time-Series-Analysis.tex`, and `ensure-refpackages.R` was added (problem 7). Test: a clone of `2f8c0e6`, with `docs/` and `refpackages.bib` removed and the new `.gitignore`, `_quarto.yml` and `ensure-refpackages.R` copied in (the same content as the commit that follows), rendered with the same image. Exit 0. 17 HTML pages, a 420-page PDF, 0 error hits, no unresolved `?@` references, 62 entries in the regenerated `refpackages.bib`, and only the two expected warnings. After the render, `git status` showed no output files, and all of them were listed as ignored.

Known limits:

- The base image is pinned by tag, not digest. The apt packages (TeX Live, fonts, system libraries) are not pinned, and they move with Ubuntu 22.04 updates.
- The clone came from the local repo. `origin` (github.com/vlyubchich/tsar) belongs to the authors, so these commits are local and are not pushed. A stranger cloning `origin` gets the authors' state, without the Docker route or these fixes.
- Numbers and figures were not compared with the authors' published site. R is 4.3.1 here, while the authors used 4.2.2.
- The VERIFIED tag is text in this file. It applies to commit `2f8c0e6` and expires on any change to the build.

## Working-tree state not part of the build

The working tree also holds changes from before this work: file-mode changes 644→755 on almost every file, a later authors' render of `docs/` and `refpackages.bib` (dated 2023-09-18, R 4.2.2 ucrt), and the untracked `pkg/`, `gamlss.util*/` and `gamlss.ggplots/`. They were left out of the commits, and the build does not use them.

## Problems hit and fixes

| # | Problem | Fix | Seen failing? |
|---|---|---|---|
| 1 | No PDF format in `_quarto.yml` | Added `pdf:` with `scrbook` and `xelatex` | n/a |
| 2 | `gamlss.util` not on CRAN or in the snapshot | Install 4.3-4 from the CRAN archive, sha256-pinned | Yes (absent from snapshot index) |
| 3 | PDF: `Functions that produce HTML output found in document targeting pdf output` (l02) | `if (knitr::is_html_output()) plotly::ggplotly(p) else p` | Yes, render 1 |
| 4 | Citations `R-dynlm`, `R-lmtest`, `R-mgcv` and 9 others not found | Pin knitr 1.42 (see note 1) | Yes, render 2 |
| 5 | LaTeX: `Erroneous nesting of equation structures` at `\end{align}` | `align` → `aligned` inside `$$` | Yes, render 2 (`index.log`) |
| 6 | LaTeX: `Class scrbook Error: undefined old font command '\rm'` | `classoption: [enabledeprecatedfontcommands]` | Yes, render 3 |
| 7 | After untracking `refpackages.bib`: `File refpackages.bib not found in resource path`, before any chapter | Pre-render `ensure-refpackages.R` creates an empty file | Yes, clean-clone test |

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

- Pin the base image by digest. Pin or record the apt package versions.
- Compare numbers and figures with the authors' published site.
- To share the route, publish these commits in a repo you own (a fork, or a patch offered to the authors), then verify from a clone of that remote.
