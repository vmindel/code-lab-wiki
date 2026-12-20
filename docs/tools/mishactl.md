# `mishactl` — Declarative Misha DB Audit, QC & Ingest

`mishactl` is a CLI and Python library on top of `pymisha >= 0.27.0`
(`seqtfun031`) for managing Misha track databases safely on WEXAC / LSF:
zero-manifest auditing, metadata repair, advisory QC dashboards, declarative
idempotent ingest (`mishadb.yaml`), and QC-gated track promotion.

## WEXAC / LSF Execution Model

`mishactl` enforces WEXAC's login-node policy automatically:

- Running `audit`, `fix-attrs`, `plan`, `apply`, `qc`, `chec-qc`, or `promote`
  directly on a login node exits with a reminder to pass `--bsub`.
- Pass `--bsub` on **any** subcommand to write a reproducible job script under
  `.mishactl_jobs/`, set `PYTHONNOUSERSITE=1`, invoke `seqtfun031`'s Python, and
  submit via LSF.
- Inside compute jobs, `pymisha.CONFIG["max_processes"]` is capped to the job's
  bound CPU affinity (`affinity[thread*N]`), and mutating commands coordinate
  across GPFS nodes via a POSIX lock (`<db>/.mishactl.lock`) held only during
  atomic directory swaps.

### Shared LSF Flags

| Flag | Default | Meaning |
| --- | --- | --- |
| `--bsub` | off | Submit as a WEXAC LSF job |
| `--queue` | `short` | `short`, `medium`, `long`, `short-gpu`, `long-gpu` |
| `--mem` | `16000` | Memory request & limit in MB (`rusage[mem=N]` + `-M N`) |
| `--threads` | `4` | Bound CPU threads (`affinity[thread*N]`) |
| `--job-name` | `mishactl_<cmd>` | LSF job name |
| `--python` | env default | Full interpreter path (overridable via `MISHACTL_PYTHON`) |
| `--local` | off | Bypass compute-node check (dedicated workstations only) |

---

## Core Commands

### 1. `audit` & `fix-attrs` — Inspect and Repair Metadata

Zero-manifest inspection of disk usage by namespace, indexed vs. legacy storage,
and metadata consistency (`CELL_LINE_MISMATCH`, `FACTOR_NAME_MISMATCH`,
`SOURCE_NAME_MISMATCH`, `SYNONYM_DRIFT`, `UNINDEXED_TRACK`, `STALE_TEMP_TRACK`).

```bash
# Inspect DB, export editable attributes TSV, and generate a starter manifest
mishactl audit /path/to/misha_db \
  --namespace-depth 4 \
  --export-attrs attrs.tsv \
  --init-manifest mishadb.yaml \
  --bsub

# After editing attrs.tsv, preview and apply bulk attribute repairs
mishactl fix-attrs /path/to/misha_db attrs.tsv --dry-run --bsub
mishactl fix-attrs /path/to/misha_db attrs.tsv --bsub
```

Read-only DB attributes are skipped automatically (never crash). Suppress a
verified per-track warning (e.g., documented tube swap) via the
`mishactl.ignore_lint` attribute.

### 2. `qc` & `chec-qc` — Advisory QC Dashboards

`mishactl qc` produces a self-contained `qc_report.html` (clustered correlation
heatmaps, TSS/cCRE meta-profiles, sortable table; zero CDN dependencies) and
machine-readable `qc.json`. Flags `EMPTY_TRACK`, `POSSIBLE_SWAP`, `LOW_REP_COR`,
and `SCALE_OUTLIER`.

```bash
# Batched DB QC
mishactl qc /path/to/misha_db \
  --match "cell.chec.group.bw20bin.*" \
  --chroms autosomes \
  --out-dir qc_out \
  --bsub

# Single-pass cut-level BAM QC (4-panel PDF + JSON folded into qc via --chec-qc-dir)
mishactl chec-qc /path/to/sample.bam \
  --sample sample_1 \
  --mask /path/to/blacklist.bed \
  --out-pdf qc/sample_1.pdf \
  --out-json qc/sample_1.chec_qc.json \
  --bsub --threads 4 --mem 12000
```

`--chroms` supports `autosomes` (handles both mammalian autosomes and yeast
nuclear chromosomes), `all` (drops mito contigs including `MT`/`NC_001224.1`),
or an explicit subset like `chr1,chr2,chr3` for fast 1–2 min cohort checks.

### 3. `plan` & `apply` — Declarative Idempotent Ingest

Diff `mishadb.yaml` against DB state (`CREATE`, `REBUILD`, `UPDATE_ATTRS`,
`UNCHANGED`, `MISSING_SOURCE`, `ORPHAN`), then materialize tracks atomically
with backup-and-swap rollback.

