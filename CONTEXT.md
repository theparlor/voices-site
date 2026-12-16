---
title: voices-site, context
type: index
maturity: draft
created: 2026-12-16
updated: 2026-12-16
purpose: One line per file and folder of the voices-site repo, and what kind of repo it is
product: voices-site
product_class: document-shaped
baseline_compliance:
  tdd: partial
  observability: waivered
  distributed_tracing: waivered
  operational_dashboards: waivered
  rationale: The repo is one static page and its notes, so nothing in it runs, calls a model or sends an event.
---
# voices-site, context

The public page for Voices, a panel of expert voices that critiques your work and keeps each voice's disagreement
whole. This repo holds the page as it is served. The product itself, its panel logic, validator and tests, lives in
the private repo at `Core/products/voices/`. A change to what Voices is or claims starts there. A change to how the
page reads is made here, in `index.html`.

## What is here

| Path | What it holds |
|---|---|
| `index.html` | The whole site: one hand-written page with its styles in a `style` block, two inline SVG diagrams, no script, and its two typefaces loaded from Google Fonts. It carries a `noindex, nofollow` robots tag. No build step and no generator writes it. |
| `README.md` | A few lines for a visitor to the repo: what the page is for and where its source product lives. |
| `robots.txt` | Tells every crawler to stay out (`Disallow: /`) while the page is unlisted. |
| `.nojekyll` | An empty marker that tells GitHub Pages to serve the files as they are, with no Jekyll build. |
| `.gitignore` | Keeps desktop session worktrees and per-machine session-end event shards out of the repo. |
| `AGENTS.md` | Instructions for an agent working here. The block between the session-kit markers is written by the kit installer. |
| `CONTEXT.md` | This index. |
| `.agents/` | The session kit (parallel sessions, one worktree each): its scripts, hooks, policy, task records and handoffs. Written by the kit installer as its public render. Do not edit it by hand, apart from the handoff and task record of your own session. |
| `.intent/retirements/` | The retirement ledger: `LEDGER.md` has one row for every branch, worktree or history rewrite deliberately discarded from this repo, and each `RET-*.md` file is the manifest for one row, with the tag or bundle that still holds the content. Nothing listed there is gone. |

## Working here

- Never edit the primary checkout. Start a session (`python3 .agents/bin/session start <task> --own <path>`), work in
  the worktree it prints, then `session land` and `session finish`. The standard is `.agents/SESSIONS.md`.
- This repo is public. Nothing private goes in it: no client names, no personal paths, no working notes. The public
  repo guard reads every push and refuses one that carries a leak.
- The page states the measured account of the product. Its wording was corrected to that account on 2026-11-23
  (handoff `.agents/handoffs/2026-11-23-claude-site-wording-2026-11-23.md`). A claim the product repo cannot back
  does not go back on the page.
- Page text follows the house writing rule: no em dash, en dash, arrow glyph or ellipsis character, written
  literally or as an HTML character reference.
- A new file gets a row in the table above in the same commit.

## Why tests, evals and telemetry do not apply

The class above is `document-shaped`, as defined in the harness discipline spec
(`Core/frameworks/methodology-library/meta/harness-discipline-spec.md`, section 2.5). One reason per dimension:

| Dimension | State | Reason |
|---|---|---|
| Tests (`tdd`) | partial | There is no code to unit test. The checks that run on every land and push stand in: the kit's portability check, its secret check and the public repo guard's leak check. The repo has no lint of its own for the page's robots tag, links or glyphs. |
| Observability | waivered | A static page has no running process, so there is no action to report to Witness. |
| Distributed tracing | waivered | Nothing here calls another system, so there is no trace to carry. |
| Operational dashboards | waivered | There is no runtime state to show. The page is either served or not. |

No model is called from this repo, so no eval applies either. The panel logic that a model renders lives in the
product repo and is tested and evaluated there.

If a script, a build step or a scheduled job is ever added, this declaration is wrong from that commit on: change the
class, and the tests, Witness events and outcome line that code-shaped repos owe apply from then.
