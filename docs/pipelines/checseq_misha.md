# ChEC-seq Misha Pipeline (`checseq_misha_pipeline`)

Unified (`mm10` + `hg38`) ChEC-seq Snakemake pipeline backed by
[`mishactl`](../tools/mishactl.md) and linked per-run Misha databases. It runs
**100% on CPU** (WEXAC `short` queue), skips BigWig/bedGraph intermediates, and
produces ready-to-mount Misha tracks, cached fragment stores (`pyvplot`), CPU de
novo motifs (`mishamotifs`), and stitched multi-modal QC reports.

## What Changed vs. the Legacy BigWig Template

| Aspect | [Shared Lab BigWig Template](chec_pipeline.md) | `checseq_misha_pipeline` |
| --- | --- | --- |
| Coverage outputs | BigWig (`bamCoverage`), bedGraphs, Parquet intermediates | Indexed Misha tracks directly from BAM (`bw20bin` 20-bp pileup + `bpres` 1-bp sparse 5′-cuts, optional replicate `_mean`) |
| Adapter trimming | Legacy `tat_adap.txt` (missing leading `A` overhang) | Corrected TruSeq A-tail `adapters/tat_adap_truseq_a.txt` (fixes `+2 bp` dovetail overhang on `<40 bp` fragments and `40–41 bp` spike) |
| Conda handling | Per-run `.snakemake/conda/` builds | `use-conda: False` — calls pinned envs directly (`chec_align`, `seqtfun031`) |
| Fragment geometry & BAM QC | None | Per-replicate [`pyvplot`](../tools/pyvplot.md) `.frags.npz` cache + 4-panel BAM QC (insert sizes, nucleosome phasogram/NRL, MACS3 FRiP) |
| De novo motifs | Opt-in GPU [`pystreme`](../tools/pystreme.md) | Pure-CPU [`mishamotifs`](../tools/mishamotifs.md) on `short` (GC+CpG-matched cCRE or dinucleotide-shuffled controls, spaced dimers, holdout + decoy centrality) |
| QC summary | Separate per-tool files | Stitched `combined_qc_report.html` / `.pdf`, per-sample `{id}.qc.pdf`, and `combined_qc.json` |

---

## 1. Initialize a Run Folder

No FASTQ copying or renaming is needed. `init_run.py` supports both Illumina
`*_S1_R1_001.fastq.gz` and plain `*_R1.fastq.gz` naming, and `--genome mm10` or
`--genome hg38`. Default normalization is `rpm` (override with `--normalize rp10m`
or `none`).

```bash
/path/to/envs/seqtfun031/bin/python \
  /path/to/checseq_misha_pipeline/init_run.py \
  --fastq-dir /path/to/fastqs \
  --run-dir /path/to/runs/my_run \
  --genome mm10 \
  --cell-line mesc \
  --group my_group \
  --derived-means
```

To process a subset of a shared FASTQ directory, pass one or more
case-insensitive `--match` globs:

```bash
/path/to/envs/seqtfun031/bin/python \
  /path/to/checseq_misha_pipeline/init_run.py \
  --fastq-dir /path/to/fastqs \
  --match "*hand1_tcf3*" \
  --run-dir /path/to/runs/my_run \
  --genome mm10 \
  --cell-line mesc \
  --group my_group \
  --derived-means
```

If you edit `factor` or `rep` labels in the generated `samples.tsv`, refresh
`mishadb.yaml` before running:

```bash
/path/to/envs/seqtfun031/bin/python \
  /path/to/checseq_misha_pipeline/init_run.py \
  --run-dir /path/to/runs/my_run \
  --refresh-manifest --derived-means
```

---

## 2. Run on WEXAC LSF

```bash
conda activate snakemake_runner
cd /path/to/runs/my_run

# Inspect the DAG first
snakemake all --profile profiles/lsf -n

# Run the full CPU pipeline
snakemake all --profile profiles/lsf

# Or run/refresh individual downstream stages
snakemake pyvplot_all --profile profiles/lsf
snakemake motifs_all --profile profiles/lsf
snakemake qc_all --profile profiles/lsf
```

!!! tip "Long runs & preemption"
    Run `snakemake` inside `tmux` or `screen` so SSH disconnects don't kill the
    submission driver. WEXAC `short` preemptions are handled automatically by
    `profiles/lsf/lsf_status.sh` and `mishactl apply` idempotency.

