# `pymisha_nn` — PyTorch CNNs as `pymisha` Virtual Tracks

Wraps **any PyTorch `nn.Module` or callable** — DNA sequence-to-function CNNs or
multi-track genomic CNNs — as a native [`pymisha`](../tools/pymisha_wexac.md)
model source (`pymisha >= 0.31.0`), so model predictions act like ordinary
virtual tracks.

Query predictions directly with `gextract`, `gextract_torch`, `gextract_matrix`,
`gscreen`, `gcor`, `gsummary`, `gquantiles`, `gdist`, and `gextract_variants`,
combine them in expressions with on-disk observed tracks, browse them live in
[`mishadb-browser`](../tools/mishadb_browser.md), or materialize them to disk
with `gtrack_create_from_model`.

- **GitHub:** [vmindel/pymisha_nn_plugin](https://github.com/vmindel/pymisha_nn_plugin)

---

## Install

Requires Python `>= 3.10`, `torch` (`cu126` on WEXAC), `numpy`, `pandas`, and
`pymisha >= 0.31.0` (optional `pyarrow` for Parquet staging in
`gtrack_create_from_model`):

```bash
pip install git+https://github.com/vmindel/pymisha_nn_plugin.git
```

*(Pre-installed in `seqtfun031` on WEXAC. Run GPU queries on `short-gpu`, never
on the login node.)*

---

## 1. Wrap Any PyTorch DNA Sequence CNN

`GenericPyTorchRunner` wraps any model taking `(B, 4, L)` one-hot DNA (`A, C, G, T`;
`N` and chromosome overhangs zero-padded) and returning a tensor, tuple, or dict
of heads. All heads registered on one runner **share a single forward pass per
window**, and only heads referenced by the query are computed.

```python
import pymisha as pm
import pymisha_nn as pmnn

pm.gsetroot("/path/to/misha_db/mm10")

# `model` takes (B, 4, 2048) and returns {"profile": (B, 2048), "count": (B,)}
runner = pmnn.GenericPyTorchRunner(
    model,
    in_window=2048,
    out_window=2048,
    out_bin_size=1,                    # bp per output bin (e.g. 32 for Borzoi-like models)
    track_names=["profile", "count"],  # dict key, tuple idx ("0"), channel ("ch:2"), or "default"
    rc_average=True,                   # average forward + reverse-complement predictions
    device="cuda",
    amp_dtype="bf16",                  # None (fp32), "bf16", or "fp16"
    batch_size=256,
)
pm.gvtrack_create("cnn_profile", runner, head="profile", func="avg")
pm.gvtrack_create("cnn_count", runner, head="count", func="avg")

# Score peaks alongside an on-disk observed track in one query
peaks = pm.gintervals_import_bed("peaks.bed", keep_order=True)
df = pm.gextract(
    ["cnn_profile", "cnn_count", "np.where(np.isnan(obs_signal), 0, obs_signal)"],
    intervals=peaks,
    iterator=peaks,
    colnames=["pred_prof", "pred_cnt", "obs"],
    intervals_join="intervals",
)

# Standard pymisha verbs work directly on model virtual tracks
r = float(pm.gcor("cnn_count", "np.where(np.isnan(obs_signal), 0, obs_signal)",
                  intervals=peaks, iterator=peaks)[0])
q99 = float(pm.gquantiles("cnn_profile", percentiles=0.99, intervals=peaks, iterator=20).iloc[0])
hits = pm.gscreen(f"cnn_profile > {q99:g}", intervals=peaks, iterator=20)
```

For a single-call shortcut that builds the runner and registers one head at
once, use:

```python
runner = pmnn.gvtrack_create_model(
    "cnn_profile", model, window=2048, head="profile",
    reduce="mean", rc_average=True, device="cuda",
)
```

### Window Placement & FASTA-Only Mode

- **Intervals iterator (`iterator=peaks`):** one window centered on each
  interval (stepping by `stride` if an interval exceeds the output span).
- **Fixed-bin iterator (`iterator=20`):** output spans tile each chromosome from
  position `0` at `stride` (defaults to full output span; override via
  `stride=` on the runner or `pm.gvtrack_create(..., stride=500)`).
- **CUDA tensors directly:** `t = pm.gextract_torch(["cnn_profile", "obs_signal"], intervals=peaks, iterator=20, device="cuda")` returns CUDA `torch.Tensor`s.
- **FASTA-only mode (no Misha DB needed):** `pm.gsetroot("/path/to/genome.fa")`
  (requires `.fai`) lets you score any genomic region with `gvtrack_create` +
  `gextract`.

---

## 2. Multi-Track Input CNNs (`input_type="tracks"`)

Run a PyTorch CNN over existing on-disk `pymisha` tracks (`(B, C, L_bins)` →
scalar `(B,)` or spatial `(B, L_bins)`):

```python
runner = pmnn.gvtrack_create_model(
    "epi_cnn",
    model=track_cnn,
    input_type="tracks",
    tracks=["chip_track_a", "chip_track_b", "atac_track"],
    track_binsize=20,
    window=2000,         # 100 input bins of 20 bp
    fill_nan=0.0,
    reduce="mean",
    device="cuda",
    batch_size=256,
)
scores = pm.gextract("epi_cnn", intervals=peaks, iterator=peaks, intervals_join="intervals")
```

---

## 3. Variant Scoring & In-Silico Sequence Edits

Both profile and scalar sequence heads support variant scoring via
`pm.gextract_variants` and motif knockouts / shuffles via `edits=`:

```python
# Variant effect scoring (ref vs alt)
snps = pm.gintervals_import_vcf("variants.vcf")
var_df = pm.gextract_variants("cnn_count", intervals=peaks, variants=snps, iterator=peaks)
var_df["delta"] = var_df["cnn_count.alt"] - var_df["cnn_count.ref"]

# In-silico motif knockout next to WT in one gextract call
edits = pm.gseq_edit_shuffle(motif_sites, k=2, seed=42)
pm.gvtrack_create("cnn_ko", runner, head="count", func="avg", edits=edits)
delta_df = pm.gextract(["cnn_count", "cnn_ko"], intervals=peaks, iterator=peaks, intervals_join="intervals")
```

*(Pass `variants=None` to `gextract_variants` for saturation mutagenesis across
every position inside each interval.)*

---

## 4. Materializing Predictions to On-Disk Tracks

Write one or more model virtual tracks permanently to disk with atomic staging,
rollback on error, and cross-database overwrite protection:

```python
pmnn.gtrack_create_from_model(
    {
        "pred.cnn.profile": "cnn_profile",
        "pred.cnn.count":   "cnn_count",
    },
    description="CNN predictions",
    intervals=locus,        # None = whole genome (pm.gintervals_all())
    binsize=20,             # dense track (or sparse=True for irregular intervals)
    defval=float("nan"),
    overwrite=True,
    attrs={"model": "my_seq_cnn_v1"},
)
```

---

## 5. Built-In Adapters & Custom Model Families

- **`CherimoyaRunner` / `gvtrack_create_cherimoya`:** loads
  [Cherimoya](cherimoya.md) `.torch` checkpoints (`weights_only=True`),
  including multi-group stranded `signal_groups` and strand-swapping RC
  averaging.
- **`CutHeadV4Runner` / `gvtrack_create_cuthead` / `discover_cuthead_runs`:**
  loads biophysical 2D ChEC-seq `CutHeadV4` checkpoints (also feeds live 1D
  tracks and predicted 2D V-plots in
  [`mishadb-browser`](../tools/mishadb_browser.md)).
- **Custom models:** subclass `pmnn.ModelRunner` and implement
  `predict_windows(x, heads, rc_average=...) -> dict[str, ndarray]`.

!!! note "Upgrading from `pymisha_nn` 0.3"
    - Drop `pmnn.install(pm)` (no longer needed; deprecated no-op).
    - `tiled` / `stitch_stride` options are replaced by `pymisha`'s native
      window placement + `stride=`.
    - `rc_average` and `batch_size` live on the runner (shared by all its
      virtual tracks).
    - Clear session model-output caches with `pm.gvtrack_cache_clear()`.
