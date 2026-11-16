# Getting Started

This guide takes you from a fresh clone to a running Wiki2Code workspace.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| **Node.js 22+** | The repo uses npm workspaces and Nx. `npm` 11 is declared as the package manager. |
| **Git** | Must be on `PATH`. Wiki2Code uses the system Git for clones, fetches, commits, and pushes. |
| **GitHub account** | Needs access to the repository you open. Creating commits and pull requests uses the signed-in account. |
| **AI provider** | One of OpenAI, Anthropic, Google Gemini, OpenRouter, OpenCode Zen, or a running local Ollama instance. |

## Install and launch

```bash
git clone https://github.com/Blazebot7000/Wiki2Code.git
cd Wiki2Code
npm install
npm start
```

`npm start` builds the web UI and all five services, then launches Electron. The Electron main
process:

1. starts `github-svc`, `ai-svc`, `review-svc`, `sync-svc`, and the gateway,
2. waits for `http://127.0.0.1:3000/api/setup` to answer,
3. opens the window against the gateway, which also serves the compiled UI.

> Some managed environments configure npm to skip install scripts. If Electron was not
> downloaded by `postinstall`, `npm start` runs `tools/ensure-electron.mjs` first. You can also
> run `node tools/ensure-electron.mjs` manually.

## First run

The app calls `GET /api/setup`. If setup is not complete it opens the **Setup Wizard**:
connect at least one AI provider, sign in to GitHub, connect a repository, then choose
**Enter workspace**. On later launches the workspace opens directly.

For the full screen-by-screen behavior, see [Setup Wizard](Setup-Wizard).

### AI providers

- Select a provider card, paste its API key, and choose **Validate & connect**. Wiki2Code asks
  the provider for its model list before saving anything; a rejected key is never stored.
- The base URL and label fields are optional. Use a label when you connect the same provider
  more than once.
- **Ollama (local)** needs no key. Start Ollama first; the default URL is
  `http://127.0.0.1:11434`.
- You can connect several providers, and you can remove one later. At least one must remain to
  finish setup.

### GitHub sign-in

Both supported flows are in the wizard:

**Device flow**

1. Create a free OAuth App at <https://github.com/settings/applications/new>.
2. Tick **Enable Device Flow**.
3. Paste its client ID into the wizard, or set `WIKI2CODE_GITHUB_CLIENT_ID` in the environment.
4. Choose **Start GitHub sign-in**, authorize the code in the browser window that opens, and
   wait for the wizard to poll the session and sign in.

**Personal access token**

Paste a classic token with `repo` scope, or a fine-grained token with contents and pull-request
permissions. The wizard verifies the token and shows the signed-in account before continuing.

The GitHub token is encrypted at rest along with provider keys.

### Repository selection

The wizard lists repositories visible to the signed-in account. Filter the list, choose
**Connect**, and Wiki2Code:

- creates a shallow clone of the default branch under the local data directory,
- tries to enable the wiki when it is disabled (this needs admin rights; read-only access still
  works if the wiki already exists),
- clones the wiki repository,
- leaves syncing manual — press **Sync** in the workspace to poll for changes.

If the wiki has no pages, the repository is still connected but marked **wiki pending**. Create
the first page on GitHub and press **Sync** in the workspace. GitHub does not allow cloning an
empty wiki.

## Development

Run every service and the Vite dev server:

```bash
npm run dev
```

Open <http://localhost:4200>. The web app proxies `/api` to the gateway on port 3000, so UI
changes reload without rebuilding the desktop app.

To run the Electron shell against that dev server:

```powershell
# PowerShell
$env:WIKI2CODE_DEV_URL = "http://localhost:4200"
$env:WIKI2CODE_EXTERNAL_SERVICES = "1"
npm run desktop
```

```bash
# bash
WIKI2CODE_DEV_URL=http://localhost:4200 WIKI2CODE_EXTERNAL_SERVICES=1 npm run desktop
```

`WIKI2CODE_EXTERNAL_SERVICES=1` stops Electron from spawning its own copies of the services, so
it uses the ones already started by `npm run dev`.

## Commands

