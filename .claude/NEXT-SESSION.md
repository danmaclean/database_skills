# NEXT SESSION — current status & what to do next

Live handoff. Update as work progresses. (Plan = `ROADMAP.md`; contract = `SPEC.md`; gotchas = `MEMORY.md`.)
Last updated: 2026-12-02.

## Where we are

**LIVE and in use by students.** Migration finished 2026-07-02; the repo is now in maintenance. The
book is published at **https://danmaclean.github.io/database_skills/**.

**Latest session (2026-12-02) — maintenance during a live lab; all merged and live:**

- EnsemblBacteria step repointed to the frozen archive; K-12 answer "about 26" → "about 14" (PRs #1, #2).
- Read download flipped to `wget` from ENA, `fastq-dump` moved to a callout (PR #3).
- Course Colab setup rebuilt in `danmaclean/databases_colab` (its PRs #1, #2); the author swapped the
  notebook's setup cell for the one-liner.
- Details for each are in the dated sections below.

**▶ Open follow-ups from 2026-12-02 (none blocking):**

1. **`kallisto quant` on the `_1.fastq.gz` files** and **`fastq-dump SRR3144643`** (paired path of the
   Colab stand-in) have not been run end to end on the new Colab setup. The author confirmed the tools
   are installed and expects them to be fine. First thing to check if a student reports trouble.
2. **Example `abundance.tsv` table in `01-transcriptomes.qmd`** was produced from the old data path
   (both mates in one file, older kallisto). Students now quantify forward reads only with kallisto
   0.51.1, so their `est_counts`/`tpm` will not match the printed example. It is illustrative ("part of
   which looks like this"), no quiz depends on it — flagged for the author, not changed. (Same block has
   a pre-existing `abundances.tsv` / `abundance.tsv` naming mismatch.)
3. **BUSCO complete/missing counts** — the author confirmed `n:591` on the new setup; the book's
   531 found / 59 missing (89.85%) come from the canned example output and were not compared.
4. Not confirmed whether `gca_004802935` is literally the first row after filtering; the text now says
   "the top correctly matching result (the one with assembly accession `gca_004802935`)".

**Original go-live state (2026-07-02):**

- **`master`** = the trunk AND live source (scaffold + 3 converted chapters + author-approved fixes +
  FLAGS/AUTHOR-REVIEW docs), pushed to `github.com/danmaclean/database_skills` (public).
- **`gh-pages`** = CI-managed live Pages source (don't hand-edit). GitHub Pages source was
  **auto-enabled** by `quarto publish` (source = `gh-pages`, path `/`) — the manual Settings→Pages
  flip was NOT needed this time.
- **CI:** `publish.yml` renders + publishes to `gh-pages` on every push to `master` (green);
  `render.yml` gates PRs/feature branches. Both Quarto-only (no R/renv).
- **Author sign-off applied:** `taxid-1` K12f→K12, structures `dda321`→`d3d32a1`; `dload-2`
  single-correct and the structures Aims rewrite confirmed OK. Decision trail in `AUTHOR-REVIEW.md`.
- **Question tallies:** 12 + 14 + 11 = 37, each one `.correct-choice` + a "Why?" callout.

**▶ Remaining follow-ups (non-blocking):** optional in-browser click-test of naquiz on the live pages;
future maintenance of the drift-prone answer counts flagged in `AUTHOR-REVIEW.md`. (The three
shinyapps.io tutorial deployments have been **undeployed** by the author, and the old
`danmaclean/databases` sub-book repo is **archived** — both done 2026-07-02.)

> **Incident/lesson (2026-07-02):** a stray no-op `fork` launched during scaffolding inherited the
> full plan and autonomously ran the whole conversion *in parallel* with the intended agents, doing
> git surgery (branch moves, an amend) that tangled history and briefly looked like data loss.
> Nothing was lost; history was rebuilt cleanly off `master`. **Lesson: never leave a `fork` running
> with a vague/no-op prompt — it will act on your whole context. Kill stray agents immediately.**

## Course integration & parity (done 2026-07-02, after go-live)

`database_skills` now replaces the old `databases` sub-book everywhere in the course:

- **Folded the `databases` sub-book text into this book** (branch `add-course-text`, merged to `master`):
  new `00-primary-secondary.qmd` background chapter (verbatim from `databases/02-primary-secondary.qmd`),
  prerequisites (tool installs + Colab) added to the `index.qmd` preface, and an "About this chapter"
  Questions/Objectives opener prepended to each tutorial. Old shinyapps-link callouts dropped.
- **Repointed the two course hubs** at `https://danmaclean.github.io/database_skills/`:
  - `danmaclean/data_science` (main MSc hub) — link in `genomics.qmd`.
  - `danmaclean/data_science_tsl` (institute variant) — link in its own `onlinedatabases.qmd` chapter.
  Both hubs serve from **committed `docs/`** (no CI) and have **executable R chapters**, so rather than a
  full renv render (which churns every page's `last-modified` date) the URL was swapped **surgically** in
  three places each: the source `.qmd`, the built `docs/*.html`, and Quarto's `idx/*.json` cache. Both live.
- **Removed dead chatbot sidebar links from `data_science_tsl`** (parity with `data_science`, which had
  already dropped them): four `other-links` chatbots on the defunct `tsl-bioinformatics.shinyapps.io`.
  Removed the `other-links` block from `_quarto.yml` and stripped the one-line
  `<div class="quarto-other-links">…</div>` sidebar block from all 11 committed `docs/*.html`. Live.
- **Originals retired:** author undeployed the three shinyapps tutorials; `danmaclean/databases` archived.
  Residual: the two hubs' downloadable **PDF/EPUB** still show the old DB URL until their next full render
  (cosmetic; chatbot links were HTML-sidebar-only so never in the PDFs).

## EnsemblBacteria archive repoint (2026-12-02)

EnsemblBacteria was redesigned; `bacteria.ensembl.org` now 308-redirects to the new `www.ensembl.org`.
`01-transcriptomes.qmd` now sends students to the archive **https://jun2026-bacteria.ensembl.org**
(release 63) plus a callout telling them to stay on the archive. Checked against the archive: the
`Search for a genome` box, the `gca_004802935` assembly page, its `Gene annotation` → `FASTA` link and
the `cds/Escherichia_coli_k_12_gca_004802935.ASM480293v1.cds.all.fa.gz` file all still exist. Release-63
species list has ~1,257 *E. coli* genomes ("about 1,200" holds). `ensembl-2` (K-12 genome count) was
"about 26"; the author click-checked the archive and the filter gives ~14, so the answer is now
"about 14" (author decision, 2026-12-02). The archive is frozen, so these counts should no longer drift.

## Read download switched to wget from ENA (2026-12-02)

Author decision after a slow lab: in `01-transcriptomes.qmd` the main thread now downloads the two
`_1.fastq.gz` files from ENA over HTTPS with `wget` (in parallel), counts reads with
`gunzip -c … | wc -l` ÷ 4, and runs `kallisto quant` on `SRR…_1.fastq.gz`. `fastq-dump` is now a
collapsed callout. Measured: ENA serves ~1 MB/s per connection (parallel connections scale), so the two
files take ~10–15 min.

## Colab tool setup rebuilt (2026-12-02)

The course Colab's tools live in **`danmaclean/databases_colab`** (not this repo). Its setup is now one
cell: `!curl -fsSL https://raw.githubusercontent.com/danmaclean/databases_colab/main/setup.sh | bash`
(the author edited the base notebook). `setup.sh` installs `kallisto`, `prokka`, `busco`, `seqfu` with
micromamba from an exact lock file into `/opt/dbskills` (~2 min on Colab; replaces the old
condacolab / `python=3.7` cell). Things to know:

- **`fastq-dump` and `spades.py` on Colab are course stand-ins, not the real tools.** `fastq-dump`
  fetches ready-made fastq from ENA (now over HTTPS, paired files in parallel) and prints hard-coded
  spot counts; `spades.py` prints a canned log and fetches a pre-computed `test_assembly/`.
- **BUSCO is pinned at 5.4.2 and needs Python ≤ 3.10** (it uses `open(..., 'rU')`); the lock pins
  Python 3.10. Bumping BUSCO means re-checking the genomes chapter's `odb10` command and answers.
- To change a tool version: edit `environment.yml` there, run `./make-lock.sh`, test on a fresh Colab.
- Author-tested on Colab: setup, `fastq-dump SRR4434292`, `spades.py`, `prokka`, `busco` (n:591).

## Key facts / maintenance notes

- **This book has no R** — pure Quarto + naquiz. Don't add webR/renv/knitr. Don't re-`quarto add` naquiz
  (clobbers the vendored `.choices`-scoped CSS fix; see `MEMORY.md`). Migrate-verbatim/flag-don't-fix and
  the known content quirks are in `SPEC.md` / `AUTHOR-REVIEW.md`.
- **`master` = trunk + live source**; `publish.yml` republishes `gh-pages` on every push. Never commit `docs/`.
- **PR flow:** feature branch → PR → `render` check → **the author merges** (see `CLAUDE.md`). Pages
  goes live about a minute after `publish.yml` finishes.
- **The book and `danmaclean/databases_colab` are coupled** — commands, file names and tool versions
  must agree. See `MEMORY.md` → "Course Colab".
- **Committed-docs hubs (`data_science`, `data_science_tsl`):** to change a link without a heavy render,
  edit source `.qmd` + `docs/*.html` + `idx/*.json` together (the surgical pattern used here).
- **Drift-prone answers** (live DB counts) are catalogued in `AUTHOR-REVIEW.md` for a future refresh pass.

---
*History: scaffolded (Phase 0) → 3 chapters converted via parallel agents (Phase 1) → integration/QA
(Phase 2) → author review + go-live (Phase 3) → course integration/parity → maintenance (2026-12-02:
EnsemblBacteria archive, wget read download, Colab setup rebuild). The conversion agent prompts remain in
`.claude/prompts/` for reference.*