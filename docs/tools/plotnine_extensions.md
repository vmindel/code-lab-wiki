# `plotnine_extensions` — `ggplot2` Extensions for Python

Extensions for [plotnine](https://github.com/has2k1/plotnine) bringing the R
`ggplot2` ecosystem (`ggrastr`, `ggrepel`, `ggpubr`, `ggdist`, `ggseqlogo`,
`ggcorrplot`, `GGally`, `ggnewscale`, `scatterpie`) to Python as ordinary `+`
layers.

- **Full documentation:** [vmindel.github.io/plotnine_extensions](https://vmindel.github.io/plotnine_extensions/)
- **GitHub:** [vmindel/plotnine_extensions](https://github.com/vmindel/plotnine_extensions)

## Install

Requires `plotnine >= 0.15.8`:

```bash
pip install git+https://github.com/vmindel/plotnine_extensions
```

*(Pre-installed in `seqtfun031` on WEXAC.)*

## Feature Map

| Feature | R `ggplot2` counterpart | What it does |
| --- | --- | --- |
| `rasterise()` | `ggrastr` | Rasterizes a dense layer at its own DPI inside vector PDF/SVG output |
| `geom_text_repel`, `geom_label_repel` | `ggrepel` | Non-overlapping text/label placement with leader segments |
| `stat_compare_means`, `geom_bracket` | `ggpubr`, `ggsignif` | Statistical test brackets with stars or p-values |
| `stat_halfeye`, `geom_raincloud`, `stat_pointinterval` | `ggdist` | Densities with medians, intervals, and raincloud plots |
| `geom_logo`, `logo_data` | `ggseqlogo` | Sequence logos, including signed contribution / ISM scores |
| `geom_curve`, `geom_hex` | `ggplot2` | Curved arrows and hexagonal binning |
| `theme_pubr`, `theme_cowplot`, `theme_minimal_hgrid`, `rremove`, `background_grid` | `ggpubr`, `cowplot` | Publication themes and axis/grid helpers |
| `ggcorrplot`, `cor_pmat` | `ggcorrplot` | Clustered correlation heatmaps with p-value marks |
| `ggpairs` | `GGally` | Scatterplot matrices with densities and per-group correlations |
| `ggpie`, `geom_pie`, `geom_scatterpie` | `ggpubr`, `scatterpie` | Pie/donut charts and pies placed at `(x, y)` positions |
| `new_scale_fill`, `new_scale_color`, `new_scale` | `ggnewscale` | Multiple independent color/fill scales and legends in one plot |

## Quick Start (`rasterise` + `geom_text_repel` + `theme_pubr`)

```python
import numpy as np
from plotnine import ggplot, aes, geom_point
import plotnine_extensions as pnx

df = df.sort_values("nlp", ascending=False)   # earlier rows get label priority
df["lab"] = np.where(df["sig"], df["gene"], "")

p = (
    ggplot(df, aes("lfc", "nlp"))
    + pnx.rasterise(geom_point(aes(color="sig"), size=1, alpha=0.4), dpi=300)
    + pnx.geom_text_repel(aes(label="lab"), size=8, point_size=1)
    + pnx.theme_pubr()
)
p.save("volcano.pdf")
```

## Key Conventions & Gotchas

- **Blank labels instead of subsetting data:** in `geom_text_repel`, rows with
  empty `""` labels aren't labelled, **but their points still repel other
  labels** — match `point_size` to your `geom_point` size.
- **Units are points (1/72 in):** `box_padding`, `point_padding`,
  `min_segment_length`, and `segment_size` are in points (not `ggrepel` lines).
- **Layer lists:** `stat_halfeye` and `geom_raincloud` return a list of layers
  that add directly with `+`.
- **Reproducible by default:** `geom_text_repel` and `geom_raincloud` default to
  `seed=1`.
- **Bundled agent skill:** `plotnine-extensions-install-skills`.
