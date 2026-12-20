# Misha Genome Browser (`mishadb-browser`)

An interactive, IGV-style genome browser backed directly by a connected
[`pymisha`](https://github.com/tanaylab/pymisha) track database — no BigWig
conversion, no intermediate files, and live access to Misha's C++ engine,
virtual tracks, expressions, `gscreen`, PWM scanning, `pyvplot` 2D fragment
tracks, and live PyTorch ML predictions.

- **GitHub:** [vmindel/mishadb-browser](https://github.com/vmindel/mishadb-browser)

## Highlights

- **Direct `pymisha` C++ streaming:** tracks sharing an effective bin size are
  fetched in one `pm.gextract(...)` pass, with per-track bin sizing (`Auto`,
  `Native` sparse coordinates for 1-bp ChEC-seq tracks, `1 bp`–`1 kb`) and
  min/max pixel-envelope rendering so 1-bp spikes never vanish when zoomed out.
- **2D Fragment Cut-End & V-Plot tracks (`.frags.npz`):** attach experimental
  [`pyvplot`](pyvplot.md) `FragmentStore` archives (`--frags`, `--frags-dir`, or **+ 2D Frags**
  in the UI) to browse paired-end cleavage ends (`left=red`, `right=blue`) and
  midpoints vs. fragment length directly next to 1D tracks.
- **Live ML virtual tracks, predicted 2D V-plots & in-silico edits ([`pymisha_nn`](../deep_learning/pymisha_nn.md)):**
  load `CutHeadV4`, `Cherimoya`, or custom PyTorch models as live 1D tracks and
  predicted 2D V-plots, and interactively edit DNA (`shuffle`, `delete`,
  `implant`, `insert`, `revcomp`, or `Alt+Click` a motif hit to knock it out) to
  inspect live `WT` / `Edited` / `Δ` tracks and signed 2D `Δ` V-plots.
- **Multi-track heatmaps:** stack up to 200 tracks into a single compact heatmap
  row (`+ hm` on any folder), with `Alt+Click` to pop any row out as a wiggle.
- **Guided Virtual Track builder, Live Expressions & PWM scanning:** build
  `gvtrack_create` tracks visually, plot NumPy/Misha formulas on the fly, scan
  IUPAC/JASPAR/MEME/HOMER motifs with live sequence logos, and step through
  `gscreen` or uploaded BED peaks with `[` and `]`.
- **Portable sessions & exports:** shareable URL hashes, `tanaylab/misha.browser`
  YAML export/import, copy DNA FASTA, copy `pymisha` Python snippet, and PNG
  export.

---

## Install & Quick Start (Local)

Requires Python `>= 3.10` and a local Misha DB:

```bash
git clone https://github.com/vmindel/mishadb-browser.git
cd mishadb-browser

python3 -m venv .venv
.venv/bin/pip install -e .

.venv/bin/misha-browser --db /path/to/misha_db --port 8765
```

!!! tip "Symlink convention"
    Create a symlink `ln -s /path/to/misha_db db` in the repo root so
    `.venv/bin/misha-browser` opens it by default with no `--db` flag.

---

## Running on WEXAC (Viewing in Your Local Browser)

Do **not** copy Misha DBs or model checkpoints to your laptop. Start
`misha-browser` on a WEXAC compute/GPU node (in `seqtfun031`) and forward port
`8765` over SSH:

```bash
# 1. On a WEXAC compute/GPU node (note its hostname, e.g. gpu-node-12):
/path/to/envs/seqtfun031/bin/misha-browser \
  --db /path/to/misha_db/mm10 \
  --dataset /path/to/runs/my_run/misha_db \
  --frags-dir /path/to/runs/my_run/results/pyvplot \
  --cherimoya my_tf=/path/to/model.torch \
  --device cuda --amp bf16 --no-open --port 8765

# 2. On your laptop (separate terminal):
ssh -N -L 8765:<compute-node-hostname>:8765 <user>@wexac

# 3. Open http://127.0.0.1:8765 in your browser.
```

Because `127.0.0.1` forwards directly to `127.0.0.1:8765` on the node, the
default localhost `Host`-header guard stays intact while giving full GPU speed
and direct GPFS access.

!!! warning "Security"
    The server has no authentication. Keep the default `--host 127.0.0.1` and
    tunnel over SSH. Binding `--host 0.0.0.0` exposes every track in the DB to
    the network (and requires `--allowed-host <hostname>`).

---

## Key CLI Flags

| Flag | Default | Purpose |
| --- | --- | --- |
| `--db PATH` | `db` | Misha database root (`<GROOT>`) |
| `--dataset PATH` | *(none)* | Extra linked/project Misha dataset (`gdataset_load`, repeatable) |
| `--config PATH` | *(none)* | Load a `tanaylab/misha.browser` YAML config on startup |
| `--port PORT` | `8765` | Listen port (`--no-open` disables auto-opening browser) |
| `--frags [ALIAS=]PATH` | *(none)* | Attach a `pyvplot` `.frags.npz` file as a 2D cut-end / V-plot track (repeatable) |
| `--frags-dir DIR` | *(none)* | Auto-discover all `.frags.npz` files in a directory (repeatable) |
| `--cuthead [ALIAS=]PATH` | *(none)* | Load a `CutHeadV4` checkpoint or run directory (also `--cuthead-runs DIR`) |
| `--cherimoya [ALIAS=]PATH` | *(none)* | Load a `Cherimoya` `.torch` checkpoint (repeatable) |
| `--model-loader [ALIAS=]SPEC` | *(none)* | Load a custom `pymisha` model factory (`file.py:factory` or `pkg.mod:factory`) |
| `--device DEV` / `--amp MODE` | `auto` / `auto` | Torch device (`cuda`/`mps`/`cpu`) and AMP precision (`bf16`/`fp16`/`none`) |
| `--model-max-windows N` | `128` | Viewport window cap for live ML inference before prompting to zoom in |

---

## Navigation Shortcuts & Coordinates

| Action | Key / Gesture |
| --- | --- |
| Pan left / right | Drag track/ruler, horizontal scroll, or `←` / `→` |
| Zoom in / out | Mouse wheel / pinch, `+` / `-`, or double-click (`Shift` + drag for box zoom) |
| Search gene or locus | `/` (e.g. `Hand1` or `chr1:3,670,000-3,680,000`) |
| Previous / Next peak | `[` / `]` (when a `gscreen` or BED peak list is loaded) |
| Toggle left sidebar | `b` |
| Knock out motif hit (in-silico edit) | `Alt` + Click motif hit |

Coordinates are **misha-native (0-based, half-open)** — matching `pymisha` and
the *Copy `pymisha` snippet* export (note that IGV and UCSC display 1-based
starts, so loci copied from them are off by 1 bp at `start`).
