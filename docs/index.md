# Bioinformatics Wiki

Pipelines, Python + `pymisha` analysis tools, and deep-learning workflows for
chromatin / ChEC-seq genomics on the WEXAC LSF cluster.

## Workflow Map

<div class="grid cards" markdown>

-   :material-dna:{ .lg .middle } **1. Sequencing & Demux**

    ---

    Download runs from NovaSeq, pull enrichment or xGen UDI plate barcodes, and demultiplex Illumina (`bcl2fastq`) or Element AVITI (`bases2fastq`) runs.

    [:octicons-arrow-right-24: Sequencing](sequencing/index.md)

-   :material-source-branch:{ .lg .middle } **2. Pipelines**

    ---

    Run the unified CPU `checseq_misha_pipeline`, the shared lab BigWig ChEC-seq template, or the Barkai Lab TF Grammar pipeline on WEXAC LSF.

    [:octicons-arrow-right-24: Pipelines](pipelines/index.md)

-   :material-toolbox-outline:{ .lg .middle } **3. Python & Misha Tools**

    ---

    Audit, ingest, and browse Misha DBs (`mishactl`, `mishadb-browser`), discover & scan motifs (`mishamotifs`, `moodspy`, `pystreme`), analyze fragment V-plots (`pyvplot`), and build publication figures.

    [:octicons-arrow-right-24: Tools](tools/index.md)

-   :material-brain:{ .lg .middle } **4. Deep Learning**

    ---

    Train sequence-to-function Cherimoya (`>= 0.3.1`) models from BAMs on `short-gpu` and serve PyTorch CNNs live as `pymisha` virtual tracks with `pymisha_nn`.

    [:octicons-arrow-right-24: Deep Learning](deep_learning/index.md)

</div>

## WEXAC Environments

All compute runs on WEXAC compute nodes via `bsub` (never on the login node).

| Environment | Role | Key contents |
| --- | --- | --- |
| `seqtfun031` | Primary Python + `pymisha` + DL env | `pymisha`, `cherimoya ≥ 0.3.1`, `torch` (`cu126`), `macs3`, `mishactl`, `pyvplot`, `mishamotifs`, `moodspy`, plotting & `pymisha_nn` |
| `chec_align` | Read preprocessing & alignment | `cutadapt`, `bowtie2`, `samtools` (used by `checseq_misha_pipeline`) |
| `snakemake_runner` | Snakemake submission driver | `snakemake ≥ 8`, `snakemake-executor-plugin-cluster-generic` |
| `pystreme` (shared lab env) | Shared GPU motif QC | Pinned `pystreme` used by the shared lab BigWig ChEC-seq template |

!!! warning "WEXAC basics"
    - Submit all Python, alignment, peak calling, and ML jobs through `bsub` (`short`/`medium`/`long` for CPU, `short-gpu`/`long-gpu` for GPU).
    - GPU nodes run NVIDIA driver ≤ CUDA 12.6 — always use `cu126` PyTorch builds.
    - Call the env interpreter by full path inside LSF jobs (e.g. `/path/to/envs/seqtfun031/bin/python`) so `module load` doesn't shadow it.
