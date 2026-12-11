---
title: "PANORAMA"
excerpt: "An R package to process Pan-Mod-seq data, a methodology that profiles 16 distinct rRNA modifications across dozens of samples in parallel."
collection: software
---

![PANORAMA logo](/images/software_figs/panorama_logo.png){: .align-right width="150px"}

PANORAMA is an R package to analyze Pan-Mod-seq
**([Garcia-Campos et al., 2025](https://www.cell.com/cell/abstract/S0092-8674(25)01082-7){:target="_blank"})**
derived data, a methodology that permits inference of 16 distinct ribosomal RNA (rRNA)
modifications across dozens of samples in parallel, at single-nucleotide resolution.

PANORAMA is available at the Schwartz **[lab's github repository](https://github.com/SchwartzLab/PANORAMA){:target="_blank"}**

![PanModSeq](/images/publications_figs/panModSeq_thumb.png)

## Description

**PANORAMA** takes Pan-Mod-seq sequencing reads (FASTQ files) all the way to
per-nucleotide RNA modification calls. Under the hood it relies on
[**txtools**](/software/software2_txtools/){:target="_blank"} to convert alignments into
transcriptomic-oriented count tables.

The main processing pipeline of PANORAMA consists of:

1. Building an experimental design matrix (META) directly from the FASTQ file names, using `panorama_META()`,
   which defines samples by organism, reverse transcriptase, library treatment and biological treatment.
2. Aligning reads with STAR to a reference transcriptome, using a bisulfite-converted version of it for
   libraries that require one (e.g. m<sup>5</sup>C), with `STARalign_META()`.
3. Summarizing all BAM files into nucleotide-resolution count tables with txtools, using `bam2txDT_META()`.
4. Calculating modification-specific metrics (e.g. for Ψ, Nm, m<sup>1</sup>A, m<sup>7</sup>G,
   ac<sup>4</sup>C, m<sup>5</sup>C, D) by comparing each treatment against its matching control,
   and calling modified sites.

Quality-control reports, such as library complexity, nucleotide frequency and alignment
statistics, are also readily available to inspect the data along the way.

## Installation

You can install the development version from
[GitHub](https://github.com/SchwartzLab/PANORAMA){:target="_blank"} typing in the
following commands in the R console:

``` r
if (!requireNamespace("remotes", quietly = TRUE))
    install.packages("remotes")
remotes::install_github("SchwartzLab/PANORAMA", build_vignettes = FALSE)
```

## Further documentation

A vignette, "Using PANORAMA at WEXAC", walks through a complete run, from FASTQ files to
modification calls. Building it requires access to genome and gene annotation files.

``` r
vignette("Using_PANORAMA_at_WEXAC", package = "PANORAMA")
```
