_Created: 05-07-2026 · Last updated: 30-11-2026_

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
<!-- entries land in changelog_queue/ -- appended via tools/changelog_queue_consume.py, consumed by cut_release.py at release-cut (H3355); direct bullets here are hook-blocked -->

## [0.1.2] - 2026-11-30

- Cite & DOI surfaces made dictionaries-only: dropped the ArabicInSanskrit + GreekInSanskrit rows (Zenodo 10.5281/zenodo.23151288 / 10.5281/zenodo.23151336) from the hub `index.html` `#cite` table and regenerated `cite.html` via `scripts/cite_page_sync.py` — both repos are research workspaces, not dictionaries, so they don't belong on a "Dictionary DOIs" page; `--check` green at 35 DOI rows + umbrella. (MG DOI-placement programme, 21-11-2026)
## [0.1.1] - 2026-11-18
### Added
- Standalone, deep-linkable **Cite & DOI page** (`cite.html`): hero umbrella-DOI cite line plus the
  full 37-row dictionary DOI table, JSON-LD `Dataset` identifier block (SEO playbook), and a
  `dictionaries.xml` sitemap entry. Generated from the hub `index.html` `#cite` table by
  `scripts/cite_page_sync.py` — re-run it after any table edit; `--check` fails loud on drift
  (the uni-koeln PR #28 → `819eba7` How-to-cite regression class, now guarded hub-side too).
  (H7887, MG DOI-placement programme 08-11-2026)

## [0.1.0] - 2026-08-30
### Added
- Shared social card (`cdsl-card.png`), default `og:image` via `_config.yml`/jekyll-seo-tag,
  and project sitemaps advertised from the domain-root `robots.txt`.
- `tools/dict-pages/`: CDSL dictionary landing-page generator (`gen_dict_page.py`) +
  shared card generator + rollout scripts, used to roll SEO/UX landing pages out to all
  21+ dictionary repos.
- Org-root landing page (`index.html`): grouped directory of all dictionary landing pages
  plus the analysis/tool sites (app, guides, atlas, observatory), generated from the same
  `DICTS` table as the per-dictionary pages.
- Domain-root sitemap index (`sitemap.xml` + `dictionaries.xml`) covering the hub and all
  dictionary landing pages.
- Full dictionary coverage: 10 more repos (VCP, BHS, BOP, VEI, IEG, INM, MCI, ACC, KRM,
  FRI) added to the hub + sitemap under a new "Reference works, glossaries & indexes"
  group — 31 dictionaries + 4 tools total.

### Fixed
- Hub grid hardened against ultra-narrow (<300px) viewport overflow (folded phones) via
  `minmax(min(100%,260px),1fr)`.

_Dr. Mārcis Gasūns_
