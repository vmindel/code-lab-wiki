# code-lab-wiki

Public bioinformatics wiki of sequencing workflows, ChEC-seq pipelines, Python + `pymisha` tools, and deep-learning notes.
Source for [vmindel.github.io/code-lab-wiki](https://vmindel.github.io/code-lab-wiki/).

Built with [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/) and deployed to GitHub Pages via Actions.

## Add a page

1. Create a Markdown file under `docs/` (`sequencing/`, `pipelines/`, `tools/`, or `deep_learning/`).
2. Register it in the `nav:` block in `mkdocs.yml` and link it from that section's `index.md`.
3. Commit and push to `main` — GitHub Actions rebuilds and republishes the site.

## Preview locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>. Pages live-reload on save.

## First-time setup (once per repo)

After the first push to GitHub:

1. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Re-run the failed first workflow if it ran before Pages was enabled.

The site URL will appear under Settings → Pages once the first deploy succeeds.
