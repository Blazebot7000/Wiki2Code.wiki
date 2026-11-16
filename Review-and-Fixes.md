# Review and Fixes

A review compares the repository wiki with the actual source code and records concrete
contradictions as highlights anchored to wiki blocks. Each finding can be resolved in one of
three ways: update the wiki, change the code, or dismiss it.

## Starting a review

Choose **Review wiki** in the [Workspace](Workspace) top bar. It is the blue button with a gold ★
and the tooltip `Runs AI and may incur provider costs`, because it calls a paid model. Reviews
start only from an explicit action: connecting a repository, pressing **Sync**, and starting the
app never start one. The selected model is sent with the request; if neither the UI nor the
caller supplies one, the saved model selection is used.

The request fails when no AI provider is connected or the repository has no wiki pages. The
workspace also disables **Review wiki** while a review is queued or running. The review API
accepts `incremental` and `changedPaths` to narrow a run, but the desktop UI always requests a
full review.

The review runs in the background. The top strip shows the current stage, progress, and a
**Cancel** button, and the workspace polls for updates every two seconds in addition to the
event stream.

Job statuses are `queued`, `running`, `completed`, `failed`, and `cancelled`.

## How the review works

1. **Load every wiki page.** The whole wiki is reviewed, not only the open page.
2. **Split into blocks.** The markdown parser produces headings, paragraphs, code fences, lists,
   quotes, and tables. Horizontal rules and empty blocks are skipped.
3. **Batch.** Blocks are grouped by a 4,200-character budget, then split into batches of at most
   five blocks. The job total is the number of batches.
4. **Collect context.** For each batch, wiki terms seed a code search. Up to six matching files
   are included, limited to the first 220 lines per file and an 18,000-character budget.
5. **Ask the model.** The model receives the page, the block IDs and line ranges, and the code
   excerpts. It must return JSON findings. The system prompt restricts findings to actual
   contradictions and forbids reporting missing documentation, style, typos, or speculation.
6. **Validate findings.** A finding is kept only when its block ID belongs to the batch and it
   has an explanation. Code references are filtered to paths that exist in the repository tree;
   at most five are retained.
7. **Store results per page.** When all batches for a page succeed, that page's existing open and
   stale highlights are replaced by the new findings. Resolved and dismissed highlights are kept.
   If any batch for a page failed, that page's previous highlights are left untouched.
8. **Finish.** A partial failure marks the job failed and reports how many batches failed, but
   successful pages have already been updated. Cancelling before the write phase keeps the
   previous highlights.

The review intentionally has a per-run budget so token use is predictable. Re-run it after large
wiki edits.

## Findings

Each `Highlight` records:

| Field | Meaning |
| --- | --- |
| `pageSlug`, `pageTitle` | Page the block belongs to. |
| `blockId`, `lineStart`, `lineEnd`, `quote` | Exact wiki block and its location. |
| `severity` | `info`, `warning`, or `error`; displayed as **Note**, **Warning**, or **Mismatch**. |
| `status` | `open`, `resolved`, `dismissed`, or `stale`. |
| `title`, `explanation` | Short summary and what the code actually does versus the docs. |
| `codeRefs` | Files and optional line ranges/notes that support the finding. |
| `wikiSuggestion` | Draft replacement markdown for the block. |
| `codePlan` | Short plan for changing the code to match the docs. |
| `model`, `commitSha` | Producing model and wiki commit at review time. |

The page view shows only `open` and `stale` findings. Blocks are flagged inline with their
severity label. The page maps findings by block, so a block shows one details card at a time.

## Hover details card

Hovering a flagged block opens a floating card. It stays open while the pointer is over the
block or the card, and closes after a short delay when the pointer leaves, when the page
scrolls, or with the close button. The card contains:

- the severity pill and finding title,
- the explanation of the mismatch,
- the supporting code references as `path`, `path:line`, or `path:start-end`, with optional
  notes,
- a staleness notice when the finding is stale,
- the actions below.

## Actions

Both fix actions call a model, so each is a blue button with a gold ★ and the tooltip `Runs AI
and may incur provider costs`. **Dismiss** does not call AI.

### Update wiki to match code

This rewrites the single highlighted markdown block so it describes the implementation.

- The model receives the current block, the reviewer's explanation and draft suggestion, and
  matching source excerpts.
- It must preserve the block's markdown shape: heading level, list markers, fence language, and
  table columns.
- Only that block's lines are replaced in the page. The full page is committed to the wiki with
  a message such as `docs: align "<page title>" with the implementation`.
- The finding is marked `resolved` with the updated block stored as its suggestion.
- The workspace reloads the page and shows `Wiki updated in commit <short sha>.`
- If the block no longer exists, the operation fails with an instruction to re-run the review.
- If the rewrite produces identical markdown, no new wiki commit is created; the current commit
  is returned.

### Fix code to match wiki

This turns the finding into an automated GitHub development cycle:

1. A plan is generated from the highlighted block, the reviewer's explanation, the repository
   tree, and relevant source files. The model must return full new file contents and plain
   install/build/test commands.
2. The plan is sanitized before execution:
   - paths must be relative, cannot contain `..`, cannot start with `/` or a drive letter, and
     must use safe characters,
   - deletes are only allowed for files that already exist,
   - edits without content are dropped,
   - commands must match the package-manager/test-runner allowlist and cannot contain shell
     operators.
3. The [Dev Cycle Job](Dev-Cycle-Job) dialog opens and tracks the run.

The desktop UI uses the default execution options: no dry run, and merge the pull request after
it is opened. API callers can pass `dryRun` and `merge` to
`POST /api/highlights/:id/fix-code`.

The plan step is also available on its own as `POST /api/highlights/:id/plan-code`.

### Dismiss

**Dismiss** marks the finding `dismissed`, removes it from the page, and keeps it in storage.
Later reviews preserve resolved and dismissed records; if the same block is still wrong, a new
open finding can be created alongside them.

## Staleness and manual sync

`sync-svc` does not run timers. It only responds when you press **Sync**. For that one tick,
github-svc:

- retries missing code or wiki clones,
- compares remote SHAs with the stored SHAs,
- fetches and resets a local clone when its remote changed,
- returns whether code and/or wiki changed and which code paths changed.

Then sync-svc:

- marks every `open` finding whose `codeRefs` match a changed path as `stale`; the card explains
  that the code changed since the finding was recorded,
- records the new SHAs and the check time in sync state,
- clears any pending-review flags.

Sync never starts a review, so a change does not spend tokens on its own. New results appear only
after you press **Review wiki**. Wiki changes are visible immediately after a sync; existing
findings are replaced the next time a review runs for that page.

The review API still accepts `incremental` and `changedPaths` for callers that want a narrower
run; the desktop UI does not use them.

## Limitations

- Reviews are capped per run; very large wikis may need more than one run after substantial edits.
- Only the current page's findings are visible at once, but a review covers every page.
- A finding is tied to a block ID that includes its starting line and a hash of its text. Editing
  that block can make the old finding no longer line up; re-run the review.
- Fixing code requires a clean local checkout. Commit or discard local changes first.
