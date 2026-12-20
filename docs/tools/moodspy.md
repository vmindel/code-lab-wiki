# `moodspy` — Fast PWM Motif Matching & Manipulation

Pure-Python/Numba rewrite of MOODS with a `motifmatchr`-style API plus a full
port of R's `universalmotif` tools (IC, consensus, trimming, Tomtom-style
comparison, clustering, logos, k-let shuffling, and motif implanting). Replaces
R's `motifmatchr` and `TFBSTools` in Python + `pymisha` workflows.

- **Full documentation:** [vmindel.github.io/moodspy](https://vmindel.github.io/moodspy/)
- **GitHub:** [vmindel/moodspy](https://github.com/vmindel/moodspy)

## Install

```bash
pip install "moodspy[plot] @ git+https://github.com/vmindel/moodspy.git"
```

*(Pre-installed in `seqtfun031` on WEXAC.)*

## Quick Start (`pymisha` + Peaks)

`pymisha` DataFrames (`chrom`, `start`, `end`, 0-based half-open) pass straight
into `moodspy.match_motifs`:

```python
import pymisha as pm
import moodspy as mp

pm.gsetroot("/path/to/misha_db/mm10")
motifs = mp.read_motifs("/path/to/H12CORE_meme_format.meme")

# Load peaks via pymisha (or mp.read_bed("peaks.bed"))
peaks = pm.gintervals_import_bed("peaks.narrowPeak", keep_order=True)

# 1. Peaks x motifs sparse match / score / count matrices
res = mp.match_motifs(motifs, peaks, genome="/path/to/mm10.fa", out="scores", p_cutoff=5e-5)
res.matches   # scipy.sparse CSR (bool), peaks x motifs
res.scores    # best log2-odds score per peak x motif
res.counts    # hit counts per peak x motif

# 2. Every hit with 0-based genomic coordinates + strand (feeds pyvplot / pyenrichedheatmap)
hits = mp.match_motifs(motifs, peaks, genome="/path/to/mm10.fa", out="positions", p_cutoff=1e-4)
hits = mp.remove_overlaps(hits)   # collapse duplicate +/- hits on palindromes

# 3. Per-base score & p-value tracks along peaks (no threshold)
tr = mp.motif_tracks(motifs, peaks, genome="/path/to/mm10.fa", select=["CTCF", "KLF5"])

# 4. Reuse a compiled Scanner across many sequence sets
sc = mp.Scanner(motifs, background=[0.29, 0.21, 0.21, 0.29], p_cutoff=1e-4)
hit_df = sc.scan(pm.gseq_extract(peaks))
```

### Motif Comparison & Sequence Utilities

```python
# Tomtom-style database comparison
matches = mp.compare_motifs_lite(query_motifs, target_motifs, qvalue=0.05)

# Read/write JASPAR, MEME, HOMER, HOCOMOCO, TRANSFAC
mp.write_meme(motifs, "out.meme")
mp.write_jaspar(motifs, "out.jaspar")
```

## Key Defaults & Gotchas

- **0-based, half-open coordinates everywhere** (unlike R `motifmatchr`, which is
  1-based closed). Matches `pymisha`, `pyvplot`, and `pyenrichedheatmap`.
- **`bg="subject"` is the default:** nucleotide background frequencies (used for
  both log-odds scores and MOODS DP thresholds) are computed from the input
  sequences — pass `bg="genome"` or an explicit `[A, C, G, T]` vector when
  comparing scans across different peak sets.
- **Palindromes hit both strands:** call `mp.remove_overlaps(hits)` to keep one
  hit per palindromic site.
- **Sparse matrices:** absent entries in `res.scores` mean "no hit", **not** a
  score of `0.0`.
- **Threads on WEXAC:** `n_jobs=None` respects `os.sched_getaffinity` (matching
  `#BSUB -R "affinity[thread*N]"`). Pass `n_jobs=1` inside `multiprocessing` /
  `joblib` workers.
- **Bundled agent skill:** run `moodspy-install-skills` if you want the Claude
  Code skill updated after a package upgrade.
