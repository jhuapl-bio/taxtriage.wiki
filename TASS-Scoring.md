# TASS Scoring

**TASS** stands for **Threat Agnostic Sentinel Surveillance**. The TASS score is a confidence metric between **0 and 1** assigned to each organism detected in TaxTriage. A higher score means greater confidence that the organism is genuinely present in the sample (as opposed to a false positive from cross-mapping, contamination, or low read depth).

---

## Overview

The scoring pipeline takes raw alignment data and proceeds through three stages:

1. **Input Parsing & Per-Reference Stats** (`match_paths.py`) — Extract alignment metrics from BAM, depth/bedgraph, and FASTA files
2. **Conflict Resolution & Signature Comparison** (`conflict_regions.py`) — Detect and handle cross-mapping between closely related organisms
3. **Score Computation** (`optimize_weights.py`) — Calculate individual feature scores and combine them into the final TASS score

### Input Files

| File | Purpose |
|---|---|
| BAM (`.bam`) | Aligned reads — source of read counts, MAPQ, and coverage |
| BEDGRAPH / Depth (`.bedgraph`, `.depth`) | Per-position coverage depth |
| FASTA (`.fasta`, `.fa`) | Reference sequences for k-mer signature comparison |
| Match file (`.tsv`) | Maps accession IDs to taxid and organism name |
| Kraken2 report (optional) | Independent classification for cross-validation |
| HMP distributions (optional) | Human Microbiome Project abundance distributions |

---

## Stage 1: Input Parsing and Per-Reference Stats

### BAM Processing

From the BAM file, the pipeline extracts per-reference:

- **`numreads`** — Primary, non-supplementary alignments
- **`meanmapq`** — Average MAPQ across aligned reads
- **`highmapq_fraction`** — Fraction of reads with MAPQ ≥ threshold (default: 5)
- **`covered_regions`** — List of `(start, end, depth)` intervals from the bedgraph

### Coverage Calculation

```
covered_bases = Σ (end - start + 1) for all regions where depth > 0
coverage      = covered_bases / reference_length
```

### Abundance Normalization (RPM / RPKM)

Raw read counts are normalized to account for total library size and genome length:

```
RPM  = numreads / (total_reads / 1,000,000)
RPKM = numreads / ((total_reads / 1,000,000) × (reference_length / 1,000))
```

### MAPQ Normalization

MAPQ scores are rescaled to [0, 1]:

```
mapq_score = (mapq - 0) / (60 - 0)   [clipped to 0–1]
```

---

## Stage 2: Conflict Region Detection

### The Cross-Mapping Problem

Closely related organisms (e.g., *E. coli* and *Shigella*) share large genomic regions. Reads from one organism can legitimately align to the other, inflating the apparent confidence for organisms that may not be present. This stage identifies and removes a proportional share of those ambiguous reads.

### Region Merging

Raw bedgraph intervals are merged into larger contiguous regions using the `"jump"` strategy. Adjacent intervals are grouped when:

1. The depth change between intervals is ≤ the 97.5th percentile of depth
2. The gap between intervals is ≤ 10% of the reference length (adjustable via `--gap_allowance`)
3. The merged group doesn't exceed `max_group_size` intervals

The result is a smaller set of meaningful regions per reference, each described by `(chrom, start, end, mean_depth)`.

### K-mer Signature Comparison

When `--compare_references` is active, the pipeline:
1. Tiles the reference FASTA into fixed-size windows
2. Builds k-mer sketches (MinHash signatures) per window
3. Computes Jaccard similarity between organisms' signatures
4. Identifies shared genomic regions as candidate false-positive sources

Reads in high-similarity regions are penalized proportionally, and this adjustment feeds into the **Minhash Score**.

---

## Stage 3: Score Computation

The final TASS score is a weighted sum of individual component scores, each normalized to [0, 1]:

### Component Scores

#### Breadth of Coverage Score

Measures how much of the reference genome is covered by aligned reads:

```
breadth_score = log(coverage + ε) / log(1 + ε)
```

Controlled by `--breadth_weight`. *This is active by default and contributes the most to the final score.*

