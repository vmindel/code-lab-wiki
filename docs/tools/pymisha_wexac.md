# `pymisha` & WEXAC Basics

Core conventions for running [`pymisha`](https://github.com/tanaylab/pymisha)
and Python analysis scripts on the WEXAC LSF cluster. All of the tools in this
wiki (`mishactl`, `mishadb-browser`, `mishamotifs`, `pyvplot`,
`pygenomic_tracks`, `pyenrichedheatmap`, `pymisha_nn`) build on the same track
database and `chrom`/`start`/`end` (0-based, half-open) DataFrame layout.

---

## 1. WEXAC LSF Rules

!!! danger "Never run compute on the login node"
    Every Python script, `import torch`, `pymisha` query, `pytest`, peak call,
    or package install goes through `bsub`. Keep the login node strictly for
    editing files, `git`, `bsub`, `bjobs`, `bhist`, and inspecting small logs.

### Queues

| Queue | Use | Run limit |
| --- | --- | --- |
| `short` | CPU default | 24 h |
| `medium` | CPU > 24 h | 72 h |
| `long` | CPU > 72 h | 7 days |
| `short-gpu` | GPU default | **6 h** |
| `long-gpu` | Long GPU training | 96 h |

All queues are **preemptable** (killed and silently requeued from the start).
Write outputs to a temporary file and rename atomically (`os.replace`), and
design long jobs to skip finished outputs on restart.

### Standard Job Template

Save job scripts inside the project directory (never `/tmp`, which is
node-local) and submit with `bsub < jobs/run.sh`:

=== "CPU job"

    ```bash
    #!/bin/bash
    #BSUB -J my_analysis
    #BSUB -q short
    #BSUB -R "rusage[mem=16000]"
    #BSUB -M 16000
    #BSUB -R "affinity[thread*4]"
    #BSUB -oo logs/my_analysis.%J.log
    #BSUB -eo logs/my_analysis.%J.err
    set -euo pipefail

    PY=/path/to/envs/seqtfun031/bin/python
    export PYTHONNOUSERSITE=1

    cd /path/to/project
    "$PY" scripts/analyze.py
    ```

=== "GPU job"

    ```bash
    #!/bin/bash
    #BSUB -J my_gpu_job
    #BSUB -q short-gpu
    #BSUB -gpu "num=1:j_exclusive=no:gmem=16G"
    #BSUB -R "rusage[mem=32000]"
    #BSUB -M 32000
    #BSUB -R "affinity[thread*4]"
    #BSUB -oo logs/my_gpu_job.%J.log
    #BSUB -eo logs/my_gpu_job.%J.err
    set -euo pipefail

    PY=/path/to/envs/seqtfun031/bin/python
    export PYTHONNOUSERSITE=1

    cd /path/to/project
    nvidia-smi --query-gpu=name,memory.total --format=csv
    "$PY" scripts/train.py
    ```

Key WEXAC practices:

- **Always set RAM explicitly** (`rusage[mem=MB]` + `-M MB`); the default (~1 GB) kills most Python jobs immediately.
- **Call Python by full env path** inside jobs so `module load` (e.g., MEME) cannot shadow your interpreter.
- **Use `j_exclusive=no` with an accurate `gmem=`** so jobs share GPUs and schedule faster.
- **CUDA ≤ 12.6 driver:** install PyTorch from the `cu126` wheel index (`--index-url https://download.pytorch.org/whl/cu126`).
- **Don't trust `bjobs` alone** — verify completion via output files and the log footer (`Successfully completed`), and inspect `bhist -l <jobid>` for silent preemptions.

---

## 2. `pymisha` Session Bootstrap

A Misha database (`<GROOT>`) stores tracks on disk in dot-separated namespaces
(`cell.assay.group.track`). Queries stream directly in C++ without loading full
tracks into Python.

```python
import pymisha as pm

# Connect to your main genome DB (R misha and Python pymisha share the exact same DB)
pm.gsetroot("/path/to/misha_db/mm10")    # alias: pm.gdb_init(...)

# Optionally layer a per-run or project-local linked DB on top (zero-copy)
pm.gdataset_load("/path/to/runs/my_run/misha_db", force=True)

# Inspect what is available
pm.gtrack_ls("*.chec.*")
pm.gintervals_ls("*peaks*")
```

For clean per-call scoping inside functions or notebooks, prefer context
managers over mutating global state:

```python
# Temporarily cap processes / disable multitasking (e.g. inside multiprocessing workers)
with pm.gwith_config(max_processes=4):
    df = pm.gextract(["track_a", "track_b"], intervals=peaks, iterator=peaks)

# Auto-remove temporary virtual tracks on exit
with pm.gwith_vtracks():
    pm.gvtrack_create("sig_sum", src="my.chec.track", func="sum", sshift=-150, eshift=150)
    df = pm.gextract("sig_sum", intervals=peaks, iterator=peaks, intervals_join="intervals")
```

---

## 3. Everyday `pymisha` Patterns

### Extract multiple tracks over peaks in one pass

Pass all tracks/expressions in a single `gextract` call — the C++ engine scans
once instead of N times. Use `intervals_join="intervals"` (or
`.sort_values("intervalID")`) so output stays aligned to your peak table.

```python
peaks = pm.gintervals_import_bed("peaks.narrowPeak", keep_order=True)
peaks = peaks[peaks["peak"] >= 0]
summit = peaks["start"] + peaks["peak"]
win = peaks.assign(start=summit - 200, end=summit + 200)

with pm.gwith_vtracks():
    pm.gvtrack_create("tf_sum", src="mesc.chec.bw20bin.tf_mean", func="sum")
    pm.gvtrack_create("atac_sum", src="mesc.atac.bw20bin.wt", func="sum")
    res = pm.gextract(
        ["tf_sum", "atac_sum"],
        intervals=win,
        iterator=win,
        intervals_join="intervals",
    )
```

### Fixed-width signal matrices (for heatmaps / metaplots)

Use `pm.gextract_matrix` for equal-width windows (integrates directly with
`pyenrichedheatmap`):

```python
mat = pm.gextract_matrix(
    ["mesc.chec.bw20bin.tf_mean", "mesc.atac.bw20bin.wt"],
    intervals=win,
    iterator=20,
)
# shape: (n_windows, n_bins, n_tracks)
```

### Data-driven thresholding (`gquantiles` + `gscreen`)

```python
cutoff = pm.gquantiles(
    "np.where(np.isnan(my_track), 0, my_track)",
    percentiles=0.99,
    intervals=pm.gintervals_all(),
    iterator=20,
)
top_regions = pm.gscreen(f"my_track > {cutoff}", intervals=pm.gintervals_all(), iterator=20)
```

### Merge consensus peaks across samples

```python
import pandas as pd

consensus = pm.gintervals_canonic(pd.concat([peaks_a, peaks_b], ignore_index=True))
```

---

## 4. Common `pymisha` Footguns to Avoid

| Footgun | Do this instead |
| --- | --- |
| `pm.gquantiles(x, probs=0.99)` | Use `percentiles=0.99` (`probs` raises `TypeError`). |
| `func="avg"` on count/ChEC tracks (especially sparse `bpres` tracks) | Use `func="sum"` (or `"weighted.sum"` / `"area"`). On sparse tracks, `avg` ignores uncovered positions and returns `NaN` on empty windows. |
| Looping `pm.gextract` one track at a time | Pass `["t1", "t2", ...]` in a single `gextract` call. |
| Indexing `gextract` output by row position without sorting | Pass `intervals_join="intervals"` or `.sort_values("intervalID")`. Note that `pm.gintervals(...)` sorts its input, whereas `gintervals_import_bed(..., keep_order=True)` preserves file order. |
| `CONFIG["multitasking"] = True` inside `multiprocessing` / `joblib` workers | Set `pm.CONFIG["multitasking"] = False` inside worker processes to avoid nested-fork deadlocks. |
| `np.log2(track)` inside a heavy `gextract` expression | Pure track arithmetic (`+ - * /`) multitasks in C++; NumPy functions force single-process Python evaluation. Extract the raw track and apply `np.log2` in NumPy afterward. |
| `(a + b) / 2` across sparse tracks | Propagates `NaN` when either track is `NaN`; handle missing values explicitly with `np.where(np.isnan(...), ...)`. |
| `(start + end) / 2` for midpoints | Always use integer division `(start + end) // 2`. |
| Passing `gseq_extract` sequences straight to an ACGT encoder | Soft-masked genomes return lowercase repeats — call `.upper()` first. |

## Links

- [`pymisha` GitHub repository](https://github.com/tanaylab/pymisha)
- Installed agent guides: `pm.gagent_guides_path()` returns the bundled `pymisha-core.md`, `pymisha-anti-patterns.md`, and `pymisha-advanced.md` matching your exact installed version.
