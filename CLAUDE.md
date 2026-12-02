# CLAUDE.md

Guidance for Claude Code (and any agent/session) working in this repository.

## ▶ START HERE (read at the start of every session)

This repo carries its own working context in **`.claude/`** (committed, so it travels with the branch). Read these first:

- **`.claude/NEXT-SESSION.md`** — current status, what's in flight, the exact next steps. *Read first.*
- **`.claude/MEMORY.md`** — durable gotchas and conventions (naquiz CSS fix, flag-don't-fix policy, the
  course Colab, external-database drift, etc.).
- **`.claude/SPEC.md`** — the conversion specification: exactly how a source `learnr` tutorial was turned into a chapter of this book. Still the reference for chapter structure and voice.
- **`.claude/ROADMAP.md`** — the migration plan, the phases, the decisions behind them (historical).
- **`.claude/prompts/`** — the prompts used by the conversion + integration agents (historical).

**Status:** the migration is finished and the book is **live and in use by students**. Work here is now
*maintenance*: keeping the text in step with the public databases and the course Colab.

## What this is

Source for the Quarto book **"Finding and Using Biological Databases"** by Dan MacLean — three self-checking tutorials that school and practice learners on public **transcriptome**, **genome**, and **structural** databases. It is part of an MSc bioinformatics course, allied to the "Intro to Stats" handbook (`../intro_to_stats`).

**Origin:** these were three separate `learnr`/Shiny apps on shinyapps.io
(`TeamMacLean/transcriptome_dbs`, `genome_dbs`, `structural_dbs`). We are consolidating them into
**one static Quarto book that runs entirely in the browser**, removing the Shiny server dependency
and its hosting cost. The interactive multiple-choice self-checks are provided by the
[`naquiz`](https://github.com/nareal/naquiz) Quarto filter.

Published site: https://danmaclean.github.io/database_skills/

## The single most important fact

**This book contains no R.** The source tutorials use `learnr::question()` for multiple-choice
questions and nothing else — there are **no code exercises, no computation, no data, no images**.
So, unlike the stats book, this project needs **no `renv`, no R, no webR/quarto-live, no `itssl`**.
It is pure Quarto markdown + the `naquiz` Lua filter. **Keep it R-free** (see `.claude/SPEC.md`).

Nothing in the book executes. The command lines in the chapters (`wget`, `kallisto`, `prokka`,
`busco`, …) are typed by the students themselves, in the course Colab or on their own machine.

## The book depends on two things outside this repo

1. **The course Colab** — tool setup lives in **`danmaclean/databases_colab`** (`setup.sh` + a conda
   lock file). On Colab, `fastq-dump` and `spades.py` are **course stand-in scripts**, not the real
   tools. **The book's commands and file names must stay in step with that repo**: if you change a
   command, a file name or a tool version in a chapter, check whether `databases_colab` needs the
   matching change (and vice versa). Details in `.claude/MEMORY.md`.
2. **Live public databases** (GEO/SRA, ENA, EnsemblBacteria, PDBe, …). Sites get redesigned and
   counts drift, so steps and quiz answers go stale. Check instructions against the real site before
   changing them; the drift-prone answers are listed in `AUTHOR-REVIEW.md`. EnsemblBacteria steps use
   the frozen archive `https://jun2026-bacteria.ensembl.org`, not the redesigned site.

## Development process

- **Never commit directly to `master`.** Work on a feature branch, merge via a reviewed PR. `master`
  stays known-good and renderable.
- **`master` is the live source.** `render.yml` gates PRs/feature pushes on a clean `quarto render`;
  `publish.yml` renders on pushes to `master` and publishes to the **`gh-pages`** branch, which
  GitHub Pages serves. **Never commit `docs/`** (git-ignored build output).
- **Render before merging.** A chapter isn't done until `quarto render` completes with no error.
- **The author merges.** Open the PR, wait for the `render` check, hand over the link. Merging to
  `master` publishes to students within a couple of minutes, so it is the author's call.
- **Record what changed.** Update `.claude/NEXT-SESSION.md` in the same PR; when a quiz answer or a
  flagged quirk changes, update `AUTHOR-REVIEW.md` / `FLAGS-*.md` too.

## Build & preview

Pure Quarto — you only need Quarto installed (no R, no `renv`).

```sh
quarto render                       # build the whole book into docs/
quarto preview                      # live-reload preview while editing
quarto render 01-transcriptomes.qmd # render a single chapter
```

## Conventions

- **naquiz extension is vendored** at `_extensions/nareal/naquiz` and carries a **CSS scope fix**
  (`.choices`-scoped selectors) — re-running `quarto add nareal/naquiz` would overwrite it. See
  `.claude/MEMORY.md`.
- **Flag quirks, don't silently "fix" them.** The content was migrated verbatim and has known quirks
  (listed in `SPEC.md` / `AUTHOR-REVIEW.md`). Change what students read only when the author asks for
  it or agrees to it; otherwise surface the issue and leave the text alone.
- **Chapter structure & voice** — see `.claude/SPEC.md`.
