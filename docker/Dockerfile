# Build environment for the tsar Quarto book (HTML + PDF).
# Pins: R 4.5.1 (rocker; the authors' last build used R 4.5.1), CRAN
# snapshot 2025-11-16 (date of the last upstream commit), Quarto 1.8.25
# (version that built the authors' docs/), TeX Live from Ubuntu 24.04 apt.
FROM rocker/r-ver:4.5.1

ARG CRAN_SNAPSHOT=https://packagemanager.posit.co/cran/__linux__/noble/2025-11-16
ARG QUARTO_VERSION=1.8.25

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        curl ca-certificates git \
        libxml2-dev libcurl4-openssl-dev libssl-dev libfontconfig1-dev \
        libfreetype6-dev libpng-dev libjpeg-dev libtiff-dev \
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

WORKDIR /book
CMD ["quarto", "render"]
