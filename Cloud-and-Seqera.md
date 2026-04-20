# Cloud & Seqera

TaxTriage can be run on AWS cloud infrastructure using [Nextflow Tower / Seqera](https://cloud.tower.nf/). This page covers setup, launching jobs, and uploading data.

> ⚠️ Be aware of data sensitivity and compliance requirements before uploading sequencing data to cloud storage.

---

## Setup

### Step 1: Create a Seqera Account

1. Create an account at [cloud.tower.nf](https://cloud.tower.nf/)
2. Further documentation: [help.tower.nf](https://help.tower.nf/22.2/)

### Step 2: Request Access (JHU/APL Seqera Instance)

Send a request to **brian.merritt@jhuapl.edu** — access credentials for S3 buckets and the compute environment will be included in the reply.

### Step 3: Set Up a Compute Environment

If using the JHU/APL-provided Seqera instance, the compute environment is pre-configured. For your own Seqera account, follow the [official compute environment documentation](https://abhi18av.github.io/nf-tower-docs-orgs-and-teams/21.04.temp3/compute-envs/overview/) to connect your AWS account and configure billing.

> ⚠️ Make sure the compute environment matches the credentials you configured — mismatches cause job failures.

---

## Launching a Job from the Launchpad

### 1. Access the Launchpad

Click the dropdown in the top-left of Seqera and select your organization. There is also a "Shared" workspace visible to all users in the TASS program.

### 2. Select the TaxTriage Pipeline

The default pipeline is named **TASS** on the JHU/APL instance. It comes pre-loaded with default parameters for a quick test launch.

### 3. Configure Parameters

Expand the pipeline parameters in the launch interface. All parameters match the [CLI Parameters](CLI-Parameters) reference. For your own data, you must update paths to point to your S3 bucket.

### 4. Launch

Click **Launch** to start the pipeline. You will be redirected to the job list. 

Alternatively, click **Launch Settings** to review and edit the full JSON parameter set and select the Git branch before launching.

---

## Uploading Data to S3

All file paths in your samplesheet must be relative to your S3 bucket. You do **not** need to use full `s3://bucketname/...` paths within samplesheet fields — paths relative to the bucket root work.

**Steps:**

1. Create an S3 bucket with appropriate permissions for your Nextflow Tower compute environment
2. Upload your samplesheet and FASTQ files to the bucket
3. Reference the S3 paths in your samplesheet and parameters

Example samplesheet with S3 paths:

```
sample,platform,fastq_1,fastq_2,type
Sample_A,ILLUMINA,data/Sample_A_R1.fastq.gz,data/Sample_A_R2.fastq.gz,blood
```

---

## Monitoring Jobs

Within a running job you can:

- **View module status** — Each step shows a running/complete/failed icon
- **Check Execution Log** — See stdout/stderr in real time
- **Inspect individual modules** — Click any module name to see the exact command, resource usage, and log output

### Relaunching a Failed Job

1. Click the three-dot menu (⋮) on the failed job
2. Select **Resume**
3. Make any needed edits to parameters or samplesheet (S3 paths)
4. Click **Launch**

---

## Running the Pipeline Offline (Local Mode)

For scenarios without internet access or when running from a cloned local repo, see [Running the Pipeline → Offline Mode](Running-the-Pipeline#offline--no-internet-mode).

---

## Cost Considerations

- Most of the compute cost comes from the Kraken2 classification step and the alignment steps.
- Using `--low_memory` reduces RAM requirements but significantly increases runtime.
- Using `--subsample <N>` reduces both cost and runtime by limiting reads per sample.
- The `standard8` and `pluspf8` databases are good balance points between sensitivity and memory cost.
