# Workspace

The workspace is the main application window after setup. It keeps the repository list on the
left, the selected wiki in the centre, and review/sync/model controls above it.

```
┌──────────────┬────────────────────────────────────────────────────────┐
│ Repositories │ repository · page title        Sync · Settings · Model │
│              │                                Review page · whole wiki │
│  owner/name  ├────────────────────────────────────────────────────────┤
│  owner/name  │ review progress / result strip                         │
│              ├────────────────────────────────────────────────────────┤
│         +    │ wiki warning banner, when needed                       │
│              ├────────────────────────────────────────────────────────┤
│              │ page tabs                                              │
│              ├────────────────────────────────────────────────────────┤
│  Reset setup │ wiki page with inline findings                         │
│              ├────────────────────────────────────────────────────────┤
│              │ findings · stale · selected model                      │
└──────────────┴────────────────────────────────────────────────────────┘
```

On launch, the workspace receives the current `SetupState`, loads models from `GET /api/models`,
and activates the saved repository (`activeRepoId`), falling back to the first connected
repository.

## Left sidebar

- **Repositories** header with a **+** button that opens [Connect Repository](Connect-Repository).
- One tab per connected repository showing owner, name, and either the page count or
  `wiki pending`.
- Clicking a tab makes that repository active. The app records the choice with
  `POST /api/repos/:repoId/activate`, then loads its wiki pages and manual-sync state.
- The **×** button disconnects the repository after a confirmation. Disconnecting clears its
  sync state, deletes both local clones, and clears its findings. If it was active, the first
  remaining repository becomes active.
- **Reset setup** asks for confirmation, then signs out, removes providers, repositories,
  clones, and findings, and returns to the [Setup Wizard](Setup-Wizard).
- With no repositories, the sidebar explains how to add one.

## Top bar

From left to right:

- **Repository and page title** — the active repository's `owner/name` and the current page title.
- **Live development chip** — appears while a code-fix job is running, shows the current stage,
  and reopens the [Dev Cycle Job](Dev-Cycle-Job) dialog.
- **Sync badge** — shows when you last pressed **Sync**, or **Not synced yet** before the first
  manual sync. Its tooltip reads `Last manual sync`.
- **Sync** — the only way syncing starts. It polls GitHub once, refreshes both local clones,
  reloads the page list and highlights, and shows a confirmation toast. Use it after creating the
  first wiki page or pushing changes outside the app. Nothing polls repositories on a timer, and
  syncing never starts an AI review.
- **Settings** — opens the [Model Settings](Model-Settings) dialog, where you can hide models and
  connect or remove AI providers. It is a separate button from the model dropdown.
- **Model dropdown** — grouped picker for the model used by reviews, wiki rewrites, and code
  plans. It is disabled while a review is running. Long labels are truncated in the layout, so
  hovering the trigger or an option shows the full model name in a tooltip.
- **Review this page** — starts a review of only the open page. It is an AI action, so it is a
  blue button with a gold ★ and the tooltip `Runs AI on this page only and may incur provider
  costs`. It is disabled when there is no open page or a review is already queued/running.
- **Review whole wiki** — starts a full review of every page in the active repository. It is a
  blue ★ button with the tooltip `Runs AI and may incur provider costs`, and is disabled when
  there is no active repository or a review is already queued/running.

Every action that calls a model costs money. In the workspace these are **Review this page**,
**Review whole wiki**, **Review selection** (right-click menu), **Update wiki to match code**, and
**Fix code to match wiki**; all are blue with a gold ★. Navigation, Settings, and manual **Sync**
stay ordinary buttons.

## Review strip

While a review is queued or running, a strip below the top bar shows:

- a spinner and the current stage,
- a progress bar based on `progress / total`,
- the numeric progress,
- the model currently doing the work when a fallback is active, shown as `now <model>`; its
  tooltip lists the whole chain, for example `model-a → model-b`,
- **Cancel**, which requests cancellation. Existing highlights are kept.

If a model hits a rate limit, the stage reads `Rate limit reached — continuing with <model>` and
the review continues with the next model from the same unfinished batch. The completed summary
also states how many rate limits were hit, for example `Hit 1 rate limit and continued with
model-b.`

When the job ends, the strip shows either the number of findings, a failure message, or a
cancellation notice, plus **Dismiss** to clear the strip.

The workspace refreshes job progress over the event stream and by polling the job every two
seconds while it is active.

## Wiki availability banner

If the active repository is connected but its wiki is not available locally, a warning banner
explains the problem and offers **Create first page**, which opens
`<repository>/wiki/_new` on GitHub. This normally means the wiki is empty: GitHub cannot clone a
wiki until its first page exists. After creating it, press **Sync**.

## Page tabs and content

- One tab per wiki page, in the order returned by the wiki index. Clicking a tab loads that page
  and its highlights.
- The page view shows the title and its wiki path, then the markdown split into blocks.
- Blocks with findings get a severity style and a small label: **Note**, **Warning**, or
  **Mismatch**. Stale findings get an additional style.
- Hovering a flagged block opens the [Review and Fixes](Review-and-Fixes) details card.
- Select wiki text and right-click it to open a small menu with **Review selection**. That starts
  a selection-scoped review of only the blocks the selection touches, using the same blue ★ AI
  style. The browser and desktop builds both use this menu; the desktop window suppresses
  Electron's native text menu for that click. Dismiss the menu with Escape or a click elsewhere.
- Loading a page shows a **Loading page…** indicator. Failures clear the page and show a toast.

### Empty wiki

When the active repository has no pages, the content area shows **No wiki pages yet**, an
explanation, **Create first wiki page**, and **Sync now**. This is the normal state until the
first page is created on GitHub.

## Status bar

The footer reports:

- the number of open findings on the current page (open plus stale),
- how many of those are stale,
- the selected model id.

## Cross-cutting behavior

### Event stream

The workspace opens `GET /api/events?repoId=<active>` as a server-sent-event stream. Each digest
can carry:

- the latest review job,
- the highlight version and open/total counts,
- manual-sync state,
- recent development jobs.

A changed highlight version triggers a reload of the current page and highlights. The stream is
reopened when the active repository changes.

### Manual sync

Sync only runs when you press the button. There is no background timer, no sync when a
repository is connected, and no sync when the app starts. Each press makes one poll request,
refreshes both clones, and updates the badge. If code changed, open findings that reference those
files become stale. Syncing does not start an AI review; press **Review this page** or **Review
whole wiki** when you want fresh results.

### Toasts

Success and error messages appear as a status toast and disappear after six seconds. Typical
messages include `Repository synced from GitHub.`, `Reviewing this page. Highlights will appear
when it finishes.`, `Reviewing the whole wiki. Highlights will appear as pages are checked.`,
`Reviewing the selected text. Findings will appear on its blocks.`, `Wiki updated in commit
1a2b3c4.`, and provider or GitHub errors.

### Keyboard and accessibility

- Repository tabs, page tabs, and top-bar actions are real buttons.
- The model picker is a keyboard-operable listbox: arrows, Home/End, Enter/Space, Escape,
  Tab-to-close, and typeahead. Focus returns to the trigger after choosing or closing.
- Model Settings traps focus, closes on Escape or backdrop click, and restores focus to the
  control that opened it.
- Focus rings are visible, and the layout honours reduced-motion preferences.
- The repository disconnect control is reachable and visible with the keyboard.