| Command | What it does |
| --- | --- |
| `npm start` | Build every app, then launch Electron with its own service stack. |
| `npm run dev` | Serve the gateway, four services, and the web dev server. |
| `npm run desktop` | Launch Electron only. Pair with `WIKI2CODE_DEV_URL` for dev mode. |
| `npm run build` | Build web, gateway, and the four services. |
| `npm run typecheck` | Type-check all seven apps and the three libraries. |
| `npm run smoke` | Start the stack on a temporary data directory and exercise the API. |
| `npm run seed:demo -- "<data dir>"` | Seed a fake wiki and highlights for UI work. Use a scratch data directory; it rewrites service state files. |
| `npx nx serve web` | Run only the web dev server. |
| `npx nx build ai-svc` | Build one project. |

## Where data lives

The default data directory is:

- Windows: `%APPDATA%\Wiki2Code`
- macOS/Linux: `~/.config/Wiki2Code` (or `%APPDATA%\Wiki2Code` when `APPDATA` is set)

Override it with `WIKI2CODE_DATA_DIR`. The layout is:

```
repos/<owner>__<name>/code   shallow clone of the repository
repos/<owner>__<name>/wiki   clone of the repository wiki
secrets/*.enc                encrypted provider keys and GitHub token
ai-svc.json                  provider connections, selection, hidden models
github-svc.json              connected repositories and development jobs
review-svc.json              highlights, review jobs, version counter
sync-svc.json                manual sync state per repository
gateway.json                 setup-complete flag and active repository
```

Secrets are encrypted with AES-256-GCM. The key is generated on first use and written with
owner-only permissions next to the data. This protects against casual file reads and accidental
commits; it is not an OS keychain.

**Reset setup** in the workspace sidebar signs out of GitHub, removes connected repositories
and providers, deletes local clones and findings, and returns to the wizard. You can also wipe
the data directory while the app is closed.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `WIKI2CODE_DATA_DIR` | Override the data directory. |
| `WIKI2CODE_GITHUB_CLIENT_ID` | Default OAuth App client ID for device flow. |
| `WIKI2CODE_WEB_DIR` | Directory of the built UI served by the gateway. |
| `WIKI2CODE_DEV_URL` | Load this URL in Electron instead of the gateway. |
| `WIKI2CODE_EXTERNAL_SERVICES` | Set to `1` to stop Electron spawning services. |
| `WIKI2CODE_GATEWAY_URL` | Gateway URL Electron waits for and loads. Defaults to `http://127.0.0.1:3000`. |
| `PORT` | Gateway port. Defaults to `3000`. |
| `GITHUB_SVC_PORT` | github-svc TCP port. Defaults to `4001`. |
| `AI_SVC_PORT` | ai-svc TCP port. Defaults to `4002`. |
| `REVIEW_SVC_PORT` | review-svc TCP port. Defaults to `4003`. |
| `SYNC_SVC_PORT` | sync-svc TCP port. Defaults to `4004`. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Electron says a service build is missing | Run `npm run build` first, then `npm start`. |
| Electron binary is missing | Run `node tools/ensure-electron.mjs`. |
| Window never finishes starting | Check that ports 3000 and 4001–4004 are free and that the service logs show a successful start. |
| Provider connection is rejected | Confirm the key, the optional base URL, and any provider-side quota. For Ollama, confirm it is running and reachable. |
| Review fails immediately | Check the provider quota/rate limit. A rate-limited batch automatically continues on the next visible model; if every model is exhausted, the page keeps its existing highlights. Retry with the same or another model after quota returns. |
| **The wiki is not available locally yet** | Enable the wiki, create its first page on GitHub, then press **Sync**. |
| Wiki changes do not appear | Press **Sync** in the top bar. It polls for remote commits and refreshes both local clones. |
| **Fix code** refuses to start | The local checkout has uncommitted changes. Commit or discard them, then retry. |
| Merge fails | Branch protection or repository rules may block merging. The pull request is still created and linked from the job timeline. |
| Ports are already in use | Set `PORT` and the relevant `*_SVC_PORT` variables, and point `WIKI2CODE_GATEWAY_URL` at the gateway if it moved. |

## Next steps

- Learn the main window in [Workspace](Workspace).
- Understand how reviews and fixes work in [Review and Fixes](Review-and-Fixes).
- Review the service layout in [Architecture](Architecture).
