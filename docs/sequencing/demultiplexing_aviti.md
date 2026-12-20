# Demultiplexing — Element AVITI (`bases2fastq`)

How to demultiplex an Element Biosciences **AVITI** run on WEXAC LSF using
`bases2fastq`, producing flat, lane-merged `{SampleName}_R1.fastq.gz` /
`_R2.fastq.gz` pairs ready for
[`checseq_misha_pipeline`](../pipelines/checseq_misha.md).

---

## 1. Prepare `RunManifest.csv`

Create a UTF-8 (no BOM, LF line endings) `RunManifest.csv` with a `[Samples]`
section:

```csv
[Samples]
SampleName,Index1,Index2
Sample_A_1,AGCTCTGTGA,GACACGTAAT
Sample_B_1,CTAGCTCCTG,GACATGTAGA
```

- **`SampleName`**: letters, digits, `_`, and `-` only (no spaces or special
  characters).
- **Index orientation**: AVITI expects **forward i5** in `Index2` — unlike
  Illumina NovaSeq (`bcl2fastq`), which reverse-complements i5. When pulling
  xGen 10nt UDI plate indices with [Get UDI Barcodes for a Plate](get_barcodes_stubby.md),
  pass `frw`:
  ```bash
  python /path/to/get_plate_indices.py <plate_number> ./plate_aviti.csv frw
  ```
- **Validate before submitting**: check that all `Index1` and `Index2` sequences
  are valid `[ACGT]` strings of the expected length, all sample names and index
  pairs are unique, and the minimum pairwise Hamming distance is **≥ 3** so
  1-mismatch assignment cannot clash.

---

## 2. Submit `bases2fastq` on WEXAC LSF

Save a job script inside your run folder (e.g. `jobs/demux_bases2fastq.sh`) and
submit with `bsub < jobs/demux_bases2fastq.sh`:

```bash
#!/bin/bash
#BSUB -J aviti_demux
#BSUB -q short
#BSUB -R "rusage[mem=96000]"
#BSUB -M 96000
#BSUB -R "affinity[thread*16]"
#BSUB -oo /path/to/run_dir/logs/demux.%J.log
#BSUB -eo /path/to/run_dir/logs/demux.%J.err

RUN_DIR="/path/to/run_dir"
RAW_DIR="$RUN_DIR/raw_data"
DEMUX_TMP="$RUN_DIR/demux.tmp"
DEMUX_OUT="$RUN_DIR/demux"

# Preemption / requeue guard: never overwrite a finished demux
if [ -f "$DEMUX_OUT/.COMPLETED" ] && [ -f "$DEMUX_OUT/RunStats.json" ]; then
    echo "[$(date -Is)] Demux already completed at $DEMUX_OUT; exiting cleanly."
    exit 0
fi

# Load module BEFORE enabling `set -u` (Lmod init may reference unset vars)
if ! type module >/dev/null 2>&1; then
    [ -f /etc/profile.d/modules.sh ] && source /etc/profile.d/modules.sh
fi
module load bases2fastq/2.2.2

set -euo pipefail

echo "=== Host: $(hostname) | Job: ${LSB_JOBID:-unknown} | Start: $(date -Is) ==="
bases2fastq --version

rm -rf "$DEMUX_TMP"
bases2fastq \
    -p 16 \
    -r "$RUN_DIR/RunManifest.csv" \
    --group-fastq \
    --no-projects \
    --num-unassigned 300 \
    --skip-qc-report \
    "$RAW_DIR" \
    "$DEMUX_TMP"

# Atomic promotion once verified
rm -rf "$DEMUX_OUT"
mv "$DEMUX_TMP" "$DEMUX_OUT"
touch "$DEMUX_OUT/.COMPLETED"
echo "=== Completed cleanly at $(date -Is) ==="
```

### Key `bases2fastq` Flags

| Flag | Purpose |
| --- | --- |
| `-p 16` | Threads — match `#BSUB -R "affinity[thread*16]"` |
| `-r RunManifest.csv` | Path to the AVITI sample manifest |
| `--group-fastq` | Merge lanes into one `R1` + `R2` pair per sample (`Samples/{SampleName}_R1.fastq.gz`, `_R2.fastq.gz`) |
| `--no-projects` | Flat `Samples/` output layout without nested project subdirectories |
| `--num-unassigned 300` | Record the top 300 unassigned index pairs in `UnassignedSequences.csv` (essential for debugging index swaps/orientation) |
| `--skip-qc-report` | Skip HTML/MultiQC report generation (faster and avoids EasyBuild `libpython3.10.so` issues on WEXAC) |

!!! warning "WEXAC module + `set -u` gotcha"
    Always run `module load bases2fastq/2.2.2` **before** `set -euo pipefail`.
    Lmod initialization on WEXAC can touch unset shell variables and exit early
    under `set -u`.

!!! tip "If you want the HTML QC report (without `--skip-qc-report`)"
    If MultiQC fails to load `libpython3.10.so.1.0`, prepend EasyBuild Python
    3.10's `lib` directory to `LD_LIBRARY_PATH` after loading the module.

---

## 3. Verify the Output

After `bases2fastq` finishes, check these four files inside `demux/`:

| File | What to check |
| --- | --- |
| `info/RunManifestErrors.json` | Must have **zero** `Error` entries (review any `Warning` entries). |
| `RunStats.json` | Overall `PercentAssignedReads`, `PercentMismatch`, and per-lane `I1IsReverseComplement` / `I2IsReverseComplement`. |
| `IndexAssignment.csv` | Per-sample polony counts & assignment %. **Gotcha:** contains separate rows for `Lane=1`, `Lane=2`, and `Lane=1+2` — filter to `Lane == "1+2"` so you don't double-count. |
| `Samples/{SampleName}_R{1,2}.fastq.gz` | Every expected sample has both non-empty, valid gzipped FASTQs. |

### Diagnosing Low Assignment (`UnassignedSequences.csv`)

If `PercentAssignedReads` is unexpectedly low or samples come back with zero
reads, inspect the top index pairs in `UnassignedSequences.csv` (filtering to
`Lane == "1+2"`). Compare them against your manifest under all five orientation
hypotheses:

1. `(I1, I2)` — exact match
2. `(I1_RC, I2)` — `Index1` reverse-complemented
3. `(I1, I2_RC)` — `Index2` reverse-complemented (common when Illumina rev-comp i5 was accidentally pasted instead of AVITI forward i5)
4. `(I1_RC, I2_RC)` — both reverse-complemented
5. **Swapped `(I2, I1)`** — `Index1` (i7) and `Index2` (i5) columns swapped in the input sample sheet

Fixing the column mapping / orientation in `RunManifest.csv` and re-running
resolves nearly all AVITI assignment drops immediately.

---

## 4. Handoff to ChEC-seq Processing

Because `--group-fastq --no-projects` writes flat
`demux/Samples/{SampleName}_R1.fastq.gz` and `_R2.fastq.gz` files, point
[`checseq_misha_pipeline`](../pipelines/checseq_misha.md) straight at
`demux/Samples` via `--fastq-dir` with no renaming or copying.
