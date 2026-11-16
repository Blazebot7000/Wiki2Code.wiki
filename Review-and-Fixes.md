# Review and Fixes

A review compares the repository wiki with the actual source code and records concrete
contradictions as highlights anchored to wiki blocks. Each finding can be resolved in one of
three ways: update the wiki, change the code, or dismiss it.

## Starting a review

Reviews have three scopes:

| Action | Scope | What is checked |
| --- | --- | --- |
| **Review this page** | `page` | Only the open wiki page, identified by its slug. |
| **Review whole wiki** | `whole` | Every page in the wiki. |
| **Review selection** | `selection` | Only the right-clicked wiki text, anchored to the blocks it touches. |

The two top-bar buttons and the right-click action are AI actions, so they are blue with a gold ★.
**Review this page** uses the tooltip `Runs AI on this page only and may incur provider costs`;
the whole-wiki and selection actions use `Runs AI and may incur provider costs`. Reviews start
only from an explicit action: connecting a repository, pressing **Sync**, and starting the app
never start one. The selected model and provider are sent with the request; if neither the UI nor
the caller supplies them, the saved selection is used.

**Review this page** requires an open page and is disabled otherwise. Both top-bar buttons are
disabled while a review is queued or running. To review part of a page, select wiki text and
right-click it, then choose **Review selection**; the selection is anchored to the `.md-block`
elements it intersects. If the page changed underneath the selection, the server falls back to
matching the normalized selected text against block text.

`POST /api/repos/:repoId/reviews` accepts `scope` (`whole`, `page`, `selection`), `pageSlug`,
`selection`, and `blockIds`. Page and selection scopes require `pageSlug`; an unknown scope or a
missing slug is rejected with `400`. A selection review requires selected text or at least one
block ID. A whole-wiki run fails when the repository has no wiki pages. The API also accepts
`incremental` and `changedPaths` to narrow a run, but the desktop UI does not use them.

The review runs in the background. The top strip shows the current stage, progress, and a
**Cancel** button, and the workspace polls for updates every two seconds in addition to the
event stream.

Job statuses are `queued`, `running`, `completed`, `failed`, and `cancelled`.

## How the review works

1. **Load the pages in scope.** A whole-wiki review loads every page. A page review loads only
   that page. A selection review loads the page and keeps only the blocks touched by the
   selection.
2. **Split into blocks.** The markdown parser produces headings, paragraphs, code fences, lists,
   quotes, and tables. Horizontal rules and empty blocks are skipped.
3. **Batch.** Blocks are grouped by a 4,200-character budget, then split into batches of at most
   five blocks. The job total is the number of batches.
4. **Collect context.** For each batch, wiki terms seed a code search. Up to six matching files
   are included, limited to the first 220 lines per file and an 18,000-character budget.
5. **Ask the model.** The model receives the page, the block IDs and line ranges, and the code
   excerpts. It must return JSON findings. The system prompt restricts findings to actual
   contradictions and forbids reporting missing documentation, style, typos, or speculation. A
   selection review also receives the selected passage and is told to ignore the rest.
6. **Validate findings.** A finding is kept only when its block ID belongs to the batch and it
   has an explanation. Code references are filtered to paths that exist in the repository tree;
   at most five are retained.
7. **Store results per page.** When all batches for a page succeed, that page's existing open and
   stale highlights are replaced by the new findings. Resolved and dismissed highlights are kept.
   A selection review replaces highlights only on the reviewed blocks, so findings elsewhere on
   the page stay in place. If any batch for a page failed, that page's previous highlights are
   left untouched.
8. **Finish.** A partial failure marks the job failed and reports how many batches failed, but
   successful pages have already been updated. Cancelling before the write phase keeps the
   previous highlights.

The review intentionally has a per-run budget so token use is predictable. Re-run it after large
wiki edits.

## Rate limits and model fallback

A review does not stop when one model runs out of quota. If a batch fails with a
rate-limit-class error — HTTP 429, or a message mentioning rate limit, quota, resource
exhaustion, overload, or capacity — the engine moves to the next model and retries **the same
batch**. Finished batches stay finished, so the review continues exactly where the previous
model stopped instead of starting over.

The fallback chain is ordered:

1. the model and provider requested for the run,
2. visible models from other provider connections,
3. the remaining visible models from the same connection.

A successful fallback is saved as the selected model, so later reviews, wiki rewrites, and code
plans start with the model that still has quota. Only rate-limit-style errors switch models;
other failures (invalid key, malformed response, network error) fail that batch as before. If
every model in the chain is rate-limited, the batch counts as failed and that page's previous
highlights are kept.

The strip reports the handoff: the stage reads `Rate limit reached — continuing with <model>`,
and once a fallback is active the strip shows `now <model>` with the full chain in its tooltip.
The completed summary states how many rate limits were hit.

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
after you press **Review whole wiki** or **Review this page**. Wiki changes are visible
immediately after a sync; existing findings are replaced the next time a review runs for that
page.

The review API still accepts `incremental` and `changedPaths` for callers that want a narrower
run; the desktop UI does not use them.

## Limitations

- Reviews are capped per run; very large wikis may need more than one run after substantial edits.
- Only the current page's findings are visible at once; choose **Review this page** or **Review
  whole wiki** to control how much is checked.
- A selection review checks only the blocks the selection touches. Findings on other blocks of
  the same page are left untouched.
- A finding is tied to a block ID that includes its starting line and a hash of its text. Editing
  that block can make the old finding no longer line up; re-run the review.
- Fixing code requires a clean local checkout. Commit or discard local changes first.
