# Dev Cycle Job

The Dev Cycle Job dialog shows the live timeline of **Fix code to match wiki**. It is opened
from a finding's hover card and can be reopened from the live chip in the workspace top bar.

A job is created only after a code plan is generated and sanitized. If planning fails — for
example, the model returns no actionable edits — the workspace shows a toast instead of a job.

## Dialog layout

- **Title** — `Running development cycle` while active, otherwise `Development cycle <status>`
  (`completed`, `failed`, or `cancelled`).
- **Subtitle** — the branch name and, when applicable, `· dry run`.
- **Close button** — hides the dialog. It does not cancel the job.
- **Step timeline** — one entry per recorded step, plus a `Working…` row for the active stage.
- **Error message** — shown when the job fails.
- **Footer** — an **Open pull request** link when a PR URL was recorded, and
  **Run in background** (while running) or **Close**.

While a job is running, clicking the backdrop does nothing, so an accidental click does not hide
progress. The close button and the background action still work; the job continues and the live
chip remains in the top bar.

The workspace refreshes the job every two seconds while it is running and also receives recent
jobs in the event digest.

## Stages

| Stage | Label in the dialog | What happens |
| --- | --- | --- |
| `planning` | Architect & plan | The plan summary is recorded. A plan was already produced from the finding, wiki block, repository tree, and source context. |
| `branching` | Create branch | The checkout is fetched/reset to the default branch and `wiki2code/<slug>-<timestamp>` is created. |
| `editing` | Apply edits | Full-file writes and allowed deletes are applied inside the clone. |
| `installing` | Install dependencies | Optional install command from the plan. |
| `building` | Build | Optional build command from the plan. |
| `testing` | Test / verify | Optional test command from the plan. |
| `committing` | Commit | All changes are committed as `Wiki2Code Agent`. |
| `pushing` | Push | The branch is pushed to GitHub. |
| `opening-pr` | Open pull request | A pull request is created against the default branch. |
| `merging` | Merge | The pull request is merged unless merging was disabled. |
| `done` | Done | The job completes and records the PR URL. |
| `failed` | Failed | The job stops with an error. |

Each timeline row shows a status dot and the step message. Command output is truncated to keep
the dialog readable. A failed step is styled as failed; successful steps are marked as such.

## Execution details

1. **Clone or reuse the checkout.** If the local code clone is missing, it is cloned. The remote
   URL is scrubbed of credentials before commands run.
2. **Require a clean checkout.** If Git reports uncommitted changes, the job fails with an
   instruction to commit or discard them first.
3. **Branch from the default branch.** The plan's branch name is sanitized to a lowercase slug
   and prefixed with `wiki2code/`, followed by a short timestamp.
4. **Apply edits.** Each edit must resolve inside the repository. Deletes are allowed only for
   known files. Every write must contain the full file content.
5. **Run commands.** Only install/build/test commands supplied by the plan are run. They must
   match the allowlist of package managers and runtimes and cannot contain `;`, `&`, `|`, `>`,
   `<`, backticks, or `$`. Each command has a 20-minute timeout.
6. **Require a change.** If the plan produced no file changes, the job fails.
7. **Dry run stops here.** With `dryRun: true`, changes stay uncommitted in the local checkout and
   the job completes. The desktop UI does not expose a dry-run control.
8. **Commit and push.** The commit author is `Wiki2Code Agent`; the push uses the signed-in
   GitHub token.
9. **Open a pull request.** The PR title is the plan summary, and the body includes the rationale
   and the note that Wiki2Code generated it.
10. **Merge by default.** `merge` defaults to `true`; API callers can set it to `false` to leave
    the PR open. Branch protection and repository rules can still reject the merge.
11. **Refresh.** After a successful merge, the local checkout is reset to the default branch.

Jobs are persisted in `github-svc.json`; the 20 most recent are retained. There is no cancel
action for a running development cycle.

## Failure behavior

A failure:

- marks the job `failed`,
- sets `stage: "failed"`,
- records the error message on the job and in the timeline.

The workspace returns to normal; the live chip disappears. Use the timeline and error to decide
whether to adjust the finding, the wiki, or the local checkout and retry.

## Safety rails

- Dirty checkouts are refused.
- Path traversal, absolute paths, drive letters, and unsafe characters are rejected both during
  plan sanitization and again when writing files.
- Commands are allowlisted and shell operators are forbidden.
- The model must provide full file contents, not partial patches.
- Pull-request creation and merging are separate, visible steps.

## Related

- [Review and Fixes](Review-and-Fixes) — where the job starts and what the finding contains.
- [Architecture](Architecture) — the full development-cycle data flow.
- [Workspace](Workspace) — the live chip and job polling.
