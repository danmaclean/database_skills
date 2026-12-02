# MEMORY — durable facts & gotchas

Committed, in-repo memory (travels with the branch). Durable conventions and hard-won gotchas — not
session chatter. Much of this is inherited from the allied stats-book migration (`../intro_to_stats`).

## Who / working style
- **Author:** Dan MacLean, TSL Bioinformatics. Sole maintainer; these are live, in-use MSc course
  materials. Be conservative about anything readers see; confirm before live-facing changes.
- **Migrate VERBATIM; flag, don't silently "fix."** A pilot on the stats book silently changed a value
  and the author (rightly) caught it. Surface content quirks for the author's call. Ping as you go.
- **The author merges PRs.** Open the PR, wait for the `render` check, hand over the link. (All PRs on
  2026-12-02 went this way; an agent-side `gh pr merge` to `master` was blocked by the permission system.)
- **Ask before starting apps or heavy local jobs.** On 2026-12-02 an agent started Docker Desktop and a
  1.7 GB emulated container test unannounced, then relaunched Docker after the author had quit it. The
  author: "you should have warned me… That's a dodgy thing to just kick off from a terminal!" Say what
  it is and what it costs, and wait for a yes. If something you started stops, ask before restarting it.
- **The author tests on Colab; agents can't.** For anything that runs in the course Colab, push a
  branch, give the author the exact cell(s) to paste and what output to expect, and iterate on what
  they paste back. That loop found and fixed two bugs in ~15 minutes on 2026-12-02.

## This project's defining constraint
- **No R. At all.** The source `learnr` tutorials use only `question()` MCQs — no code exercises, no
  computation, no data, no images. So this book is pure Quarto markdown + the `naquiz` Lua filter:
  **no `renv`, no R install, no webR/quarto-live, no `itssl`, no r-universe.** This is the whole reason
  the migration is easy. The one inline R expression in the genome source (`round((531/591)*100,2)`)
  is replaced with the literal `89.85`. If anyone reaches for webR here, stop — it's not needed.

## naquiz (the one extension)
- Vendored at `_extensions/nareal/naquiz`, listed under `filters:` in `_quarto.yml`. Question syntax:
  `:::::{.question}` (5 colons) → `::::{.choices}` (4) → `:::{.choice}` / `:::{.choice .correct-choice}`
  (3). One correct choice per question.
- **CSS scope fix is VENDORED and must be preserved.** Upstream `buttons.css` shipped
  `[id^="no"] { color: red }` (for wrong-answer badges), which also matched any element whose id
  starts with "no" — Quarto auto-generates section ids from headings, so a heading like "Not all…"
  turned whole sections red. Fixed by scoping to `.choices [id^="no"]` / `.choices #correct`.
  **Re-running `quarto add nareal/naquiz` overwrites this** — don't; if you must, re-apply the fix.
- naquiz shows **no per-answer feedback** — that's why each question gets a collapsible "Why?"
  `callout-note` (we're adding these fresh; the source had none).
- **Debugging rendered-page look (red text/layout):** inspect the real rendered DOM/computed styles
  in a browser, don't theorise. The stats-book scratchpad had a Playwright harness (`find-red.mjs`)
  that renders → serves `docs/` → reads computed colours; reuse that pattern if CSS bleed recurs.

## Course Colab (allied repo `danmaclean/databases_colab`)
- The notebook students open is linked from `index.qmd`. Students get a mostly blank notebook and type
  the book's commands themselves; the author supplies only the setup cell:
  `!curl -fsSL https://raw.githubusercontent.com/danmaclean/databases_colab/main/setup.sh | bash`.
  The notebook fetches from **`main`**, so a merge there reaches students on their next setup run.
- `setup.sh` = pinned micromamba + exact lock file (`dbskills-linux-64.lock`) → `/opt/dbskills`, with
  launcher scripts in `/usr/local/bin` that use `micromamba run`. Colab's own Python is untouched.
  About 2 minutes on Colab. It reinstalls only when the lock file's checksum changes.
- **`fastq-dump` and `spades.py` there are stand-ins**, written by the author because the real tools
  were too slow/painful in class. `fastq-dump` knows only the three course runs (`SRR3144643`,
  `SRR3144708`, `SRR4434292`), downloads ready-made fastq from ENA and prints hard-coded spot counts;
  for the paired runs it interleaves both mates into `SRR….fastq` with `seqfu`. `spades.py` prints a
  canned log and fetches a pre-computed `test_assembly/`. So **new accessions or different spades
  options in the book will not work on Colab** without editing those scripts.
- **BUSCO is pinned at 5.4.2 and needs Python ≤ 3.10** — it calls `open(..., 'rU')`, removed in 3.11
  (fails with `ValueError: invalid mode: 'rU'`; an earlier symptom is `SyntaxWarning: invalid escape
  sequence '\w'`). The lock pins Python 3.10. Unpinned, BUSCO resolves to 6.x, which has not been
  checked against the genomes chapter's `epsilonproteobacteria_odb10` command and `n:591` answer.
- To change a tool/version: edit `environment.yml`, run `./make-lock.sh` (solves for linux-64 from any
  OS), have the author test the branch on a fresh Colab, then merge.
- **`conda.anaconda.org` fails TLS from inside containers on the author's machine** ("self-signed
  certificate in certificate chain"); the author's own mamba is configured for `repo.prefix.dev`.
  The committed lock file must keep `conda.anaconda.org` URLs (Colab is fine with them); a local
  container test needs the host swapped to the mirror. Simpler: test on Colab.

## External data sources (they change under us)
- **EnsemblBacteria:** redesigned in 2026; `bacteria.ensembl.org` redirects to the new Ensembl site.
  The book uses the frozen archive `https://jun2026-bacteria.ensembl.org` (release 63). The archive's
  genome search/filter is JavaScript-driven and can't be scraped; approximate counts can be checked from
  `https://ftp.ensemblgenomes.ebi.ac.uk/pub/bacteria/release-63/species_EnsemblBacteria.txt`, but the
  **site's own filter is the authority** (the list suggested 12–14 K-12 genomes; the author's click
  check gave ~14). Download links on archive pages point at `release-63` on that FTP host.
