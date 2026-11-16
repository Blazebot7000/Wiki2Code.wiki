# Connect Repository

The **Connect Repository** dialog adds another GitHub repository to the workspace without
resetting setup. Open it with the **+** button in the workspace's **Repositories** sidebar.

## Layout

- Title and description: "Clones the code and its wiki. Wikis are enabled automatically when
  missing."
- A repository filter field, auto-focused when the dialog opens.
- An inline error area.
- A scrollable list of repositories visible to the signed-in GitHub account.
- A close button in the header.

The dialog closes when a repository connects successfully, when the close button is pressed, or
when the backdrop is clicked. It does not define its own Escape shortcut; use the close button
or the backdrop to dismiss it.

## Loading the list

Opening the dialog calls `GET /api/github/repos`. While the request is in flight the list shows
**Loading repositories…**. If the request fails, the error appears above the list. An empty
result shows **No repositories found.**

Each row displays:

- `owner/name`,
- `Public` or `Private`,
- `wiki enabled` when the repository already has a wiki,
- `wiki will be enabled` otherwise.

## Filtering

Typing in the search field filters by a case-insensitive substring of the full repository name.
The list updates immediately; clearing the field restores the full list.

## Connecting

**Connect** calls `POST /api/repos` with the repository owner and name. While that row is working,
its button reads **Cloning…** and is disabled.

On success the dialog:

1. passes the connected repository back to the workspace,
2. closes,
3. refreshes the repository list,
4. makes the new repository active.

The gateway also records it as the active repository. It does not start syncing; press **Sync**
when you want to poll for remote changes.

On failure the dialog stays open and shows the error above the list. Common causes are a missing
GitHub token, insufficient repository access, or a failed clone.

### What connecting does

- Fetches the repository metadata and default branch.
- Tries to enable the wiki when it is disabled. This needs admin rights; a failure is tolerated
  because read-only repositories can still have a usable wiki.
- Clones the code into `repos/<owner>__<name>/code`.
- Clones the wiki into `repos/<owner>__<name>/wiki`.
- Leaves syncing manual: nothing polls the repository until you press **Sync**.

Reconnecting a repository that is already connected refreshes the existing record and clones
rather than creating a duplicate. The dialog itself does not mark already-connected repositories;
the wizard does.

### Empty wikis

If the wiki has no pages, GitHub refuses the wiki clone. The repository still connects with
`wikiReady: false` and an explanatory error. Back in the workspace, a banner offers **Create
first page**, which opens `<repository>/wiki/_new` on GitHub. After the page exists, press
**Sync** to retry the clone and load the wiki.

## Errors

Errors are shown inline as `status status--bad` text and the dialog remains usable. Nothing is
removed from the workspace when a connection attempt fails.

## Related

- [Workspace](Workspace) — repository sidebar and wiki-pending banner.
- [Setup Wizard](Setup-Wizard) — the same connection process during first-run setup.
- [Architecture](Architecture) — repository state and clone layout.
