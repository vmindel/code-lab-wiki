# Bioinformatics Wiki

Pipelines, Python + `pymisha` analysis tools, and deep-learning workflows for
chromatin / ChEC-seq genomics on the WEXAC LSF cluster.

## Workflow Map

| Stage | What happens | Section |
| --- | --- | --- |
| **1. Sequencing & Demux** | Download runs from NovaSeq, pull enrichment or xGen UDI plate barcodes, demultiplex (Illumina `bcl2fastq` / AVITI) | [Sequencing](sequencing/index.md) |
| **2. ChEC-seq Processing** | Align, call peaks, build linked Misha track DBs (or legacy BigWig tracks), run QC & motif discovery | [Pipelines](pipelines/index.md) |
| **3. Misha DB, Motifs & Plotting** | Audit/ingest/browse Misha DBs, scan & discover motifs, compute fragment V-plots, build browser tracks & heatmaps | [Tools](tools/index.md) |
| **4. Deep Learning** | Train sequence-to-function models (Cherimoya) from BAMs and serve PyTorch CNNs live as `pymisha` virtual tracks | [Deep Learning](deep_learning/index.md) |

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
    - Call the env interpreter by full path inside LSF jobs (e.g. `.../envs/seqtfun031/bin/python`) so `module load` doesn't shadow it.
