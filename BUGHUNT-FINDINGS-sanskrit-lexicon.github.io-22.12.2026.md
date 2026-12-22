_Created: 22-12-2026 · Last updated: 22-12-2026_

# Nightly Bug Hunt — sanskrit-lexicon.github.io — 22-12-2026

MG ruling 26-09-2026: nightly, one repo, auto-fix HIGH. Read-only static hunt of the repo's
CODE surfaces: `scripts/`, `tools/dict-pages/`, `.github/`. Skipped per scope: vendored copies
(`cologne/highlighter/index_files/*` — jquery/piwik page assets, `cologne/highlighter/hilitor*.js`
— vendored Hilitor library), `gcse/`, HTML report directories (`PWK/`, `VCP/`, `CORRECTIONS/`,
`hwnorm1/`, `verbs/`), data giants, lockfiles. Model: GLM-5.3-Flash (zai-coding-plan).
**Elapsed: ~35 min wall** (hunt ~15 min → fix + probes ~5 min → land ~10 min).

## Verified green (ran this run, not assumed)

| Check | Result |
|---|---|
| `python3 scripts/cite_page_sync.py --check` | `CHECK OK: cite.html in sync (35 DOI rows, JSON-LD valid)` |
| `python3 scripts/changelog_duplicate_bullets.py` | `CHANGELOG.md: no duplicated entries` (rc 0) |
| `python3 scripts/changelog_released_headings.py` | `unchanged vs HEAD — no released heading removed` (rc 0) |
| `python3 -m ruff check --select=E9,F63,F7,F8 scripts tools` (repo's own pre-commit gate) | `All checks passed!` |
| `python3 -m py_compile` on all 7 python scripts in `scripts/` + `tools/dict-pages/` | OK |
| `node --check cologne/highlighter/hilitor.js` + `hilitor-utf8.js` | OK |
| `sitemap.xml`, `dictionaries.xml` XML well-formedness (ElementTree parse) | OK |
| JSON-LD cross-refs: `cite.html` `#organization`/`#website` refs resolve to `index.html` `@id` nodes | OK, no dangling refs |
| Secret sweep (api_key/token/secret/password/AKIA/ghp_/github_pat_) over `scripts/ tools/ .github/ *.md *.html *.xml` | clean — **no committed secrets, no credential GTD row needed** |
| Root `sitemap.xml` vs `build_sitemap_index()` output | byte-identical |

## Findings (ranked)

### HIGH-1 — `--hub` regen silently produces a clobber of the published `#cite` table — **FIXED in this run**

- Where: [tools/dict-pages/gen_dict_page.py](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/gen_dict_page.py#L511-L514) (pre-fix `--hub` branch), template at [L363-L442](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/gen_dict_page.py#L363-L442)
- Class: data loss on the published surface via the repo's own stale generator (the exact
  "clobbered-by-regeneration" regression class `scripts/cite_page_sync.py` was built for — but
  on the one surface that script does **not** guard).
- Evidence (ran): committed root `index.html` is 24 511 bytes and carries `id="cite"` (1 hit);
  fresh `build_hub()` output is 13 304 bytes with **0** `id="cite"` hits. The established
  regen→commit workflow is real, not hypothetical: the committed root `sitemap.xml` is
  **byte-identical** to `build_sitemap_index()` output — generator output does get committed to
  root. A routine `--hub` + commit would remove the whole Cite & DOI table (35 DOIs) from the
  public landing page. `cite_page_sync.py --check` would only catch it on a manual run — it is
  wired into **no** workflow (see MEDIUM-2).
- Fix landed: the `--hub` mode now compares the fresh hub against the committed root
  `index.html` and **fails loud without writing** on drift (same philosophy as
  `cite_page_sync.py --check`), pointing the maintainer at the hand-maintained surface.
- Verification (ran): drift case exits 1 with the DRIFT message and writes nothing; in-sync
  case (scratch copy, root `index.html` := generator output) still writes, rc 0; `py_compile` OK;
  all repo gates re-run green after the edit (see table above).

### HIGH-2 — `--sitemap` regen silently drops `cite.html` from the committed sitemap — **FIXED in this run**

- Where: [tools/dict-pages/gen_dict_page.py L478-L489](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/gen_dict_page.py#L478-L489) (`build_dictionaries_sitemap()`), committed surface [dictionaries.xml](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/dictionaries.xml#L6-L11)
- Class: same clobber family as HIGH-1, but it lands via the generator's **normal** output
  (no copy step needed): `--sitemap` + commit is exactly how the current `dictionaries.xml`
  was produced.
- Evidence (ran): committed `dictionaries.xml` has 33 `<loc>` entries including
  `https://sanskrit-lexicon.github.io/cite.html` (priority 0.9, lastmod 2026-11-08); generator
  output had 32 and was missing exactly `cite.html` (diff of loc sets printed both ways).
  Search engines reading the regen'd sitemap lose the Cite & DOI page over time.
- Fix landed: `cite.html` added to the urlset (priority 0.9, matching the committed entry).
- Verification (ran): post-fix generator emits 33 locs; `committed-minus-generator` set is now
  empty. (Note, by design not touched: a regen still stamps `lastmod = today` for all rows —
  acceptable, `lastmod` is regen-time metadata; only the omission was the bug.)

### MEDIUM-1 — `cite_page_sync.py` "exactly one DOI per row" contract is enforced as a total count

- Where: [scripts/cite_page_sync.py L40-L42](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/scripts/cite_page_sync.py#L40-L42)
- Evidence (ran, synthetic probe against the real module): a tbody with row DOI counts
  1 + 0 + 2 passes `len(dois) != len(rows)` (3 == 3); `dois[0]` is still the umbrella, but
  `dois[1:]` then renders a shifted per-dictionary `Dataset` list into the JSON-LD — one
  dictionary cited with the wrong/foreign DOI. Today's table is 35 rows / 35 DOIs, so the
  published page is correct; the guard is what under-enforces. Report only (per ruling).
- Follow-up: GTD `@DO` row filed — tighten to a per-row exactly-one check.

### MEDIUM-2 — the H7887 drift guard runs nowhere in CI

- Where: [.github/workflows/](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/.github/workflows/) — only `changelog-lint.yml`, `readme-guard.yml`, `dependabot-auto-merge.yml` exist; none invoke `scripts/cite_page_sync.py --check`.
- Evidence (ran): `ls .github/workflows/` + read of each file. HIGH-1's fix makes the
  *generator* fail loud, but a hand-edit of `index.html` that forgets the regen step still
  only surfaces on a manual `--check`. GTD `@DO` row filed: wire the check into a workflow.

### LOW-1 — raw `IndexError` on an empty `#cite` tbody

- Where: [scripts/cite_page_sync.py L37](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/scripts/cite_page_sync.py#L37)
- Evidence: code path — if the `#cite` regex matches an empty/tabless tbody, `rows[0]` raises an
  unhandled IndexError traceback instead of the script's own graceful `SystemExit` convention.
  Loud, not silent; cosmetic severity. Report only.

### LOW-2 — `rollout_prs.py` crashes mid-rollout if `out/<REPO>/index.html` is missing

- Where: [tools/dict-pages/rollout_prs.py L62](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/rollout_prs.py#L62)
- Evidence: `(OUT / repo / "index.html").read_text()` with no existence guard — uncaught
  `FileNotFoundError` lands *after* branches/PRs for earlier repos in the list were already
  created. One-off ops script, fail-visible. Report only.

### LOW-3 — `make_shared_card.py` is Windows-only

- Where: [tools/dict-pages/make_shared_card.py L7](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/make_shared_card.py#L7)
- Evidence: hardcoded `Path("C:/Windows/Fonts")` + `georgiab.ttf` — PIL raises on macOS/Linux
  (this box is macOS). Unrunnable off-Windows, README calls it "Reusable". Report only.

### LOW-4 — `add_nojekyll.py` ignores the default-branch lookup failure

- Where: [tools/dict-pages/add_nojekyll.py L22](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/add_nojekyll.py#L22)
- Evidence: `_, default, _ = run([...])` never checks the returncode; on failure `default=""`
  propagates into `?ref=` and `branch=` params, failing later with a confusing downstream
  error. Report only.

### LOW-5 — dead `master` branch filter in `changelog-lint.yml` + dirty shared tree

- Where: [.github/workflows/changelog-lint.yml L20,L22](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/.github/workflows/changelog-lint.yml#L20)
- Evidence (ran): `gh api repos/sanskrit-lexicon/sanskrit-lexicon.github.io --jq .default_branch`
  → `main`; `git branch -a` → no `master`. Committed `[main, master]` carries a nonexistent
  branch (harmless — GitHub ignores unknown filters). Separately, the shared main tree holds an
  **uncommitted** local edit flipping it to `[main, main]` (`git diff` shows the hunk; file
  mtime 15-12-2026). Either value works; the tree should be made deliberately clean or
  committed. I do not edit shared trees — GTD `@DO` row filed for MG-free-of-judgment cleanup.

### LOW-6 — risk note (not a defect): Dependabot fallback merges immediately

- Where: [.github/workflows/dependabot-auto-merge.yml L35](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/.github/workflows/dependabot-auto-merge.yml#L35)
- Evidence: `gh pr merge --auto --squash "$PR_URL" || gh pr merge --squash "$PR_URL"` — when
  auto-merge is unavailable the fallback squash-merges **immediately**, with no check-wait.
  The header comment documents this as intended and suggests an unimplemented semver-major
  hold-back gate. Flagged as an accepted supply-chain risk for awareness; no action taken
  (human call, never agent-decided).

## Fix landed in this run (HIGH set)

Single-file minimal diff to [tools/dict-pages/gen_dict_page.py](https://github.com/sanskrit-lexicon/sanskrit-lexicon.github.io/blob/main/tools/dict-pages/gen_dict_page.py):
1. `--hub` drift guard: fail loud, write nothing, when the committed root `index.html` differs
   from `build_hub()` output (HIGH-1).
2. `cite.html` (priority 0.9) added to `build_dictionaries_sitemap()` urlset (HIGH-2).

Probes executed post-fix: py_compile OK; `--hub` drift → exit 1 + DRIFT message, nothing
written; `--hub` in-sync (scratch) → rc 0 written; `--sitemap` → 33 locs, `cite.html` present,
committed-minus-generator now `[]`; all repo gates re-run green (table above).
Max-3-attempts budget: used 1, no reverts.

## GTD residuals (filed 22-12-2026 via `gtd_mint_row.py`, owner MG, tag @DO)

1. Wire `scripts/cite_page_sync.py --check` into a GitHub Actions workflow (closes the
   index.html/cite.html drift class automatically) — closes MEDIUM-2.
2. Harden `cite_page_sync.py` DOI check from total-count to per-row exactly-one — closes MEDIUM-1.
3. Resolve the uncommitted `.github/workflows/changelog-lint.yml` edit in the shared main tree
   (commit `[main, main]` deliberately or revert to `[main, master]`) — closes LOW-5.

## Scope & fences

No `stenogrammy/` paths exist in or were touched by this hunt. No shared-tree edits: report,
fix, and CHANGELOG entry landed via claimed worktree
`~/Documents/GitHub-worktrees/sanskrit-lexicon.github.io/bughunt-2212-95892` off
`origin/main` @ `fb4220a`, delivered by PR (merged this run). No force-push, no history
rewrite, no credential rotation, no votes.

_Dr. Mārcis Gasūns_
