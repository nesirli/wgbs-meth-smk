# DNA Methylation: WGBS / EM-Seq & Differentially Methylated Regions

*Lockfile-reproducible whole-genome methylation workflow for bisulfite (WGBS) and enzymatic (EM-seq) libraries: conversion-aware alignment, M-bias QC, CpG methylation extraction, and differentially methylated region (DMR) calling with `DSS` and `dmrseq`.*

---

## Overview

Bisulfite and enzymatic conversion turn unmethylated C into T, so reads need conversion-aware alignment and their own QC: conversion efficiency, M-bias at read ends and coverage of CpGs. This repository builds a **Snakemake + Pixi** pipeline that handles both chemistries:

1. **Trimming:** `Trim Galore` (adapter + quality trimming, library-specific clipping).
2. **Alignment:** `Bismark` (`Bowtie2` backend) against an in-silico converted GRCh38; deduplication with `deduplicate_bismark`.
3. **QC:** conversion efficiency from the lambda / pUC19 spike-ins, M-bias plots, CpG coverage distribution, `MultiQC`.
4. **Methylation Calling:** `MethylDackel` CpG extraction with M-bias-informed end trimming; bedGraph and `bsseq` objects.
5. **Differential Methylation:** single-CpG tests and DMRs with `DSS` (smoothing, dispersion shrinkage) and `dmrseq` (region-level FDR), annotated with `annotatr` (promoters, CpG islands/shores, enhancers).
6. **Validation:** WGBS vs. EM-seq concordance on the same reference sample, and comparison with public methylation calls.

---

## Pipeline Architecture

```text
FASTQ (WGBS or EM-seq, + lambda/pUC19 spike-ins)
  │
  ▼
[Trim Galore ─► FastQC]
  │
  ▼
[Bismark (Bowtie2) ─► deduplicate_bismark]
  │
  ├──► [Conversion rate · M-bias · CpG coverage ─► MultiQC]
  ▼
[MethylDackel extract (M-bias-trimmed) ─► bedGraph / bsseq]
  │
  ▼
[DSS DML/DMR + dmrseq DMRs ─► annotatr]
  │
  ▼
[WGBS vs EM-seq concordance + Quarto Methylation Report]
```

---

## Analytical Validation

*Will be populated upon completion of Phase 3.*

| Comparison | Metric | Result |
| :--- | :--- | :---: |
| **Conversion efficiency** (lambda spike-in) | % unmethylated C converted | *TBD* |
| **WGBS vs. EM-seq** (same sample, CpGs ≥ 10×) | Pearson r of β-values | *TBD* |
| **WGBS vs. EM-seq** | CpGs covered ≥ 10× | *TBD* |
| **DMR calling** (simulated DMRs spiked into real data) | Precision / recall | *TBD* |

---

## Project Roadmap & TODOs

### Phase 0: Environment
- [ ] `pixi.toml` + `pixi.lock`: `default` (Snakemake, Trim Galore, Bismark, Bowtie2, MethylDackel, MultiQC), `r` (DSS, dmrseq, bsseq, annotatr, Quarto).

### Phase 1: Data & References
- [ ] GRCh38 + lambda + pUC19 genome; `bismark_genome_preparation`.
- [ ] Select public WGBS and EM-seq runs of the same reference sample (SEQC2 epigenomics / GIAB HG002 EM-seq).
- [ ] Two-group design for DMR testing (e.g. ENCODE/Roadmap tissue pairs).
- [ ] *Test profile:* chr21 only, subsampled reads.

### Phase 2: Core Pipeline
- [ ] **`trim.smk`**, **`align.smk`** (Bismark + dedup), **`qc.smk`** (conversion, M-bias).
- [ ] **`extract.smk`:** MethylDackel with `--OT/--OB` trimming chosen from the M-bias plots.
- [ ] **`dmr.smk`:** DSS and dmrseq; annotatr annotation; overlap between callers.

### Phase 3: Validation & Reporting
- [ ] Concordance script for WGBS vs. EM-seq β-values and coverage.
- [ ] Simulated-DMR benchmark (`dmrseq::simDMRs`) for precision/recall.
- [ ] Quarto report: QC, global methylation profiles, DMR tables, genome-browser style region plots.

---

## Repository Structure

```text
wgbs-meth-smk/
├── pixi.toml / pixi.lock
├── config/          (config.yaml, config_test.yaml, samples.tsv)
├── workflow/
│   ├── Snakefile
│   ├── rules/       (trim, align, qc, extract, dmr, report)
│   └── scripts/     (dss.R, dmrseq.R, concordance.py, report.qmd)
└── README.md
```

---

## Quick Start (Target Interface)

```bash
git clone https://github.com/nesirli/wgbs-meth-smk.git
cd wgbs-meth-smk
pixi install --all
pixi run dry-run
pixi run test
```

---

## Disclaimer
Built for bioinformatics learning, portfolio demonstration and research benchmarking with public reference data.
