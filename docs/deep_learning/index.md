# Deep Learning

Sequence-to-function deep-learning workflows on WEXAC GPU nodes and live PyTorch integration with `pymisha`.

## Pages

- **[Cherimoya from BAMs (WEXAC)](cherimoya.md)** — standalone `cherimoya >= 0.3.1` recipe starting from replicate BAMs: `cu126` setup, CPU MACS3 & locus capping, `mm10` chrom splits, `short-gpu` submission & preemption protection, and `pymisha_nn` / browser handoff.
- **[`pymisha_nn` (Models as Virtual Tracks)](pymisha_nn.md)** — wrap any PyTorch sequence or multi-track CNN (`GenericPyTorchRunner`, `CherimoyaRunner`, `CutHeadV4Runner`) as live `pymisha` virtual tracks for `gextract`, variant scoring, in-silico edits, and disk materialization.
