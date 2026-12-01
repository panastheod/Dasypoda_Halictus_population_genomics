# Comparative population genomics of *Dasypoda hirtipes* and *Halictus scabiosae*

## Overview

This repository documents the bioinformatic and statistical workflow for comparative population genomic analyses of two wild bee species, *Dasypoda hirtipes* (DH) and *Halictus scabiosae* (HS), with a focus on genetic diversity, population structure and genomic signatures associated with urbanisation.

The workflow combines population genetic analyses, genotype–environment associations, haplotype-based selection scans, Gene Ontology (GO) enrichment and functional semantic similarity analyses.

## Repository contents

| File | Description |
| --- | --- |
| [`Script.txt`](Script.txt) | Annotated analysis commands in Bash, Python and R, organised by analytical step. |
| [`.gitignore`](.gitignore) | Excludes large genomic files, intermediate results and local R session files from version control. |

## Analytical workflow

1. Illumina read quality filtering and adapter trimming with BBDuk.
2. Read mapping to the respective reference genome and duplicate removal.
3. Per-contig variant and invariant-site calling using BCFtools mpileup and call, followed by VCF concatenation.
4. SNP and individual quality filtering, including excess heterozygosity and linkage disequilibrium pruning.
5. Estimation of genetic diversity and population differentiation (FST).
6. Population structure: cluster exploration (`find.clusters`) and PCA (`gl.pcoa`).
7. Genotype–environment association analyses using latent factor mixed models (LFMM) and Gradient Forest (GF).
8. Detection of signatures of selection using nSL, identification of outlier loci and sweep regions.
9. Identification of SNPs shared by LFMM and GF and their exact-coordinate overlap with nSL outliers; Manhattan plots and numbered SNP keys. Region-based overlap is a separate analysis in the script.
10. GO enrichment analysis using topGO (elim Fisher test).
11. Functional convergence between species using Wang GO semantic similarity, best-match average (BMA) and permutation tests.

## Software requirements

- **Command-line tools:** BBMap (BBDuk), bwa-mem2, SAMtools, GATK, VCFtools, BCFtools, GNU Parallel, bgzip, tabix, PLINK 2 and selscan/norm; standard Unix shell utilities.
- **Python:** Python 3 (standard library for the included helper scripts).
- **R:** vcfR, adegenet, dartR, hierfstat, StAMPP, lfmm, gradientForest, data.table, dplyr, tidyr, ggplot2, ggrepel, ggrastr, gridExtra, GenomicRanges, topGO, GOSemSim, GO.db and AnnotationDbi.

Use the software versions employed in the final study where available. The list describes dependencies in the archived commands; it is not a tested or version-locked environment.

## Usage

`Script.txt` is an annotated command archive, not a single executable script. Extract and run the relevant Bash, Python and R blocks using their respective interpreters. Run species-specific analyses separately using the appropriate reference assembly, VCF, population assignments and environmental predictors. For PCA, metadata should contain `Ind` and `Pop` columns. SNP overlap analyses require matching reference coordinates within each species; coordinates must not be intersected directly across different reference genomes.

For GO analyses, supply the relevant candidate gene identifiers and gene-to-GO mapping (`AMgrouped_output.map.txt`). The semantic similarity analysis uses a shared GO universe and two lists of enriched GO terms.

## Reproducibility and current status

The command archive is the latest author-supplied version and is preserved verbatim. It starts with read trimming and uses BCFtools for variant and invariant-site calling; reference genome assembly is not included. Before treating this repository as the final reproducibility archive, verify the following against the actual study records:

- Species-specific reference assemblies, input paths, sample groups and filtering parameters.
- Population and environmental metadata alignment, LFMM settings and permutation counts, and GF input/output file formats.
- PCA input: `genlight_subset` must be defined before `find.clusters` and `gl.pcoa`; its construction is not included in this version.
- BCFtools directory variables and BAM/VCF filenames must be set consistently across mapping, calling and filtering.
- The nSL region block refers to `out_top1` and `out_mad` without defining them in this archive; verify or omit those optional branches when running the fixed-threshold analysis.
- Phasing/imputation and selscan input preparation (the external `run_nsl_by_chr.sh` helper is referenced but not supplied here).
- GO background, candidate gene identifiers, enriched GO term assignments to DH and HS, and permutation count.
- Inherited commands and intermediate filenames, including shell continuations, external helpers and example placeholders.

The archived commands have not been executed end-to-end on the DH and HS genomic datasets. Raw sequencing data and other study input files are not included in this repository package.

## Data availability and citation

Publication details, accession numbers and the final data availability statement should be added once confirmed. No manuscript DOI or sequencing accession is asserted in this draft.

## License

A repository license has not yet been selected. Third-party tools and dependencies remain subject to their own licenses.
