# `pyvplot` — Fragment Geometry, V-Plots & 1-bp Footprints

Fast, assay-aware Python toolkit for paired-end and single-end chromatin
fragment geometry (ChEC-seq, ATAC-seq, MNase-seq, CUT&RUN, CUT&Tag, ChIP-exo).
Ingest each BAM once into a compact sorted `.frags.npz` cache, then query
V-plots, differential V-plots, single-locus 2D plots, size-stratified heatmaps,
1-bp cut-site footprints, nucleosome phasograms/NRL, cleavage-bias models, and
`pymisha` tracks.

- **Full documentation:** [vmindel.github.io/pyvplot](https://vmindel.github.io/pyvplot/)
  *(start with [Concepts](https://vmindel.github.io/pyvplot/concepts/))*
- **GitHub:** [vmindel/pyvplot](https://github.com/vmindel/pyvplot)

## Pipeline & Browser Integration

[`checseq_misha_pipeline`](../pipelines/checseq_misha.md) automatically builds
`results/pyvplot/{id}.frags.npz` and 4-panel BAM QC figures for every replicate.
Those exact `.frags.npz` files can be:

- reloaded in Python in `< 1 s` (`vp.FragmentStore.load(...)`), and
- opened directly as live 2D cut-end / V-plot tracks in
  [`mishadb-browser`](mishadb_browser.md) (`--frags-dir results/pyvplot`).

## Install

```bash
pip install "pyvplot[all] @ git+https://github.com/vmindel/pyvplot.git"
```

*(Pre-installed in `seqtfun031` on WEXAC.)*

## Quick Start

```python
import pyvplot as vp

# 1. Load a pipeline cache (or ingest a BAM once and save)
store = vp.FragmentStore.load("results/pyvplot/sample_1.frags.npz")
# From BAM:
# store = vp.FragmentStore.from_bam("chec.bam", assay="chec", min_mapq=20, exclude_regions="blacklist.bed.gz")
# store.save("chec.frags.npz")

# 2. V-plot around oriented motif sites (e.g. from moodspy out="positions")
v = store.vplot(hits, flank=300, min_len=20, max_len=250, pos_bin=5, len_bin=5, feature="midpoint")
v.normalize("expected").plot(marginals=True)

# 3. Single-locus 2D fragment plot with shaded motif
store.locus_vplot("chr1:7170-7970", motif="chr1:7560-7580:+", feature="cuts").plot()

# 4. Short-fragment 1-bp cut-site footprint, per-motif score, and per-anchor heatmap
fp = store.cut_site_footprint(hits, flank=100, len_range="tf")
scores = store.footprint_score(hits, len_range="tf")
store.to_matrix(hits, flank=500, bin_size=10, feature="midpoint", len_range="tf").normalize("cpm").plot()

# 5. Differential V-plot (mutant vs WT) and shared-scale condition grid
v_mut = vp.FragmentStore.load("mut.frags.npz").vplot(hits, flank=300, pos_bin=5, len_bin=5, feature="midpoint")
v_mut.diff(v, smooth_sigma=(1.5, 1.5)).plot()
vp.VPlotCollection().add(v.normalize("expected"), cond="WT").add(v_mut.normalize("expected"), cond="Mut").plot(cols="cond")

# 6. Export a size-selected track directly into pymisha
store.to_pymisha("mesc.chec.short_cuts", len_range="tf", feature="cuts")
```

Every result object exports a tidy DataFrame via `.to_dataframe()` for custom
plotting. For a quick CLI summary from a BAM, run:

```bash
pyvplot-report --bam chec.bam --motifs motifs.bed --blacklist blacklist.bed.gz --threads 4 --out results/chec
```

## Key Conventions & Gotchas

- **Pass `feature=` explicitly:** `vplot` defaults to `feature="midpoint"`,
  whereas `to_matrix` and track exports default to the assay's default feature
  (`"cuts"` for `chec`/`atac`/`cuttag`).
- **Half-open vs. inclusive length bounds:** `vplot(min_len=20, max_len=250)`
  uses half-open bins `[20, 250)`, whereas `len_range=(20, 120)` (and named bins
  like `"tf"`, `"mono"`) in `to_matrix`, `cut_site_footprint`, `filter`, and
  track exporters is inclusive `20 <= len <= 120`.
- **Never double-shift ATAC:** `from_bam(..., assay="atac")` applies the
  `+4/-5` Tn5 shift by default (`apply_shift=True`); `from_fragments_bed`
  defaults to `apply_shift=False` because `.frag.tsv.gz` files are already
  shifted.
- **Motif-overlap filtering (`motif_overlap="any"|"full"|"none"`):** overlap-filtered
  V-plots have empty flanks by construction — normalize with `"cpm_per_anchor"`,
  not `"expected"`, and don't pass them to `footprint_score`.
- **Chromosome name mismatches** (`chr1` vs `1`) raise a `UserWarning` and yield
  zero rows — fix anchor chromosome names immediately.
