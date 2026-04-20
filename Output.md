# Output

This page describes the files and directories produced by TaxTriage. All paths are relative to `--outdir` (your specified output folder).

---

## Most Important Files

These are the outputs you should review first after a successful run:

| File | Location | Description |
|---|---|---|
| Combined ODR PDF | `report/all.organisms.report.pdf` | All-sample Organism Discovery Report with confidence-ranked pathogen table |
| Per-sample ODR PDF | `report/<sample>.organisms.report.pdf` | Single-sample ODR |
| Interactive Comparison | `report/all.comparison.report.html` | Multi-sample comparison view |
| MultiQC Report | `report/multiqc_report.html` | QC stats and alignment metrics across all samples |
| Krona Plot | `report/combined_krona_kreports.html` | Interactive radial abundance visualization from Kraken2 |
| Microbial Sheet | `report/<sample\|all>.report.txt` | Full tabular data backing the ODR PDF |

---

## Directory Structure

```
<OUTDIR>/
├── report/
│   ├── all.odr.pdf          # Combined Organism Discovery Report
│   ├── <sample>.odr.pdf     # Per-sample ODR
│   ├── all.odr.html        # Multi-sample comparison
│   ├── multiqc_report.html               # MultiQC report
│   ├── combined_krona_kreports.html      # Krona plot
│   ├── all.odr.txt                    # Combined microbial sheet
│   ├── all.odr.xlsx                    # Combined microbial xlsx sheets
│   └── <sample>.odr.txt              # Per-sample microbial sheet
│
├── alignments/
│   ├── <sample>.bam                      # Post-alignment BAM file
│   └── <sample>.histo.txt               # Coverage histogram (v1.3.0+)
│
├── samtools/
│   ├── <sample>.txt                      # Per-reference coverage
│   └── <sample>.tsv                      # Per-position depth (col 3 = depth at pos col 2)
│
├── bcftools/                             # (--reference_assembly only)
│   ├── <sample>.<taxid>.vcf.gz          # Variant calls
│   └── <sample>.consensus.fa            # Consensus assembly
│
├── fastqc/                              # (Illumina)
│   ├── *_fastqc.html
│   └── *_fastqc.zip
│
├── nanoplot/                            # (ONT)
│
├── mergedkrakenreport/
│   └── krakenreport.merged_mqc.tsv      # Top hits per sample from Kraken2
│
├── tops/
│   └── <sample>.top_report.tsv          # Per-sample top hits table
│
├── download/
│   └── <sample>.output.references.fasta # Downloaded reference sequences
│
└── pipeline_info/
    ├── execution_report.html
    ├── execution_timeline.html
    ├── execution_trace.txt
    ├── pipeline_dag.svg
    └── software_versions.yml
```

---

## Output File Details

### FastQC (`fastqc/`)

Standard FastQC outputs for Illumina samples:

- `*_fastqc.html` — Interactive quality metrics report
- `*_fastqc.zip` — Archived report with raw data

> Note: FastQC in the MultiQC report shows **untrimmed** reads and may contain adapter sequences.

**Sequence count distribution:**
![FastQC sequence counts](images/mqc_fastqc_counts.png)

**Mean quality scores:**
![FastQC mean quality](images/mqc_fastqc_quality.png)

**Adapter content:**
![FastQC adapter content](images/mqc_fastqc_adapter.png)

### MultiQC (`report/multiqc_report.html`)

Aggregated report across all samples, including:
- FastQC / NanoPlot summaries
- Alignment statistics from samtools
- Kraken2 classification summary
- Software version traceability

### Organism Discovery Report PDF

The main deliverable. Example report:

<img src="images/pathogens.report.example.png" width="60%">

 Each table row is one detected organism with the following key columns:

| Column | Description |
|---|---|
| **Detected Organism** | Organism name |
| **Specimen ID** | NCBI Taxid |
| **Sample Type** | body site (blood, stool, etc.) |
| **% Reads** | Percentage of total reads assigned |
| **# Reads Aligned** | Reads mapped above minimum MAPQ |
| **% Aligned Reads** | Fraction of dataset aligned |
| **Coverage** | Fraction of reference genome covered |
| **HHS Percentile** | Abundance rank vs. HMP healthy human dataset |
| **IsAnnotated** | Present in pathogen sheet |
| **Microbial Category** | Unknown / Commensal / Primary / Opportunistic / Potential |
| **High Consequence** | Always shown in PDF regardless of TASS cutoff |
| **Gini Coefficient** | Coverage distribution inequality (0=uneven, 1=uniform) |
| **Mean BaseQ** | Average base quality across aligned reads |
| **Mean MapQ** | Average mapping quality of aligned reads |
| **Mean Coverage** | Mean coverage across all contigs/chromosomes |
| **Mean Depth** | Mean depth across all positions |
| **Minhash Score** | False-positive penalty score |
| **Breadth Weight Score** | Log-based breadth of coverage component |
| **TASS Score** | Final combined confidence score (0–1) |
| **K2 Reads** | Number of Kraken2-assigned reads |
| **Siblings Score** | Read abundance vs. related organisms in same genus |

See [TASS Scoring](TASS-Scoring) for full definitions of each metric.

### Microbial Sheet (`report/<sample>.report.txt`)

Tabular plain-text version of the ODR data. Contains all organisms including commensals and potentials regardless of `--show_commensals` / `--show_potentials` flags. The `.paths.txt` sibling file lists organisms hidden from the PDF.

### BAM Files (`alignments/<sample>.bam`)

Post-alignment BAM files for all top hit organisms. Can be viewed in IGV or any BAM-compatible viewer.

### Depth File (`samtools/<sample>.tsv`)

Per-position depth table with columns: `chrom`, `position`, `depth`. Each chromosome/contig/scaffold from the organism's assembly is represented.

### Variant Files (`bcftools/`) — Optional

Available when `--reference_assembly` is enabled:
- VCF files with variant calls per taxid
- Consensus FASTA assembled from the reference + variants

---

## Pathogen Sheet

The pipeline uses a curated pathogen annotation sheet with ~1,600 taxa at [`assets/pathogen_sheet.csv`](https://github.com/jhuapl-bio/taxtriage/blob/main/assets/pathogen_sheet.csv).

### Updating the Pathogen Sheet

You can modify the sheet or provide your own with `--pathogens`. Required columns:

1. `name` — Organism name (doesn't need to match NCBI exactly)
2. `taxid` — NCBI taxonomy ID
3. `general_classification` — `Primary`, `Opportunistic`, `Potential`, or `Commensal`
4. `high_consequence` — `TRUE`/`FALSE` — always shown in PDF regardless of TASS score

Optional but recommended:
- `pathogenic_sites` — Comma-separated body sites where this organism is pathogenic
- `commensal_sites` — Sites where this organism is commensal (overrides general classification for those sites)

To request new organisms be added to the default sheet, open a GitHub issue.

---

## Working Directory (`work/`)

Nextflow stores all intermediate process files in `work/`. These are **not** final outputs but are used when resuming a pipeline with `-resume`.

To free disk space after a successful run:

```bash
rm -rf work/
```

> ⚠️ Deleting `work/` prevents future `-resume` from reusing cached results.
