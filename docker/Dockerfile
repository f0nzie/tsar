# Build environment for the tsar Quarto book (HTML + PDF).
# Pins: R 4.3.1 (rocker), CRAN snapshot 2023-09-14 (date of the last
# upstream commit), Quarto 1.3.450 (version that built docs/), TeX Live
# from Ubuntu 22.04 apt (frozen with the distribution release).
FROM rocker/r-ver:4.3.1

ARG CRAN_SNAPSHOT=https://packagemanager.posit.co/cran/__linux__/jammy/2023-09-14
ARG QUARTO_VERSION=1.3.450

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        curl ca-certificates git \
        libxml2-dev libcurl4-openssl-dev libssl-dev libfontconfig1-dev \
        libfreetype6-dev libpng-dev libjpeg-dev libtiff5-dev \
        libharfbuzz-dev libfribidi-dev libgsl-dev libglpk-dev \
        cmake \
        texlive-xetex texlive-latex-recommended texlive-latex-extra \
        texlive-fonts-recommended texlive-fonts-extra lmodern fonts-dejavu \
        poppler-utils \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/quarto.deb \
        https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.deb \
    && dpkg -i /tmp/quarto.deb && rm /tmp/quarto.deb

RUN echo "options(repos = c(CRAN = '${CRAN_SNAPSHOT}'), Ncpus = 4L)" \
        >> /usr/local/lib/R/etc/Rprofile.site

COPY docker/packages.txt /tmp/packages.txt
RUN Rscript -e 'p <- readLines("/tmp/packages.txt"); p <- p[nzchar(p) & !startsWith(p, "#")]; \
      install.packages(p); \
      miss <- setdiff(p, rownames(installed.packages())); \
      if (length(miss)) stop("not installed: ", paste(miss, collapse = ", "))'

# gamlss.util is archived on CRAN; install the archived source, checksum-pinned.
RUN curl -fsSL -o /tmp/gamlss.util_4.3-4.tar.gz \
        https://cran.r-project.org/src/contrib/Archive/gamlss.util/gamlss.util_4.3-4.tar.gz \
    && echo "12b10453a94a1f864be7118b157dfb9afbe1c4283d68da2d3ea9b36333b7145d  /tmp/gamlss.util_4.3-4.tar.gz" | sha256sum -c - \
    && R CMD INSTALL /tmp/gamlss.util_4.3-4.tar.gz && rm /tmp/gamlss.util_4.3-4.tar.gz

# knitr 1.42 is the version the authors used (recorded in refpackages.bib).
# knitr 1.44 (snapshot) and 1.45 drop write_bib() entries for packages whose
# DESCRIPTION has no URL field (dynlm, lmtest, ...), breaking R-* citations.
RUN curl -fsSL -o /tmp/knitr_1.42.tar.gz \
        https://cran.r-project.org/src/contrib/Archive/knitr/knitr_1.42.tar.gz \
    && echo "9344f1a0089e4da101def54aee38d7cfe3b2022d75c560141d8cc22ac65130f3  /tmp/knitr_1.42.tar.gz" | sha256sum -c - \
    && R CMD INSTALL /tmp/knitr_1.42.tar.gz && rm /tmp/knitr_1.42.tar.gz \
    && Rscript -e 'stopifnot(packageVersion("knitr") == "1.42")'

WORKDIR /book
CMD ["quarto", "render"]
