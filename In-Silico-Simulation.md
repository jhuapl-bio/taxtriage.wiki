# In-Silico Simulation

TaxTriage can benchmark itself by generating synthetic sequencing reads from the organisms it detects, re-running alignment on those reads, and computing precision/recall/F1 metrics. This helps assess sensitivity and specificity for a given sample's microbial composition.

---

## Overview

The in-silico simulation pipeline:

1. Takes the Kraken2 top-hit organisms from each real sample
2. Generates synthetic reads using InSilicoSeq (Illumina) and/or NanoSim (ONT)
3. Runs those synthetic reads through the standard alignment pipeline
4. Compares alignment results to the real sample's results
5. Reports precision, recall, F1, and accuracy in the ODR

Two simulators can be run independently or together:

- **InSilicoSeq (ISS)** — Illumina paired-end reads with realistic error profiles
- **NanoSim** — ONT long reads with configurable error models

When both are enabled, the ODR displays one metrics table per simulator.

---

## Pipeline Architecture

```
Real Sample
  ├── Kraken2 ──> top_report.tsv
  ├── Reference Prep ──> merged_taxid.tsv + reference FASTAs
  │
MAKE_SIMULATED_SAMPLES
  ├── Discovers ALL organisms from FASTA + merged_taxid (not just Kraken2 top 3)
  ├── Builds per-accession abundance profile
  └── Outputs: abundance.tsv + reference.fasta per simulated sample
        │
        ├── INSILICOSEQ_SIMULATE (if --generate_iss)
        │      Produces: {sample}_insilico_iss_R1.fastq.gz, _R2.fastq.gz
        │      Platform: ILLUMINA, paired-end
        │
        └── PREPARE_NANOSIM_INPUTS → NANOSIM_SIMULATE (if --generate_nanosim)
               Produces: {sample}_insilico_nanosim*.fastq.gz
               Platform: OXFORD, single-end
                 │
        Injected into channel as new samples
                 │
        ALIGNMENT (standard pipeline — same containers as real samples)
                 │
        REPORT (3-way branch: control / insilico / non-control)
          ├── Insilico ──> ALIGNMENT_PER_SAMPLE_INSILICO ──> insilico JSONs
          └── Non-control ──> ALIGNMENT_PER_SAMPLE (receives insilico JSONs)
                              │
                       match_paths.py computes fold-changes & missing organisms
                              │
                       create_report.py renders per-type metrics tables
```

---

## Parameters

### Simulation Control

| Parameter | Default | Description |
|---|---|---|
| `--generate_iss` | `false` | Enable Illumina simulation via InSilicoSeq |
| `--generate_nanosim` | `false` | Enable ONT simulation via NanoSim |
| `--sim_nreads` | `100000` | Total number of reads to simulate per sample |
| `--sim_nsamples` | `1` | Number of simulated sample variants per real sample |
| `--sim_ranks` | `'S S1 S2 S3'` | Kraken2 rank codes to include from the top report |
| `--sim_minreads` | `3` | Minimum `clade_fragments_covered` threshold for organism inclusion |
| `--sim_exclude_taxids` | `'9606'` | Comma-separated taxids to exclude (default: human) |
| `--sim_include_taxids` | `''` | Taxids to force-include regardless of filters |
| `--sim_abundance` | — | Optional custom abundance TSV file (bypasses Kraken2 report parsing) |
| `--sim_random_abundance` | `false` | Use Dirichlet random sampling instead of observed abundance proportions |

### ISS-Specific Parameters

| Parameter | Default | Description |
|---|---|---|
| `--iss_model` | `'miseq'` | Error profile model. Options: `miseq`, `hiseq`, `novaseq` |

### NanoSim-Specific Parameters

| Parameter | Default | Description |
|---|---|---|
| `--nanosim_training` | required | Path to NanoSim training model directory |
| `--nanosim_base` | `'training'` | Base filename for model files in the training directory |
| `--sim_ont_divisor` | `40` | Divisor to compute ONT read count: `ont_nreads = sim_nreads / sim_ont_divisor` |

---

## Example: Running ISS Simulation

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  --input samplesheet.csv \
  --outdir results \
  --db viral --download_db \
  --generate_iss \
  --iss_model miseq \
  --sim_nreads 200000 \
  -profile docker -resume
```

## Example: Running NanoSim Simulation

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  --input samplesheet.csv \
  --outdir results \
  --db viral --download_db \
  --generate_nanosim \
  --nanosim_training /path/to/nanosim_model \
  --nanosim_base training \
  -profile docker -resume
```

---

## Interpreting Simulation Metrics

After the pipeline completes, the ODR will include an in-silico benchmarking table with the following columns:

| Metric | Description |
|---|---|
| **Precision** | Fraction of aligned organisms that are truly present (true positives / (true positives + false positives)) |
| **Recall** | Fraction of simulated organisms that were detected (true positives / (true positives + false negatives)) |
| **F1 Score** | Harmonic mean of precision and recall |
| **Accuracy** | Overall fraction of organisms correctly classified |
| **Fold Change** | Ratio of simulated organism abundance to detected abundance |
| **Missing Organisms** | Organisms in the simulated ground truth that TaxTriage did not detect |

---

## Notes and Limitations

- In-silico samples are treated as separate samples in the pipeline, using the same alignment containers and reference FASTAs as the real sample they were derived from.
- NanoSim requires a pre-trained error model — the model must be appropriate for your sequencing chemistry.
- Simulated organisms are derived from all FASTA references in the top hits set, not just the top 3 from Kraken2.
- Use `--sim_exclude_taxids '9606'` (default) to exclude human reads from the simulated data.
- Random abundance mode (`--sim_random_abundance`) uses Dirichlet sampling, which is useful for stress-testing the pipeline with non-natural compositions.
