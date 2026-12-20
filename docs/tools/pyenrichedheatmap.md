# `pyenrichedheatmap` — Enriched Heatmaps & Metaplots

Python equivalent of R's `EnrichedHeatmap` / `ComplexHeatmap` and deepTools
`plotHeatmap`, built for [`pymisha`](pymisha_wexac.md) DataFrames and
`matplotlib`. Replaces hand-rolled R `Views` / strand-reversing matrix scripts.

- **Full documentation:** [vmindel.github.io/pyenrichedheatmap](https://vmindel.github.io/pyenrichedheatmap/)
- **GitHub:** [vmindel/pyenrichedheatmap](https://github.com/vmindel/pyenrichedheatmap)

## Install

```bash
pip install git+https://github.com/vmindel/pyenrichedheatmap
# Optional k-means / hierarchical clustering + bigWig support:
pip install "pyenrichedheatmap[stats,bigwig] @ git+https://github.com/vmindel/pyenrichedheatmap"
```

*(Pre-installed in `seqtfun031` on WEXAC.)*

## Quick Start (`pymisha` → Clustered Enriched Heatmap)

For fixed-width reference-point heatmaps and 1-bp motif footprints, use the
fast 3-step `eh.windows` → `pm.gextract_matrix` → `eh.matrices` path (automatically
flips minus-strand rows 5′ → 3′):

```python
import pymisha as pm
import enriched_heatmap as eh

pm.gsetroot("/path/to/misha_db/mm10")

# 1. Build strand-oriented fixed-width windows around peaks or motif hits
w = eh.windows(
    peaks,
    upstream=1000,
    downstream=1000,
    bin_size=20,
    snap=20,
    genome=pm.gintervals_all(),
)

# 2. Extract all tracks in a single pymisha C++ pass -> (n_regions, n_bins, n_tracks)
arr = pm.gextract_matrix(["mesc.chec.bw20bin.tf_mean", "mesc.atac.bw20bin.wt"], w, iterator=20)
mats = eh.matrices(arr, w, colnames=["tf_chec", "atac"])

# 3. Order & cluster rows once, then plot aligned profiles + heatmaps + annotations
rows = eh.arrange(mats["tf_chec"], groups=eh.kmeans(mats, k=3))
fig, grid = eh.plot(mats, rows=rows, annotations={"class": peaks["class"]})
fig.savefig("enriched_heatmap.pdf")
```

For variable-width scaled gene bodies (`body_bins=...`) or bigWig files, use
`eh.bins(...)` → `pm.gextract(..., intervals=b, iterator=b)` (or `eh.read_bigwig`)
→ `eh.matrices(vals, b)`.

## Core Functions

| Function | Role |
| --- | --- |
| `eh.windows` / `eh.bins` | Build oriented extraction windows (fixed-width) or bin tables (scaled bodies / bigWig) |
| `eh.matrices` | Reshape extracted values into strand-oriented `region × bin` matrices (5′ → 3′) |
| `eh.arrange` / `eh.score` / `eh.kmeans` / `eh.hclust` | Fix a single row order & cluster split shared across every panel |
| `eh.heatmap` | Rasterized heatmap body (averaged to pixel height) with vector axes/ticks |
| `eh.profile` | Average profile per group with optional SEM / CI / IQR band |
| `eh.annotation` | Per-region categorical/numeric color strip or bar panel |
| `eh.figure` / `eh.plot` | Aligned multi-column figure layout |

## Key Conventions & Gotchas

- **0-based, half-open coordinates** throughout — never add or subtract 1
  between `pymisha`, [`moodspy`](moodspy.md), and `eh`.
- **Unique region IDs:** matrices, annotations, and `rows` align by DataFrame
  index (never by positional index) — make sure `peaks.index` is unique.
- **Strand flipping is automatic:** both `"+"`/`"-"` and `1`/`-1` work; matrices
  come out oriented 5′ → 3′ (don't flip them again).
- **Subset `regions` before `eh.bins`:** filtering rows out of an `eh.bins`
  table only masks those bins to `NaN` rather than dropping regions.
- **Bundled agent skill:** `pyenrichedheatmap-install-skills`.
