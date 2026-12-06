# Curiosity-Guide

_Last verified: 2026-12-06._

Curiosity learning guide: a static HTML site served at guide.ignitecuriosity.org, kept on the `gh-pages` branch.
Owner: Curiosity Corp (cmd-curiosity). Default branch `main` holds only README.md, LICENSE and a placeholder in notes/.

## Where things live

- `gh-pages`: the live site (index.html, css/, js/, fonts/, images/, scripts/, CNAME = guide.ignitecuriosity.org). Site content changes go here.
- `main`: README.md, LICENSE, notes/research.md (one newline). It has diverged from gh-pages and is not the site.
- Serving: nothing in this repo's pipeline publishes the site. The CNAME on gh-pages is the only record; check overview before assuming the serving mechanism.

## Build, test, run, ship

- No build. Plain HTML, CSS and JS; open index.html in a browser to preview. Dependencies are vendored (Bootstrap, font-awesome 4.3.0), with no package manager.
- gh-pages `.gitlab-ci.yml` has one job, `check:local-refs` (node:26.7.0-trixie). It runs `scripts/check-new-missing-refs.sh` against the MR diff base and fails an MR that adds a page or stylesheet pointing at a missing local file (hypervoid/HyperVoid-Website#2). It runs on MR events and on gh-pages pushes.
- Ship a site change: MR into gh-pages, check green, merge.
- `main` has no `.gitlab-ci.yml`. An MR into `main` gets no pipeline: GitLab returns HTTP 400 "Missing CI config file", and `hyperharness ship` stops there (seen on MR !2, 2026-12-06).

## Layout and traps

- The check only flags references that a change adds. Existing missing references do not fail it.
- MR !1 (merged 2026-11, performance pass): YouTube iframes use `data-src`, set by js/custom.js near the viewport; FitVids matches `iframe[data-src*="youtube.com"]`, so keep that when editing embeds. The stroke.css link was removed but the file stays in the repo. Plugin images are WebP; the old PNGs were deleted.
- Overview's `REPOSITORY-INDEX.md` says this repo holds earlier Curiosity-Guide content. That content is on gh-pages, not on `main`.

## Decisions and policy

- ADRs: none in this repo.
- Repo policy: the site must not point at missing local files (the CI check above).

## Fleet standards

Fleet standards: `~/.claude/CLAUDE.md`. Ownership rules: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Not copied here.
