# Wiki2Code

**Write the product in the wiki. Let the code catch up.**

Wiki2Code is a wiki-first desktop IDE. It treats a repository's GitHub wiki as the product
specification: an AI model reads the wiki block by block, pulls in the source files those
blocks describe, and highlights only real contradictions between the documentation and the
implementation. From a highlight you can update the wiki to match the code, or start an
automated GitHub development cycle that changes the code to match the wiki.

The app is an Electron window wrapped around a React UI and a small local service stack. It
runs entirely on your machine, talks to GitHub and your chosen AI provider over the network,
and keeps all state in a local data directory.

## The workflow

1. **Set up once.** The first launch opens a two-step wizard. Connect at least one AI provider
   (the key is validated before it is saved), sign in to GitHub, and connect a repository.
2. **Read the wiki.** The workspace shows the selected repository's wiki in the main pane.
   Repositories live in the left sidebar; the model picker and settings sit in the top right.
3. **Run a review.** `Review this page`, `Review whole wiki`, or the right-click `Review
   selection` action — all blue buttons with a gold ★ — send the wiki, block by block, to the
   selected model with matching source excerpts. The model reports contradictions only — missing
   documentation, style, and typos are ignored. If a model hits a rate limit, the next visible
   model picks up the unfinished batch instead of restarting the review.
4. **Inspect a finding.** Flagged blocks are highlighted inline. Hovering one opens a card that
   explains what the code actually does, how the wiki differs, and which files and lines were
   used.
5. **Fix either side.**
   - **Update wiki to match code** rewrites that one markdown block and commits it to the wiki.
   - **Fix code to match wiki** plans a change, creates a branch, applies edits, runs the
     project's install/build/test commands, commits, pushes, opens a pull request, and merges it.
   - **Dismiss** hides a finding you do not intend to act on.
   - The two fix actions are blue ★ buttons because they call a paid model.
6. **Sync when you want.** The app never polls repositories on its own. Press **Sync** to fetch
   remote commits and refresh both clones; code changes mark affected findings stale. Syncing
   never spends tokens — press **Review this page** or **Review whole wiki** when you want fresh
   results.

## What is in the app

| Area | What it does |
| --- | --- |
| **Setup wizard** | Validates and stores one or more AI provider connections, signs in to GitHub with device flow or a personal access token, and clones a repository plus its wiki. |
| **Workspace** | Multi-repository sidebar, wiki page tabs, review progress, manual sync status, and a live development-cycle chip. |
| **Review** | Batched, block-anchored AI review of the whole wiki, one page, or selected text. Findings survive failed batches; cancellation keeps existing highlights. Rate-limited batches continue on the next visible model. |
| **Hover details** | Severity, title, explanation, code references, staleness notice, and the three actions for each finding. |
| **Wiki fixes** | One-block rewrite that preserves the block's markdown shape, committed with `docs: align "…" with the implementation`. |
| **Code fixes** | Guarded development cycle with a visible step timeline and pull-request link. |
| **Manual sync** | No repositories are polled in the background. **Sync** fetches new commits, refreshes clones, and marks affected findings stale. AI work only starts from a blue ★ button. |
| **Model controls** | Provider-grouped model dropdown, a `Free` tag where applicable, full-name tooltips, and a settings dialog for choosing which models appear. Visibility is stored server-side. |
| **Accessibility** | Keyboard-operable model listbox and dialogs, focus return, visible focus rings, reduced-motion support, and accessible contrast. |

## Architecture at a glance

```
┌──────────────────────────────────────────────┐
│ Electron desktop window                      │
│  React UI (Vite build)                       │
└───────────────┬──────────────────────────────┘
                │ HTTP + SSE  /api/*
┌───────────────▼──────────────────────────────┐
│ gateway :3000                                │
│  REST API, event stream, serves the built UI │
└───┬───────────┬───────────┬───────────┬──────┘
    │ TCP       │ TCP       │ TCP       │ TCP
┌───▼─────┐ ┌───▼─────┐ ┌───▼──────┐ ┌──▼──────┐
│github   │ │ai       │ │review    │ │sync     │
│-svc     │ │-svc     │ │-svc      │ │-svc     │
│:4001    │ │:4002    │ │:4003     │ │:4004    │
└─────────┘ └─────────┘ └──────────┘ └─────────┘
```

- **github-svc** owns GitHub auth, repository clones, wiki reads and writes, code search, and
  the development cycle.
- **ai-svc** owns provider validation, chat adapters, the review engine, wiki rewrites, and
  code plans.
- **review-svc** owns highlight, review-job, and version persistence.
- **sync-svc** owns manual sync state and staleness detection.
- **gateway** aggregates the services for the UI and streams a digest over
  `/api/events?repoId=…`.

See [Architecture](Architecture) for the full breakdown.

## Data and safety

- Provider keys and the GitHub token are encrypted at rest with AES-256-GCM. The encryption key
  is written with owner-only permissions next to the data.
- All services bind to `127.0.0.1`. The gateway only accepts browser origins on `localhost` or
  `127.0.0.1`.
- The automated code fix refuses to run on a dirty checkout.
- Planned edits cannot escape the repository, and every edited file must use a plain relative
  path.
- Build and test commands must match a package-manager/test-runner allowlist and cannot contain
  shell operators.
- The reviewer may only cite files that exist in the repository tree.
- Pull-request creation and merging are explicit steps in the job timeline; the API can run a
  plan as a dry run without committing.

## Current limits

- A GitHub wiki cannot be cloned until its first page exists. Wiki2Code detects this, shows a
  **Create first page** link and a **Sync** button, and starts working normally once the page
  exists.
- Reviews are capped per run (batch size, block count, and code-context budget). Re-run the
  review after large wiki edits.
- The wiki clone and the code clone are shallow/local copies. Use **Sync** to pick up changes;
  nothing refreshes them in the background.
- The development cycle merges through the GitHub API as the signed-in user, so branch
  protection and repository permissions still apply.
- JSON stores are single-writer by design: each service owns exactly one state file.

## Documentation

- [Getting Started](Getting-Started) — install, run, configure, and troubleshoot.
- [Architecture](Architecture) — services, data flow, API surface, and safety rails.
- [Setup Wizard](Setup-Wizard) — first-run provider, GitHub, and repository setup.
- [Workspace](Workspace) — the main application window.
- [Review and Fixes](Review-and-Fixes) — review behavior, findings, and both fix paths.
- [Connect Repository](Connect-Repository) — the repository picker dialog.
- [Model Settings](Model-Settings) — the model dropdown, visibility controls, and provider connections.
- [Dev Cycle Job](Dev-Cycle-Job) — the code-fix timeline dialog.
