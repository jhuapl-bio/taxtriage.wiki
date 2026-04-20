# Running the Pipeline

This page covers the core execution patterns for TaxTriage — from the standard run command to profiles, offline mode, cloud execution, and background operation.

---

## Standard Run

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  --input samplesheet.csv \
  --outdir ./results \
  -profile docker \
  -resume
```

> ⚠️ For laptops and workstations, start with `-profile local,docker` to apply conservative resource defaults before tuning parameters manually.

Nextflow creates the following in your working directory:

```
work/               # Intermediate working files per process
<OUTDIR>/           # Final results (set via --outdir)
.nextflow_log       # Execution log
```

---

## Profiles

Profiles control resource allocation and container runtime. Multiple profiles can be chained with commas (order matters — later profiles override earlier ones):

```bash
-profile test,docker
```

### Container Profiles

| Profile | Description |
|---|---|
| `docker` | Use Docker for all containers |
| `singularity` | Use Singularity for all containers |

### Execution Profiles

| Profile | Description |
|---|---|
| `local` | Reduced resource limits for laptops/workstations |
| `test` | Minimal test dataset (pulls from GitHub) |
| `test_viral` | Test dataset with the viral Kraken2 database |
| `mce` | Uses the pathogen FASTA sheet for alignment (no Kraken2) |

---

## Key Execution Flags

| Flag | Description |
|---|---|
| `-resume` | Resume from the last successful step (uses Nextflow's cache) |
| `-latest` | Pull the latest commit from the specified branch |
| `-r main` | Use the `main` branch (or `stable`, or a version tag like `1.3.1`) |
| `-bg` | Run Nextflow in the background, detached from the terminal |

---

## Offline / No Internet Mode

For air-gapped environments, provide all remote resources as local files:

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  --input examples/Samplesheet.csv \
  --db "./k2_viral" \
  -r main -latest \
  --skip_kraken2 \
  --outdir tmp \
  --reference_fasta ./refer.fasta \
  --assembly examples/assembly_summary_refseq.txt \
  -profile local,docker \
  -resume --demux
```

Three files are required locally:
1. A Kraken2 database directory (or use `--skip_kraken2` with a local FASTA)
2. A reference FASTA file (`--reference_fasta`)
3. An NCBI assembly summary text file (`--assembly`)

> ⚠️ Nextflow may still attempt anonymous connections to AWS S3 by default. Configure AWS credentials or use `--assembly` to bypass NCBI lookups.

---

## Using a Local Database

To use a Kraken2 database already on your filesystem (e.g., a decompressed `k2_viral` directory):

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  --input examples/Samplesheet.csv \
  --db "./k2_viral" \
  -r main -latest \
  --outdir output_viral_local \
  -profile local,docker \
  -resume
```

For a full list of downloadable databases, see [CLI Parameters → Databases](CLI-Parameters#taxonomic-classification-and-databases).

---

## Resource Limits

Override memory and CPU defaults:

```bash
--max_memory 10GB    # Max RAM for the pipeline (primarily used by Kraken2)
--max_cpus 3         # Max CPU cores
--low_memory         # Read Kraken2 DB from disk instead of loading into RAM (slower)
```

---

## Removing Host Reads

To remove human reads before classification:

```bash
--remove_taxids "9606"          # Remove human reads via Kraken2 taxid
--remove_reference_file host.fasta  # Remove reads aligned to a host FASTA
--genome GRCh37                 # Auto-download an iGenomes host reference
```

---

## Using a Backup Reference FASTA

Ensure specific organisms are always aligned, regardless of Kraken2 results:

**Option A — Local FASTA file** (header must follow `>accession description` format):

```fasta
>NC_003663.2 Cowpox virus, complete genome
```

```bash
--reference_fasta ./my_references.fasta
```

**Option B — NCBI taxids** (requires internet):

```bash
--organisms "10243 2331"
```

---

## Reproducibility

Pin a specific pipeline version with `-r`:

```bash
nextflow run https://github.com/jhuapl-bio/taxtriage \
  -r 1.3.1 \
  --input samplesheet.csv \
  --outdir results \
  -profile docker
```

Version numbers are logged in all reports. Find releases at the [GitHub releases page](https://github.com/nf-core/taxtriage/releases).

---

## Running in the Background

Use Nextflow's built-in `-bg` flag to detach the process from your terminal:

```bash
nextflow run ... -bg
```

Alternatively, use `screen` or `tmux`:

```bash
screen -S taxtriage
# Run your nextflow command inside the screen session
# Detach: Ctrl+A, D
```

---

## Custom Configuration

### Overriding Container Versions

To use a different tool version for a specific process, create a custom config file:

```groovy
// custom.config
process {
  withName: 'KRAKEN2_KRAKEN2' {
    container = 'docker.io/biocontainers/kraken2:2.1.3--pl5321h9f5acd7_0'
  }
}
```

Pass it with:

```bash
-c custom.config
```

### Using Institutional nf-core Configs

Many HPC clusters have pre-configured profiles at [nf-core/configs](https://github.com/nf-core/configs). These are automatically loaded at runtime. Use:

```bash
-profile <institute>
```

---

## Next Steps

- [CLI Parameters](CLI-Parameters) — complete parameter reference
- [Cloud & Seqera](Cloud-and-Seqera) — AWS/Seqera Tower execution
- [Output](Output) — understanding your results