- **ENA fastq downloads:** about 1 MB/s **per connection** (measured from here and seen on Colab), so
  run downloads in parallel. Use `https://ftp.sra.ebi.ac.uk/...`, not `ftp://` — FTP from Colab
  aborted mid-file and once sat 15 minutes on a closed control connection. File lists and read counts
  per run: `https://www.ebi.ac.uk/ena/portal/api/filereport?accession=<RUN>&result=read_run&fields=...`.
- The two RNA-seq runs are **paired-end** at ENA (`_1`/`_2`); the book uses `_1` only, as single-end.

## Hosting / deploy — LIVE (2026-07-02)
- **Live at https://danmaclean.github.io/database_skills/**, repo `danmaclean/database_skills`
  (public). `gh-pages` branch serves the site; `publish.yml` rebuilds it from `master` on every push.
  **Never commit `docs/`** (git-ignored). Don't hand-edit `gh-pages` (CI-generated).
- **`gh-pages` must exist BEFORE `quarto publish` / the CI publish action will work** — both error
  with "the remote origin does not have a branch named gh-pages" on a fresh repo, and
  `quarto publish gh-pages --no-prompt` will NOT bootstrap it (the `--no-prompt` flag suppresses the
  "create it? Y/n" and just fails). **Bootstrap once:** create an orphan `gh-pages` branch by hand and
  push it (did this via a throwaway `git worktree add --detach` + `git checkout --orphan gh-pages` +
  a `.nojekyll`/placeholder commit), *then* `quarto publish gh-pages --no-prompt` populates it and the
  CI takes over on later pushes.
- **Pages source was auto-enabled by `quarto publish`** here (API set source=`gh-pages`, path `/`), so
  the manual Settings→Pages flip that the stats book needed was NOT required this time. (The PAT could
  enable Pages after all.) The `git push` of `master` to the brand-new repo also worked without the
  selected-repos allow-list issue biting. If a future new repo *does* 403 on first push, add it to the
  fine-grained PAT's selected repos or commit the first file via the web UI.
- The PAT still **cannot rerun workflows** (no Actions:write) — re-trigger `publish.yml` with an empty
  commit push, not a rerun.
- Source repos `TeamMacLean/transcriptome_dbs`, `genome_dbs`, `structural_dbs` are on branch `main`.
  They are **read-only inputs** here. Their shinyapps.io deployments were undeployed by the author on
  2026-07-02 after sign-off.
- **Checking a change is live:** after `publish.yml` succeeds, Pages takes about a minute more. Fetch the
  page with a cache-busting query string, or check `origin/gh-pages` directly, before reporting it live.

## Shell / environment (inherited conventions)
- **Don't prepend `export PATH=…`** to Bash calls — the login PATH already resolves git/gh/quarto.
- **Don't wrap R (or `~`) in bash variable assignments** — a `~` trips tilde-expansion permission
  prompts. (Rarely relevant here since there's no R.)
- **gh** is authed as `danmaclean`. The PAT **cannot rerun workflows** (no Actions:write) — re-trigger
  via an empty commit. See the Pages/selected-repos caveat above.
- Prefer absolute paths / `git -C <dir>` over `cd` (compound `&&` chains prompt if any segment isn't
  allowlisted).
- **Local `quarto render` occasionally segfaults** (Deno crash, seen once on 2026-12-02); a re-run was
  clean. Don't chain `quarto render | tail && git commit` — the pipe hides the failure. Check the
  "Output created" line (or the exit status) before committing.