# Architecture

Wiki2Code is an Nx monorepo. A React UI runs inside Electron and talks HTTP to a local gateway.
The gateway fans out to four NestJS microservices over TCP. Every service owns its own JSON
state file and its own area of responsibility.

## Projects

```
apps/
  desktop/      Electron main process and preload
  web/          React UI built with Vite
  gateway/      HTTP API, SSE stream, serves the built UI in desktop mode
  github-svc/   GitHub auth, clones, wiki, code search, development cycle
  ai-svc/       provider validation, chat adapters, review engine, rewrites, plans
  review-svc/   highlight and review-job persistence
  sync-svc/     manual sync, staleness detection
libs/
  contracts/    shared domain types, service patterns, default ports
  markdown/     block parser shared by services and UI
  server/       data dir, JSON store, secret store, git helpers, GitHub client
```

## Services and ports

| Service | Port | Responsibilities |
| --- | --- | --- |
| gateway | `3000` HTTP | REST under `/api`, SSE at `/api/events`, static UI, local-origin CORS, setup state. |
| github-svc | `4001` TCP | Device flow and PAT auth, remote repo listing, clones, sync and poll, wiki reads/writes, code tree/search/read, development-cycle execution. |
| ai-svc | `4002` TCP | Provider validation and model discovery, chat calls, review jobs, wiki rewrites, code plans, model selection and visibility. |
| review-svc | `4003` TCP | Highlights, review jobs, per-repository version counter, staleness. |
| sync-svc | `4004` TCP | Per-repository sync state and staleness marking; only runs when asked. |

All listeners bind to `127.0.0.1`. The gateway accepts browser origins only on `localhost` or
`127.0.0.1`, so a random website cannot drive the signed-in GitHub account.

## Runtime flow

```
React UI ──HTTP/SSE──► gateway ──TCP──► github-svc
                         │                ai-svc
                         │                review-svc
                         └──────────────── sync-svc
```

- The UI calls REST endpoints for setup, repositories, wiki pages, models, reviews, highlights,
  and development jobs.
- The gateway forwards each request to the owning service with `sendTo(...)` and returns the
  result. Errors are translated into HTTP responses by the gateway's exception filter.
- `GET /api/events?repoId=…` emits a digest every 2.5 seconds. The digest contains the latest
  review job, the highlight version and counts, sync state, and up to five development jobs.
  The UI reloads highlights when the version changes.
- While a review or development job is running, the UI also polls that job every 2 seconds.

## State ownership

Each service is the single writer of its own file under the data directory:

| File | Owner | Contents |
| --- | --- | --- |
| `gateway.json` | gateway | `completed` setup flag and active repository. |
| `ai-svc.json` | ai-svc | Provider connections, selected model/provider, hidden model keys, review jobs. |
| `github-svc.json` | github-svc | Connected repositories and the 20 most recent development jobs. |
| `review-svc.json` | review-svc | Highlights, the 50 most recent review jobs, and a version counter. |
| `sync-svc.json` | sync-svc | Sync state per repository: last checked time, last seen SHAs, errors. |
| `secrets/*.enc` | ai-svc / github-svc | AES-256-GCM encrypted provider keys and GitHub token. |

`repos/<owner>__<name>/code` and `repos/<owner>__<name>/wiki` hold the local clones. Repository
ids are sanitized from `owner__name`.

## Review pipeline

A review starts only from **Review this page**, **Review whole wiki**, the right-click **Review
selection** action (all blue with a gold ★), or an explicit `POST /api/repos/:repoId/reviews`
call. Connecting a repository, starting the app, and pressing **Sync** never start one.

1. `POST /api/repos/:repoId/reviews` reaches ai-svc with a model, provider, and scope (`whole`,
   `page`, or `selection`). Page and selection scopes require `pageSlug`; selection reviews also
   carry the selected text and/or block IDs. If no model is supplied, the saved selection is
   used.
2. ai-svc creates a `ReviewJob` in review-svc and returns immediately. The work continues in the
   background.
3. `parseBlocks` splits the pages in scope into headings, paragraphs, code fences, lists, quotes,
   and tables. Horizontal rules and empty blocks are skipped. A selection review keeps only the
   blocks the selection touches.
4. Blocks are chunked by character budget (4200) and batches of at most five blocks.
5. For each batch, ai-svc searches the repository for terms from the block text, reads up to six
   matching files (first 220 lines, 18,000-character budget), and asks the selected model for
   findings as JSON. A rate-limit failure retries the same batch on the next model in the chain.
6. A finding is accepted only when it targets a block in the batch, has an explanation, and
   cites files that exist in the repository tree. At most five references are kept.
7. If every batch for a page succeeds, the page's open and stale highlights are replaced with
   the new findings. Resolved and dismissed highlights are preserved. Selection reviews replace
   only highlights on the reviewed blocks. If a batch failed, the previous highlights for that
   page are kept.
8. The job finishes as `completed`, `failed`, or `cancelled`. A partial failure reports how many
   batches failed. Cancelling before the write phase keeps existing highlights.

The model is explicitly instructed to report contradictions only — not missing documentation,
style, typos, or speculation.

## Rate-limit fallback

