# `mishamotifs` — Pure-CPU Motif Discovery, Enrichment & Fragility

Pure-CPU, zero-shell-out **de novo motif discovery**, **known-motif &
`monaLisa`-style binned differential enrichment**, **matched genomic
backgrounds**, and **motif fragility / edit-distance** analysis in Python —
built directly on [`pymisha`](pymisha_wexac.md) and [`moodspy`](moodspy.md).

No temp FASTAs, no GPU required, and no HOMER/MEME subprocess wrappers. This is
the motif engine used inside
[`checseq_misha_pipeline`](../pipelines/checseq_misha.md) on WEXAC `short` CPU
nodes (a few seconds per sample).

## Four Pillars

| Pillar | Entry points | What it does |
| --- | --- | --- |
| **1. Windows & matched backgrounds** | `load_narrowpeak`, `summit_windows`, `sample_background`, `shuffle_background`, `synth_background` | Build deduplicated summit-centered windows and sample genomic controls (from `gintervals_random` or a cCRE pool) matched on GC%, CpG O/E, and any Misha track/vtrack in one `gextract` pass, or k-let shuffles (`k=2`). |
| **2. Pure-CPU de novo discovery** | `discover_motifs` | Parallel Numba ZOOPS counting of k-mers (`k=6, 7`) + spaced dimers (`3 + gap(1..6) + 3`), order-2 Markov background, dynamic outward flank extension (`max_width=20`) for composite motifs, overlap-grouped 75/25 holdout p-values (`holdout_logp`), and 10-decoy summit centrality (`decoy_central_logp`). |
| **3. Known & binned differential enrichment** | `enrich_motifs`, `binned_enrichment`, `cluster_motifs` | Exact MOODS DP scanning (`moodspy`), exact hypergeometric tests + BH-FDR, and `monaLisa`-style binned enrichment across peak signal or any live `pymisha` expression (e.g. `log2(cond_b / cond_a)`). |
| **4. Motif fragility & 1-edit poisedness** | `motif_fragility`, `compare_fragility`, `detailed_edits` | Single-pass C++ `gextract` over 6 `pymisha` vtracks (`pwm.max`, `pwm.edit_distance`, `pwm.n_mutations`, …) classifying regions as `robust_hit`, `fragile_hit`, `poised_1edit`, `near_2edit`, or `far`. |

---

## Install

```bash
pip install -e "/path/to/misha_motf_finder[misha,plot,dev]"
```

*(Pre-installed in `seqtfun031` on WEXAC.)*

---

## End-to-End Quickstart

```python
import pymisha as pm
import moodspy as mp
import mishamotifs as mm

pm.gsetroot("/path/to/misha_db/mm10")

# 1. Load top 2,000 summit-centered 200 bp windows from a MACS3 narrowPeak
peaks = mm.load_narrowpeak("peaks.clean.narrowPeak", width=200, top_n=2000, keep_cols=True)

# 2. Sample GC + CpG matched background from ENCODE cCREs (excluding peaks)
bg = mm.sample_background(
    peaks,
    match=("gc", "cpg"),
    candidate_pool="intervs.encode.ccre_mm10",
    seed=42,
)
print(bg.attrs["match_summary"])

# 3. De novo motif discovery (pure CPU, order-2 Markov BG, spaced dimers, decoy centrality)
known = mp.read_motifs("/path/to/H12CORE_meme_format.meme")
dn = mm.discover_motifs(
    peaks,
    bg,
    n_motifs=5,
    reference_motifs=known,
    seed=42,
)
print(
    dn.table[
        ["motif_name", "consensus", "fg_frac", "bg_frac", "holdout_logp", "decoy_central_logp", "best_match"]
    ]
)
dn.plot(show_positions=True)   # 3-panel: logo + summit offset vs decoys + stats

# 4. Downstream moodspy interoperability (annotation, exact hits, MEME/BED export)
ann = dn.annotate(known, top_k=3)
tomtom = mp.compare_motifs_lite(dn.motifs, known, qvalue=0.05)
sites = dn.find_sites(peaks, p_cutoff=1e-4, dedup_overlaps=True)
dn.to_meme("discovered.meme")
dn.to_bed(peaks, "discovered_sites.bed", p_cutoff=1e-4)

# 5. monaLisa-style binned differential enrichment (numeric column or live pymisha expression)
binned = mm.binned_enrichment(peaks, values=peaks["signal"], motifs=dn.motifs, n_bins=5)
binned.plot(top_n=5, show_logos=True)

# 6. Motif fragility & 1-edit poisedness (6 C++ pymisha vtracks in one pass)
frag = mm.compare_fragility(peaks, dn.motifs[0], bg, p_cutoff=2e-4, max_edits=2)
print(frag.table[["state", "fg_frac", "bg_frac", "log2_enrichment", "qvalue"]])
frag.plot()
```

---

## Benchmarks & Choosing Between `mishamotifs` and `pystreme`

Measured on `mm10` `Twist1_Alx4` ChEC-seq (`200 bp` summit-centered, 5 motifs, 4
CPU cores on WEXAC `short`), recovering the 16-bp Coordinator composite motif at
rank #1 across all scales (PCC `0.988–0.997` vs. `pystreme`):

| Peaks | Background | Runtime (5 motifs, 4 CPUs) | Holdout `log(p)` | Decoy Central `log(p)` |
| ---: | --- | ---: | ---: | ---: |
| 1,000 | Dinuc shuffle (`k=2`) or GC+CpG cCREs | **1.8 s** | `-176.9` / `-196.7` | `-70.7` / `-73.2` |
| 5,000 | Dinuc shuffle (`k=2`) or GC+CpG cCREs | **9.1–9.5 s** | `-954.2` / `-1059.4` | `-320.2` / `-336.9` |
| 10,000 | Dinuc shuffle (`k=2`) or GC+CpG cCREs | **19.7–21.0 s** | `-1799.6` / `-2068.9` | `-614.7` / `-667.9` |

*(Sampling matched backgrounds from ~339k cCREs adds ~3–6 s; peak RAM ~740 MB.)*

- Use **`mishamotifs`** by default for `pymisha` workflows, CPU-only WEXAC
  `short` jobs, composite/gapped motifs, GC+CpG/track-matched cCRE backgrounds,
  `monaLisa` binned differential enrichment, and motif fragility analysis.
- Use **[`pystreme`](pystreme.md)** when running the shared lab BigWig pipeline
  (`motifs_all` on `short-gpu`) or when you want a standalone FASTA + BED GPU
  STREME pass without a Misha DB.
