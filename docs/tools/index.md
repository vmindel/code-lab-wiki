# Python & Misha Tools

Python packages built around [`pymisha`](https://github.com/tanaylab/pymisha) for track database management, interactive browsing, motif analysis, fragment geometry, and publication plotting.

## Misha DB & Browser

- **[`pymisha` & WEXAC Basics](pymisha_wexac.md)** — WEXAC LSF rules, job templates, `pymisha` session bootstrap, everyday query patterns, and silent footguns to avoid.
- **[`mishactl`](mishactl.md)** — declarative Misha track DB auditing, attribute repair, advisory QC reports, idempotent YAML ingest (`--shards` LSF fan-out), and QC-gated promotion.
- **[`mishadb-browser`](mishadb_browser.md)** — interactive IGV-style genome browser streaming directly from Misha DBs, `pyvplot` `.frags.npz` 2D tracks, and live PyTorch models.

## Motifs & Fragment Geometry

- **[`mishamotifs`](mishamotifs.md)** — pure-CPU Numba de novo discovery, GC+CpG/track-matched genomic backgrounds, `monaLisa`-style binned enrichment, and 6-vtrack motif fragility on `pymisha`.
- **[`moodspy`](moodspy.md)** — fast pure-Python/Numba MOODS PWM scanner (`motifmatchr` + `universalmotif` port) with 0-based coordinates and sparse/position/track outputs.
- **[`pystreme`](pystreme.md)** — GPU-batched de novo motif discovery (STREME in Python) for standalone runs and the shared lab BigWig ChEC-seq pipeline.
- **[`pyvplot`](pyvplot.md)** — cached `.frags.npz` chromatin fragment stores for V-plots, differential V-plots, 1-bp cut-site footprints, phasograms/NRL, and `pymisha` export.

## Plotting

- **[`pygenomic_tracks`](pygenomic_tracks.md)** — genome-browser-style `matplotlib` figures directly from `pymisha` DataFrames (`signal`, `intervals`, `links`, `sequence`, `logo`, `genes`).
- **[`pyenrichedheatmap`](pyenrichedheatmap.md)** — strand-aware enriched heatmaps, metaplots, and k-means/hierarchical clustering directly from `pymisha.gextract_matrix`.
- **[`plotnine_extensions`](plotnine_extensions.md)** — `ggplot2` extensions for `plotnine` (`rasterise`, `geom_text_repel`, `stat_compare_means`, `geom_raincloud`, `geom_logo`, `ggcorrplot`, `ggpairs`, `new_scale_*`).
