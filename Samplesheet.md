# Samplesheet

TaxTriage uses a comma-separated samplesheet (`.csv`) to specify the input samples. This page describes the format, required and optional columns, metadata support, and sample types.

---

## Basic Format

The samplesheet must have a header row and at least the mandatory columns:

```
sample,platform,fastq_1,fastq_2,sequencing_summary,trim,type
NB03,OXFORD,examples/data/fastq_demux/NB03,,,FALSE,nasal
BC05_flu,OXFORD,examples/data/BC05.fastq.gz,,,FALSE,nasal
longreads,OXFORD,examples/data/nanosim_metagenome.fastq.gz,,,FALSE,gut
shortreads,ILLUMINA,examples/data/iss_reads_R1.fastq.gz,examples/data/iss_reads_R2.fastq.gz,,TRUE,blood
```

> ⚠️ **Sample names must be unique per row.** Spaces are automatically converted to underscores.

---

## Column Reference

| Column | Required | Description |
|---|---|---|
| `sample` | **MANDATORY** | Unique sample name. If the same name appears on multiple rows, those reads are concatenated before processing. Spaces are converted to `_`. |
| `platform` | **MANDATORY** | Sequencing platform: `ILLUMINA`, `OXFORD`, or `PACBIO`. Defaults to `ILLUMINA` if blank. Other platforms may work as a proxy but are not officially supported. |
| `fastq_1` | **MANDATORY** | Path to the primary FASTQ file (or directory if `--demux` is set). Must be gzipped (`.fastq.gz` or `.fq.gz`). |
| `fastq_2` | OPTIONAL | Path to the second FASTQ file for paired-end Illumina reads. Must be gzipped. |
| `sequencing_summary` | OPTIONAL | Path to a Nanopore sequencing summary file — enables pycoQC plots. |
| `trim` | OPTIONAL | `TRUE` or `FALSE` — whether to run adapter trimming on this sample. |
| `type` | OPTIONAL (Recommended) | Sample body site (e.g., `blood`, `stool`). Used for HMP-based filtering and pathogen annotation. See [Sample Types](#sample-types) below. |
| `positive` | OPTIONAL | Name of the positive control sample (matching `sample` column) to compare against. |
| `negative` | OPTIONAL | Name of the negative control sample to compare against. |

---

## Using Controls

You can specify positive and negative lab controls per sample:

```
sample,platform,fastq_1,fastq_2,sequencing_summary,trim,type,negative,positive
shortreads,ILLUMINA,examples/data/iss_reads_R1.fastq.gz,examples/data/iss_reads_R2.fastq.gz,,TRUE,blood,Negative Control Miseq,Positive Control Miseq
Positive Control Miseq,ILLUMINA,examples/data/controls/positive/pos_R1.fastq.gz,examples/data/controls/positive/pos_R2.fastq.gz,,FALSE,nasal,,
Negative Control Miseq,ILLUMINA,examples/data/controls/negative/neg_R1.fastq.gz,examples/data/controls/negative/neg_R2.fastq.gz,,FALSE,nasal,,
```

> ❗ A positive or negative control entry whose `sample` value doesn't appear in any other row is ignored — no comparison will occur for that row.

---

## Sample Types

The `type` column influences downstream filtering and annotation. Supported values:

| Value | HMP Filtering | Notes |
|---|---|---|
| `blood` | No | |
| `csf` | No | Cerebrospinal fluid |
| `sterile` | No | |
| `nasal` | No | |
| `oral` | Yes | Matches HMP oral dataset |
| `vaginal` | Yes | Matches HMP vaginal dataset |
| `gut` | Yes | Matches HMP gut dataset |
| `stool` | Yes | Matches HMP stool dataset |
| `skin` | Yes | Matches HMP skin dataset |
| `abscess` | No | |
| `lung` | No | |
| `ear` | No | |
| `sputum` | No | |
| `urine` | No | |

> If a type is not in this list or is left blank, the HMP distribution filtering step is skipped for that sample. The type still affects pathogen annotation labels in the final PDF.

---

## Metadata Support

You can enrich reports with metadata in two ways:

### Option 1: Extra Columns in the Samplesheet

Add any additional columns beyond the standard ones. They will appear in the report and can be used for filtering. Example:

```
sample,platform,fastq_1,type,altitude,collection_date
Sample_A,ILLUMINA,reads_R1.fastq.gz,blood,1200,2024-03-12
```

### Option 2: Separate Metadata CSV (`--meta`)

Provide a separate CSV file with at minimum a `sample` column matching your samplesheet:

```bash
--meta /path/to/metadata.csv
```

> ❗ Values in `--meta` take **priority** over samplesheet columns if there are conflicts.

### Recognized Metadata Columns

| Column | Used in Multi-Run Report | Description |
|---|---|---|
| `sample` | Yes | Must match samplesheet sample names |
| `run_id` | Yes | Groups samples by run in the ODR |
| `latitude` | Yes | Sample collection latitude for geospatial maps |
| `longitude` | Yes | Sample collection longitude |
| `collection_time` | Yes | Format: `YYYY-MM-DD HH:MM:SS` (e.g., `2024-03-12 09:45:00`) |
| Any other column | Yes | Included in report for filtering/display |

An example ODR showing metadata in action: [https://jhuapl-bio.github.io/taxtriage/](https://jhuapl-bio.github.io/taxtriage/)

---

## Running Without a Samplesheet (Single Sample)

For a quick single-sample run, skip the CSV and provide FASTQ files directly:

```bash
nextflow run main.nf \
  -profile test,docker -resume \
  --fastq_1 examples/data/iss_reads_R1.fastq.gz \
  --fastq_2 examples/data/iss_reads_R2.fastq.gz \
  --type blood \
  --sample my_sample
```

The pipeline will create a temporary samplesheet internally.

| Parameter | Required | Description |
|---|---|---|
| `--fastq_1` | Yes | Path to primary FASTQ file |
| `--fastq_2` | No | Path to second FASTQ (paired-end) |
| `--sample` | No | Sample name (defaults to FASTQ basename) |
| `--type` | No | Sample type (e.g., `blood`) |
| `--platform` | No | Platform (defaults to `ILLUMINA`) |

---

## Example Samplesheet

A full example is provided in the repository at [`examples/Samplesheet.csv`](https://github.com/jhuapl-bio/taxtriage/blob/main/examples/Samplesheet.csv).

---

## Next Steps

- [Running the Pipeline](Running-the-Pipeline) — how to pass your samplesheet to TaxTriage
- [CLI Parameters](CLI-Parameters) — full parameter reference
