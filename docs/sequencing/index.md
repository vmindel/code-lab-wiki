# Sequencing & Demultiplexing

Steps to get from a raw sequencing run to demultiplexed FASTQs on WEXAC.

## Workflow Order

1. **[Download Sequencing Data](download_sequencing.md)** — pull raw NovaSeq run folders from `stefan.weizmann.ac.il` into `RAWSEQ`.
2. **Pull Sample Index Sequences:**
   - **[Enrichment Primers (`felix_bcl2fastq`)](get_barcodes.md)** — generate `nova13_ss.csv` for standard enrichment primers (`dna1`, …).
   - **[UDI Barcodes for a Plate](get_barcodes_stubby.md)** — extract xGen 10nt UDI plate barcodes for Illumina (reverse-complement i5) or AVITI (forward i5).
3. **Demultiplex on WEXAC LSF:**
   - **[Illumina (`bcl2fastq`)](demultiplexing.md)** — convert NovaSeq BCLs to FASTQs.
   - **[Element AVITI (`bases2fastq`)](demultiplexing_aviti.md)** — demultiplex AVITI runs into lane-merged `R1`/`R2` FASTQs ready for `checseq_misha_pipeline`.