### Key Outputs

| Path | Contents |
| --- | --- |
| `mapped/{id}.bam` (+ `.bai`) | Aligned, sorted paired-end BAM |
| `cleaned_peaks/{id}.clean.narrowPeak` | Blacklist-filtered MACS3 peaks |
| `misha_db/` | Linked per-run Misha DB (`bw20bin`, `bpres`, optional `_mean`, `peaks`; 0 MB genome sequence overhead) |
| `results/pyvplot/{id}.frags.npz` | Sorted `pyvplot.FragmentStore` archive (reload in `<1 s` or open directly in [`mishadb-browser`](../tools/mishadb_browser.md)) |
| `results/qc/bam/{id}.pyvplot_qc.{pdf,png,json}` | 4-panel BAM QC (linear/log10 insert sizes, phasogram/NRL, MACS3 FRiP & retention) |
| `results/qc/chec/{id}.{pdf,png,chec_qc.json}` | 4-panel cut-level QC (blacklist/chrYM, multi-bin RPM, coverage tail, Read-1 ECDF) |
| `results/motifs/{id}.{motifs.pdf,summary.tsv,annotation.tsv,meme,sites.bed,provenance.tsv}` | CPU `mishamotifs` de novo motif discovery + H12CORE annotations |
| `results/qc/misha/{qc_report.html,qc.json}` | `mishactl` DB correlation & TSS/cCRE meta-profile dashboard (gates `mishactl promote --require-qc`) |
| `results/qc/combined_qc_report.{html,pdf}` & `combined/{id}.qc.pdf` | Stitched multi-modal QC report across all stages |

---

## 3. Mount `./misha_db` Instantly (Zero Copy)

Inspect the run immediately by layering `./misha_db` on top of your main genome
DB — no copying required:

=== "Python (`pymisha`)"

    ```python
    import pymisha as pm

    pm.gsetroot("/path/to/misha_db/mm10")
    pm.gdataset_load("/path/to/runs/my_run/misha_db", force=True)
    ```

=== "R (`misha`)"

    ```r
    library(misha)

    gsetroot("/path/to/misha_db/mm10")
    gdataset.load("/path/to/runs/my_run/misha_db", force = TRUE)
    ```

You can also browse the run interactively with
[`mishadb-browser`](../tools/mishadb_browser.md):

```bash
misha-browser \
  --db /path/to/misha_db/mm10 \
  --dataset /path/to/runs/my_run/misha_db \
  --frags-dir /path/to/runs/my_run/results/pyvplot
```

---

## 4. Audit & Promote Validated Tracks + Peaks

Once QC looks good, promote tracks and peak interval sets permanently into your
main DB with [`mishactl`](../tools/mishactl.md). Call `mishactl` by its full
env path so it works from any shell (even with `snakemake_runner` active):

```bash
MISHACTL=/path/to/envs/seqtfun031/bin/mishactl
RUN_DIR=/path/to/runs/my_run
MAIN_DB=/path/to/misha_db/mm10

# Optional audit check
"$MISHACTL" audit "$RUN_DIR/misha_db" --dataset "$MAIN_DB" --bsub

# Preview promotion (gated by qc.json; includes peak interval sets)
"$MISHACTL" promote \
  --from "$RUN_DIR/misha_db" \
  --to "$MAIN_DB" \
  --include-intervals \
  --require-qc "$RUN_DIR/results/qc/misha/qc.json" \
  --dry-run --bsub

# Execute promotion (add --prefix-map old.ns.=new.ns. to rename on copy)
"$MISHACTL" promote \
  --from "$RUN_DIR/misha_db" \
  --to "$MAIN_DB" \
  --include-intervals \
  --require-qc "$RUN_DIR/results/qc/misha/qc.json" \
  --bsub
```

### Updating Metadata or Adding Samples Later

Edit `samples.tsv`, refresh `mishadb.yaml` with
`init_run.py --run-dir "$RUN_DIR" --refresh-manifest --derived-means`, and either
re-run `snakemake all --profile profiles/lsf` (for new samples) or run
`"$MISHACTL" apply "$RUN_DIR/mishadb.yaml" --bsub` for metadata-only
`UPDATE_ATTRS` in milliseconds.
