# Pipelines

End-to-end Snakemake pipelines for processing ChEC-seq FASTQs on WEXAC LSF.

## Available Pipelines

- **[ChEC-seq Misha Pipeline (`checseq_misha_pipeline`)](checseq_misha.md)** — unified `mm10` + `hg38` CPU Snakemake pipeline backed by `mishactl`, linked per-run Misha DBs, `pyvplot` `.frags.npz` caches, CPU `mishamotifs`, and stitched multi-modal QC.
- **[ChEC-seq Pipeline (Shared Lab BigWig Template)](chec_pipeline.md)** — the shared lab Snakemake template (`Unsorted_processed/checseq_pipeline_template/`) producing BigWigs, cleaned MACS3 peaks, and opt-in GPU `pystreme` motif QC.
