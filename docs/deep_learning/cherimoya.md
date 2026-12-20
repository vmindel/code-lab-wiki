# Cherimoya from BAMs on WEXAC (`cherimoya >= 0.3.1`)

A standalone recipe for training and interpreting
[Cherimoya](https://cherimoya.readthedocs.io) sequence-to-function models on
WEXAC starting directly from aligned replicate **BAMs** (e.g. `mapped/*.bam`
from [`checseq_misha_pipeline`](../pipelines/checseq_misha.md)).

!!! info "Version requirement"
    Use **`cherimoya >= 0.3.1`** (`seqtfun031` env). Stock `cherimoya pipeline`
    / `fit` works cleanly on 0.3.1+; older `0.2.0` builds had a weight-EMA
    count-head regression and are not covered here.

---

## 1. Environment Setup (Once)

Install into a dedicated conda env (`seqtfun031`) on a compute node, and pin
PyTorch to **`cu126`** (WEXAC GPU drivers support CUDA ≤ 12.6):

```bash
conda create -n seqtfun031 python=3.12 -y
/path/to/envs/seqtfun031/bin/pip install cherimoya

# Confirm torch CUDA build (reinstall cu126 if pip pulled a newer CUDA wheel)
/path/to/envs/seqtfun031/bin/python -c "import torch; print(torch.__version__, torch.version.cuda)"
# If > 12.6:
# /path/to/envs/seqtfun031/bin/pip install torch==<ver> \
#   --index-url https://download.pytorch.org/whl/cu126 --force-reinstall
```

TF-MoDISco's HTML report also requires MEME Suite's `tomtom` binary, loaded on
WEXAC via `module load MEME/5.5.0-GCC-10.3.0`. Always invoke `cherimoya` and
`python` by full path inside jobs so the MEME module's Python cannot shadow
your environment.

---

## 2. Call & Subset Peaks on CPU First

Do **not** let `cherimoya pipeline` call MACS3 internally on full-depth BAMs:
full ChEC-seq runs can yield 150k+ peaks, which slows every epoch of `fit` and
can OOM attribution. Call peaks on CPU (`short` queue) — or reuse
`cleaned_peaks/*.clean.narrowPeak` from
[`checseq_misha_pipeline`](../pipelines/checseq_misha.md):

```bash
bsub -q short -R "rusage[mem=16000]" -M 16000 -R "affinity[thread*4]" \
  -oo logs/macs3.%J.log -eo logs/macs3.%J.err \
  "/path/to/envs/seqtfun031/bin/macs3 callpeak -f BAMPE -g mm -q 0.05 \
   -n RUN_NAME -t rep1.bam rep2.bam rep3.bam"
```

Prepare two locus sets (restricted to standard chromosomes, sorted by
narrowPeak column 7 `signalValue`):

1. **Training loci (`train_loci.bed`):**
   - **Multi-TF batch (recommended):** pool all TFs' peaks into one shared locus
     set (filters out single-TF memorization and raises within-peak count
     Pearson substantially).
   - **Single-TF run:** cap to the top **~25,000** peaks so `PeakGenerator`
     stays fast.
2. **Interpretation loci (`interp_top1500.bed`):** top **1,000–2,000** peaks of
   the TF itself (reliable de novo motifs without blowing up RAM):
   ```bash
   sort -k7,7 -rn RUN_NAME_peaks.narrowPeak | head -n 1500 | sort -k1,1 -k2,2n > interp_top1500.bed
   ```

!!! tip "Optional 1-minute smoke test before full depth"
    To verify BAM → `bam2bw` → config plumbing cheaply first, subsample each
    BAM to ~1,000 reads with `samtools view -b -s 42.<fraction>` (hashes read
    names, keeping paired mates together) and run the exact same JSON.

---

## 3. Generate & Edit `pipeline.json`

Build the baseline config from your replicate BAMs (repeat `-i` for each
replicate; `-u` unstranded, `-pe` paired-end; note `-p` means **peaks** in
`pipeline-json`, vs. **parameters JSON** in `pipeline`):

```bash
/path/to/envs/seqtfun031/bin/cherimoya pipeline-json \
  -s /path/to/genome.fa \
  -i /path/to/rep1.bam \
  -i /path/to/rep2.bam \
  -i /path/to/rep3.bam \
  -p /path/to/train_loci.bed \
  -m /path/to/H12CORE_meme_format.meme \
  -u -pe \
  -n RUN_NAME \
  -o RUN_NAME.pipeline.json
```

Make **three essential edits** to `RUN_NAME.pipeline.json` before submitting:

1. **Disable CUDA-graph capture** (top-level key) — avoids ~1-in-8
   `cudaErrorStreamCaptureInvalidated` crashes on WEXAC GPUs while keeping
   autotuned kernels:
   ```json
   "compile_mode": "max-autotune-no-cudagraphs"
   ```
2. **Set the genome's chromosome split** (defaults are `hg38` — for `mm10`,
   update all five places so `chr18` isn't silently dropped):
   ```json
   "training_chroms":   ["chr2","chr4","chr5","chr7","chr9","chr10","chr11",
                         "chr12","chr13","chr14","chr15","chr16","chr17","chr19","chrX"],
   "validation_chroms": ["chr8","chr18"],
   "test_chroms":       ["chr1","chr3","chr6"]
   ```
   - Also set `attribute_parameters.chroms` to `training + validation` and add
     `marginalize_parameters.chroms` set to `training`.
   - Set `preprocessing_parameters.callpeaks_gsize` to `"mm"` (mouse).
3. **Restrict interpretation loci in BOTH places:**
   ```json
   "attribute_parameters": {"loci": ["/path/to/interp_top1500.bed"], ...},
   "seqlet_parameters":    {"loci": ["/path/to/interp_top1500.bed"], ...}
   ```
   *(Setting only `attribute_parameters.loci` causes `IndexError: Boolean index has wrong length` in seqlets.)*

!!! note "Optional controls & negatives"
    - A free-MNase (GFP-MNase) control track gave zero gain on count or profile
      Pearson in ChEC-seq benchmarks — omit `-c` unless you specifically need a
      control.
    - GC-matched negatives (`cherimoya negatives`) depend only on the locus set,
      not the TF signal — generate once for a pooled locus set and pass `-neg`
      across every TF in the batch.

---

## 4. Submit on WEXAC `short-gpu`

Save a job script (e.g. `jobs/cherimoya.sh`) and submit with
`bsub < jobs/cherimoya.sh`:

```bash
#!/bin/bash
#BSUB -J cherimoya_RUN_NAME
#BSUB -q short-gpu
#BSUB -gpu "num=1:j_exclusive=no:gmem=16G"
#BSUB -R "rusage[mem=40000]"
#BSUB -M 40000
#BSUB -R "affinity[thread*10]"
#BSUB -oo logs/RUN_NAME.%J.log
#BSUB -eo logs/RUN_NAME.%J.err

# Load MEME module before `set -u`
if ! type module >/dev/null 2>&1; then
    [ -f /etc/profile.d/modules.sh ] && source /etc/profile.d/modules.sh
fi
module load MEME/5.5.0-GCC-10.3.0

set -euo pipefail
export PYTHONNOUSERSITE=1
export PATH="/path/to/envs/seqtfun031/bin:$PATH"

nvidia-smi --query-gpu=name,memory.total --format=csv
/path/to/envs/seqtfun031/bin/cherimoya pipeline -p RUN_NAME.pipeline.json
```

### Preemption & Resuming

`short-gpu` jobs (6 h limit) are preemptable and automatically requeued from
scratch if `"model"` is still `null` in the JSON.

!!! warning "Protect the checkpoint as soon as training finishes"
    Once the log reaches `Step 2: Calculating attributions`, back up
    `RUN_NAME.torch` and `RUN_NAME.negatives.bed` and point
    `RUN_NAME.pipeline.json` at them:
    ```json
    "model": "RUN_NAME.torch",
    "negatives": ["RUN_NAME.negatives.bed"]
    ```
    If LSF preempts during attribution/MoDISco, the requeued job skips training
    instead of overwriting a finished checkpoint. (Also avoid viewing `.log`
    files in Excel over SMB while a job runs — file locks cause immediate
    `PermissionError` / `Text file busy` crashes.)

---

## 5. Reading Outputs & Attribution Gotchas

- **`RUN_NAME.validation.performance.tsv` & `RUN_NAME.test.performance.tsv`:**
  - `count_pearson` = **peaks-only** ranking (harder; > 0.5 decent, 0.7–0.9+
    strong).
  - `all_count_pearson` = **peaks + negatives** (bimodal; what BPNet papers
    typically report). Never compare peaks-only against peaks+negatives, and
    re-score models on one shared negatives set via `cherimoya evaluate` when
    comparing runs.
  - `profile_pearson` = profile shape correlation.
- **`RUN_NAME_modisco/report.html`** & **`RUN_NAME_marginalize/marginalization.html`**:
  discovered motifs and motif insertion response.

!!! warning "DeepLIFT/SHAP convergence & ISM fallback"
    Check convergence before trusting `cherimoya attribute` DeepLIFT/SHAP
    attributions — on ChEC-seq models, DeepLIFT/SHAP can fail to converge. For
    exact attributions, run chunked saturation mutagenesis with `tangermeme`
    over the central 400 bp (`saturation_mutagenesis(..., hypothetical=True)`),
    submitting each ~5,000-locus chunk as its **own** LSF job (`rusage[mem=24000]`)
    so LSF cgroup page-cache from repeated FASTA reads doesn't trigger
    `TERM_MEMLIMIT`.

---

## 6. Using the Trained Model in `pymisha` & the Browser

Once `RUN_NAME.torch` is trained, plug it directly into the rest of the stack:

- **Live `pymisha` virtual tracks & variant/edit scoring:** load via
  `pmnn.gvtrack_create_cherimoya(...)` — see [`pymisha_nn`](pymisha_nn.md).
- **Interactive genome browsing & live in-silico motif knockouts:** pass
  `--cherimoya my_tf=/path/to/RUN_NAME.torch` to
  [`mishadb-browser`](../tools/mishadb_browser.md).
- **Custom motif-spacing experiments:** wrap with
  `LogCountWrapper(ControlWrapper(Cherimoya.load("RUN_NAME.torch", device="cuda").eval()))`
  and `tangermeme.ersatz.multisubstitute`.