#### Gini Coefficient (ADFS — Alignment Depth and Flatness Score)

Measures the inequality of depth distribution across all chromosomes/contigs in the assembly. Derived from economics' Gini inequality index:

- **1.0** = perfectly uniform depth distribution (high confidence)
- **0.0** = all reads piled into one small region (low confidence)

The Gini coefficient penalizes cases where a large number of reads all map to the same small region — a hallmark of false positives.

Controlled by `--gini_weight`. *Active by default.*

#### Minhash Score

Combines the proportion of reads removed during conflict detection and the change in breadth of coverage:

```
minhash_score = (fraction_reads_removed + breadth_change) / 2
```

This penalizes organisms where most supporting reads were found to be cross-mapping from a related organism.

Controlled by `--minhash_weight`. *Active by default.*

#### MAPQ Score

Normalized average mapping quality across all aligned reads (see MAPQ normalization formula above).

Controlled by `--mapq_weight`. *Disabled by default.*

#### HMP Percentile Score

Compares the organism's observed abundance against the distribution from the [Human Microbiome Project (HMP)](https://hmpdacc.org/) for the given body site:

- Organisms with an abundance consistent with a healthy human baseline score low (likely commensal)
- Organisms with an unusually high or atypical abundance score high
- Organisms not found in the HMP dataset for that body site are treated as irregular

Controlled by `--hmp_weight`. *Recommend disabling for unknown sample types.*

#### Siblings Score

Compares the read alignment abundance of a detected species against all other species within the same genus. A species that dominates its genus receives a higher score.

#### Disparity Score

Ratio of reads aligned for this organism versus all other aligned organisms in the sample. A bonus for organisms that account for a larger share of total alignments.

Controlled by `--disparity_score_weight`. *Unused by default.*

### Final Score Formula

```
TASS = (breadth_weight × breadth_score)
     + (gini_weight × gini_score)
     + (minhash_weight × minhash_score)
     + (mapq_weight × mapq_score)          [if enabled]
     + (hmp_weight × hmp_score)            [if enabled]
     + (disparity_score_weight × disparity) [if enabled]
```

All weights are normalized so the total sums to 1.0. The result is clipped to [0, 1].

---

## Clinically-Derived Automatic Weights

By default, TaxTriage loads optimal weights from `assets/sampletype_best_thresholds.json`, which were derived by benchmarking against clinical datasets. These are automatically selected based on your `--type` and `--platform` settings.

To disable and use manual or default weights:

```bash
--disable_auto_weights
```

To use a custom thresholds file:

```bash
--thresholds_json /path/to/my_thresholds.json
```

---

## High-Consequence Organisms

Organisms flagged as `high_consequence = TRUE` in the pathogen sheet will **always** appear in the ODR PDF, regardless of their TASS score or the `--min_conf` threshold. This ensures that clinically critical organisms are never silently filtered.

---

## Interpreting the TASS Score

| Score Range | Interpretation |
|---|---|
| 0.8 – 1.0 | High confidence — strong alignment evidence across the genome |
| 0.5 – 0.8 | Moderate confidence — review coverage distribution |
| 0.2 – 0.5 | Low confidence — possible cross-mapping or insufficient depth |
| < 0.2 | Very low confidence — likely false positive or incidental |

> Use `--min_conf` to set a minimum TASS score for inclusion in the PDF report.

---

## HMP Distributions

The HMP percentile is calculated using all publicly available healthy human subjects from the [Human Microbiome Project](https://hmpdacc.org/). Abundance statistics are extracted from NCBI SRA metadata for each body site. A default z-score of 1.5 marks irregularities outside expected bounds.

An organism **not found** in the HMP dataset for a given body site is treated as irregular regardless of relative abundance.

---

## Further Reading

- [Original TaxTriage paper](https://doi.org/10.1093/bioinformatics/btag119)
- [TASS scoring source code](https://github.com/jhuapl-bio/taxtriage/tree/main/bin)
- [Gini coefficient in biology (Cell Systems)](https://www.cell.com/cell-systems/pdf/S2405-4712(18)30003-6.pdf)