ai-svc builds an ordered chain: the requested model and provider first, then visible models from
other connections, then the remaining visible models from the same connection. When a batch
fails with a 429 or a quota/overload-style message, the engine advances to the next model and
retries that same batch, so completed work is not repeated. A successful fallback is persisted as
the selected model. Other errors do not trigger a fallback; if the chain is exhausted, the batch
is recorded as failed and the page keeps its previous highlights.

## Manual sync

There are no watcher timers and no restore-on-boot. A repository is never polled until the user
presses **Sync**, which calls `POST /api/repos/:repoId/sync-now` once. The older watch routes only
record an enabled/interval value in sync state; they do not schedule work.

For each tick, github-svc:

- retries missing code or wiki clones,
- compares remote SHAs with the stored SHAs,
- fetches and resets the local clone when they differ,
- returns whether code and/or wiki changed and which code paths changed.

Then sync-svc:

- marks open highlights stale when one of their code references matches a changed path,
- stores the new SHAs and check time, or the error if the tick fails,
- clears pending-review flags.

A sync never calls ai-svc and never starts a review. A code change with no path diff refreshes
the clone without marking anything stale. New findings appear only when the user presses
**Review this page** or **Review whole wiki**.

## Development cycle

`POST /api/highlights/:id/fix-code`:

1. ai-svc loads the highlight, wiki block, repository tree, and source context, then asks the
   model for a `DevPlan` (summary, branch name, commit message, full-file edits, commands,
   rationale).
2. The plan is sanitized: unsafe or absolute paths are dropped, unknown deletes are dropped,
   empty edits are dropped, and commands must match the allowlist with no shell operators.
3. github-svc executes the plan: check the checkout is clean, fetch the default branch, create
   `wiki2code/<slug>-<timestamp>`, apply edits, run install/build/test when provided, commit as
   `Wiki2Code Agent`, push, open a pull request, and merge it unless `merge` is `false`.
4. A dry run stops after edits and commands, leaving changes in the local checkout without
   committing. The job timeline records every stage.

Pull-request creation and merging use the signed-in user's GitHub client, so repository
permissions and branch protection still apply. The API accepts `dryRun` and `merge`; the
desktop UI uses the defaults (`dryRun: false`, `merge: true`).

## API surface

All routes are under `/api`.

| Group | Representative routes |
| --- | --- |
| Setup | `GET /setup`, `POST /setup/complete`, `POST /setup/reset` |
| Providers and models | `GET /providers`, `POST /providers/validate`, `POST /providers`, `DELETE /providers/:id`, `POST /providers/select`, `GET /models`, `PUT /models/visibility` |
| GitHub auth | `POST /github/device/start`, `POST /github/device/poll`, `POST /github/pat`, `GET /github/account`, `POST /github/logout`, `GET /github/repos` |
| Repositories | `GET /repos`, `POST /repos`, `GET /repos/:id`, `DELETE /repos/:id`, `POST /repos/:id/activate`, `POST /repos/:id/sync`, `GET /repos/:id/sync-state`, `POST /repos/:id/sync-now`, `POST /repos/:id/watch`, `DELETE /repos/:id/watch` |
| Wiki | `GET /repos/:id/wiki`, `GET /repos/:id/wiki/page?slug=…`, `PUT /repos/:id/wiki/page` |
| Code | `GET /repos/:id/code/tree`, `GET /repos/:id/code/file?path=…`, `GET /repos/:id/code/search?q=…` |
| Review | `POST /repos/:id/reviews`, `GET /reviews/:jobId`, `POST /reviews/:jobId/cancel`, `GET /repos/:id/reviews` |
| Highlights | `GET /repos/:id/highlights?pageSlug=…`, `GET /highlights/:id`, `PATCH /highlights/:id`, `POST /highlights/:id/fix-wiki`, `POST /highlights/:id/plan-code`, `POST /highlights/:id/fix-code` |
| Development jobs | `GET /dev-jobs/:jobId`, `GET /repos/:id/dev-jobs` |
| Events | `GET /events?repoId=…` (SSE) |

`POST`/`DELETE /repos/:id/watch` update stored sync state only. They do not create timers, and the
desktop app no longer calls them when connecting a repository.

## Cost-gated AI actions

Anything that calls a model is a blue button with a gold ★ and the tooltip `Runs AI and may incur
provider costs`: **Review this page**, **Review whole wiki**, **Review selection**, **Update wiki
to match code**, and **Fix code to match wiki**. Manual **Sync**, navigation, settings, and
**Dismiss** never call a model.

## Safety rails

- Secrets are encrypted at rest; the key file is owner-only.
- All services listen on loopback only.
- The automated development cycle refuses a dirty checkout.
- Planned edits are rejected if they contain `..`, start with `/`, use a drive letter, contain
  empty path segments, or fail the character allowlist; the executor also verifies the resolved
  path stays inside the clone.
- Build/test commands are restricted to an allowlist of package managers and runtimes and may
  not contain shell operators.
- The reviewer can only cite paths present in the repository tree.
- Code-fix plans may only delete files that already exist and may only write full file contents.
- Pull-request creation and merging are separate, visible timeline steps.