```bash
mishactl plan mishadb.yaml --bsub
mishactl apply mishadb.yaml --only "cell.chec.*" --dry-run --bsub
mishactl apply mishadb.yaml --only "cell.chec.*" --bsub

# Fan out large batches across an N-task LSF job array (auto-chains derived/prune Stage 2)
mishactl apply mishadb.yaml --bsub --shards 16 --mem 24000 --threads 4
```

- **Fast fingerprinting:** hashes `file_size + SHA-256(first 1 MiB + last 1 MiB)`
  (override with `--strict-hash`). Metadata-only edits trigger instant
  `UPDATE_ATTRS` instead of rebuilding tracks.
- **Archived sources:** existing tracks whose raw BAM/BigWig was later archived
  are reported as `MISSING_SOURCE` — `apply` keeps the track intact and still
  applies attribute edits.
- **`--prune` safety:** refused unless `project:` is set in the manifest, and
  only prunes tracks stamped with that matching `mishactl.project`.

### 4. `promote` — Stage & Gate Tracks Across Namespaces or DBs

```bash
# Within-DB namespace move
mishactl promote \
  --from /path/to/misha_db \
  --match "dev.chec.*" \
  --prefix-map dev.chec.=cell.chec. \
  --move --dry-run --bsub

# Cross-DB QC-gated copy (including peak interval sets)
mishactl promote \
  --from /path/to/runs/my_run/misha_db \
  --to /path/to/misha_db/mm10 \
  --include-intervals \
  --require-qc /path/to/runs/my_run/results/qc/misha/qc.json \
  --dry-run --bsub
```

`--require-qc` verifies `qc.json` came from `--from` and blocks `FAIL` tracks
(add `--strict-qc` to also block `WARN`). Promoted tracks have `mishactl.managed`
set to `"promoted"` so future staging `--prune` runs never touch them.

---

## Manifest Reference (`mishadb.yaml`)

```yaml
version: 1
db: ./misha_db                          # Linked per-run DB (created via gdb_create_linked on apply)
parent_db: /path/to/misha_db/mm10       # Shares sequence at 0 MB disk overhead
project: my_chec_run                    # Required for --prune safety
indexed: true

datasets:
  - /path/to/misha_db/mm10              # Read-only annotations (tss, cres, masks)

required_attrs: [assay, cell_line, factor, rep, source]

presets:
  chec_masked:
    extends: chec_pair
    normalize: rpm                      # none | rpm | rp10m | scale_column
    mask: /path/to/blacklist.bed
    zero_masked: true

sample_sheets:
  - path: samples.tsv
    preset: chec_masked
    name_template: "{cell_line}.{assay}.{group}.bw20bin.{factor}_{rep}"
    sparse_name_template: "{cell_line}.{assay}.{group}.bpres.{factor}_{rep}"
    file_column: bam_path
    peaks_column: peaks_path
    peaks_name_template: "{cell_line}.{assay}.{group}.peaks.{factor}_{rep}"
    attr_columns: [assay, cell_line, factor, rep]

derived:
  - name: cell.chec.group.bw20bin.tf_mean
    op: mean                            # mean | sum | log2_ratio | expr
    inputs:
      - cell.chec.group.bw20bin.tf_1
      - cell.chec.group.bw20bin.tf_2
    iterator: 20
    na_as_zero: true
```

### Built-In Presets

| Preset | Output tracks | `remove_dups` | `min_mapq` | `normalize` | `defval` |
| --- | --- | --- | --- | --- | --- |
| `chec_pair` | 20-bp dense paired pileup + 1-bp sparse 5′-cut (`bpres`) | `false` | `0` | `rpm` | `0.0` |
| `chec_sparse` | 1-bp sparse 5′-cut track only | `false` | `0` | `rpm` | `0.0` |
| `atac` / `chip` | 20-bp dense paired fragment pileup | `true` | `20` | `rpm` | `0.0` |
| `bw20` | 20-bp dense import from BigWig / bedGraph | `false` | — | `none` | `0.0` |
| `bw20_continuous` | 20-bp continuous BigWig (phyloP, ratios, scores) | `false` | — | `none` | `nan` |
| `parquet` | 20-bp single-column Parquet import | `false` | — | `none` | `nan` |

Yeast (`sacCer3` / R64) DBs are auto-detected (both UCSC `chrI`–`chrXVI` and
RefSeq `NC_001133.9`–`NC_001148.4` naming, with default required attrs
`assay, strain, factor, rep, source`).

---

## Python API

```python
import mishactl

# Run on a compute node (never login node)
report = mishactl.audit_db("/path/to/misha_db", match=["cell.chec.*"], namespace_depth=4)
qc = mishactl.run_qc("/path/to/misha_db", match=["cell.chec.group.bw20bin.*"], chroms="autosomes")
mishactl.write_qc_outputs(qc, html_path="qc_report.html", json_path="qc.json")

manifest = mishactl.load_manifest("mishadb.yaml")
plan = mishactl.plan_manifest(manifest)
result = mishactl.apply_manifest(manifest, only=["cell.chec.*"])
```
