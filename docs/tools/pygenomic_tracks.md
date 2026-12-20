# `pygenomic_tracks` — Genome-Browser Figures in Python

Publication-quality genome-browser-style track figures in `matplotlib` directly
from plain pandas DataFrames (`chrom`, `start`, `end`, 0-based half-open).
`pymisha`'s `gextract`, `gscreen`, and `gintervals_load` DataFrames drop straight
in with zero conversion.

- **Full documentation:** [vmindel.github.io/pygenomic_tracks](https://vmindel.github.io/pygenomic_tracks/)
- **GitHub:** [vmindel/pygenomic_tracks](https://github.com/vmindel/pygenomic_tracks)

## Install & Cache Gene Annotations

```bash
pip install git+https://github.com/vmindel/pygenomic_tracks
# Optional bigWig reader:
pip install "pygenomic-tracks[bigwig] @ git+https://github.com/vmindel/pygenomic_tracks"
```

!!! tip "Offline WEXAC compute nodes"
    Pre-fetch UCSC gene annotations once from a node with internet access
    (e.g. the login node) before submitting compute jobs:
    ```bash
    pygt download hg38 mm10 sacCer3
    pygt list
    ```

## Quick Start (`pymisha` → Stacked Browser Figure)

```python
import pymisha as pm
import pygenomic_tracks as pygt

pm.gsetroot("/path/to/misha_db/mm10")

region = pygt.gene_region("mm10", "Gata2", flank=50_000)
scope = pm.gintervals(region.chrom, region.start, region.end)
chec = pm.gextract("mesc.chec.bw20bin.tf_mean", intervals=scope, iterator=50, colnames=["tf"])

fig, axes = pygt.figure(region, heights=[1.2, 0.6, 0.9, 1.0])
pygt.signal(chec, axes[0], region, value="tf", label="TF ChEC")
pygt.intervals(cres, axes[1], region, color_by="cre", label_by="name", legend=True)
pygt.intervals(motif_hits, axes[2], region, color_by="score", palette="Greys")
pygt.genes("mm10", axes[3], region, transcripts="longest")
fig.savefig("locus.pdf")
```

## Track Functions

| Track | Draws |
| --- | --- |
| `pygt.signal` | Continuous/binned signal as steps over interval extents (keeps `NaN` gaps, screen-resolution aggregation, signed `neg_color`, `flip`, overlays) |
| `pygt.intervals` | BED-like intervals (peaks, cCREs, motif hits) with optional categorical/numeric `color_by`, `label_by`, `strand` |
| `pygt.links` | Arches between paired intervals (loops, enhancer–promoter links, BEDPE / `pymisha` 2D intervals) |
| `pygt.sequence` | Base-colored DNA reference strip (from string or DataFrame) |
| `pygt.logo` / `pygt.logo_table` | Per-base sequence logos (PWMs, ISM, contribution scores; positives up, negatives down; falls back to bars when zoomed out) |
| `pygt.genes` | Gene/transcript models (`all`, `longest`, `collapse`) from a DataFrame, GTF/parquet/pickle, or cached UCSC genome name (`"mm10"`, `"hg38"`, `"sacCer3"`) |

Layout helpers include `pygt.figure`, `pygt.zoom_figure`, `pygt.zoom_connect`,
`pygt.highlight`, `pygt.mark_variants`, `pygt.shared_ylim`, and `pygt.scalebar`.

## Key Conventions

- **0-based, half-open coordinates** (`chrom`, `start`, `end`) everywhere; pass
  `cols=("chr", "from", "to")` if your table uses different column names.
- **`region` is always passed explicitly** (`"chr2:1,200,000-1,350,000"`,
  `("chr2", 1200000, 1350000)`, or `pygt.Region`).
- `chr` prefix (`chr2` ↔ `2`) and mito (`chrM` ↔ `MT`) are auto-matched, but
  any other unmatched chromosome produces an **empty track without error**.
- **Bundled agent skill:** `pygt-install-skills`.
