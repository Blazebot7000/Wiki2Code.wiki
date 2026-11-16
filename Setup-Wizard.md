# Setup Wizard

The setup wizard is the first screen on a new install. It appears whenever `GET /api/setup`
reports `completed: false`; once setup is complete, later launches open the
[Workspace](Workspace) directly.

The wizard has two steps:

1. **AI providers** — connect at least one provider.
2. **GitHub & repository** — sign in and connect at least one repository.

If providers already exist (for example after an interrupted setup), the wizard opens on step 2.
The **Back** button returns to providers without discarding them.

## Step 1 — AI providers

### Provider cards

Six provider cards are shown:

| Provider | Key required | Default base URL |
| --- | --- | --- |
| OpenAI | Yes | `https://api.openai.com/v1` |
| Anthropic | Yes | `https://api.anthropic.com/v1` |
| Google Gemini | Yes | `https://generativelanguage.googleapis.com/v1beta` |
| OpenRouter | Yes | `https://openrouter.ai/api/v1` |
| OpenCode Zen | Yes | `https://opencode.ai/inference/openai/v1` |
| Ollama (local) | No | `http://127.0.0.1:11434` |

Each card shows either the number of existing connections for that provider, `API key`, or
`Local`. Selecting a card reveals its form:

- **API key** — password field with a link to the provider's key page. Hidden for Ollama.
- **Base URL (optional)** — overrides the provider default.
- **Label (optional)** — names this connection. Useful when connecting the same provider twice;
  otherwise the provider's own account label or the provider name is used.

### Connect behavior

**Validate & connect** first calls the provider with the supplied settings and requests its model
list. Nothing is saved unless validation succeeds.

- For keyed providers the button stays disabled until a key is entered.
- While validating, the button reads **Validating…**.
- Success shows `"<label> connected — N models available."`, clears the key and label fields,
  and adds the connection to the list.
- Failure shows the provider's error in the form and does not create a connection.
- Ollama has no key field; start the local server before connecting.

### Connected providers

The list shows each saved connection with its label, masked key (or `local` for Ollama), and
model count. **Remove** deletes the connection and its stored secret. Removing a provider also
drops its hidden-model entries and can change the selected model.

### Continue

**Continue** is disabled until at least one provider is connected. Additional providers can be
connected before continuing. After setup, provider connections can be added or removed any time
from the **Providers** tab of the [Settings dialog](Model-Settings); **Reset setup** is only
needed to rerun the whole wizard, including GitHub sign-in.

## Step 2 — GitHub & repository

### Sign-in

The account is required: **Enter workspace** stays disabled until GitHub sign-in succeeds.

#### Device flow tab

1. Enter an OAuth App client ID. The value is remembered in `localStorage`.
   `WIKI2CODE_GITHUB_CLIENT_ID` can supply a default instead.
2. Choose **Start GitHub sign-in**. Wiki2Code starts a device session, opens the verification
   URL in the browser, and displays the one-time code.
3. The wizard polls the session at the provider's interval (minimum 2 seconds).
4. Success stores the account; expiration or refusal shows a message and clears the pending
   session.

The OAuth App must have **Enable Device Flow** ticked.

#### Personal access token tab

Paste a classic token with `repo` scope or a fine-grained token with contents and pull-request
permissions, then choose **Sign in with token**. The token is verified before it is stored.

Once signed in, an account card shows the avatar, display name, and `@login`, with a **Sign out**
action. Signing out removes connected repositories, clears their sync state, deletes their local
clones and findings, and clears the remote list.

### Repository picker

When an account is available, the wizard loads the repositories visible to that account.

- **Filter repositories…** narrows the list by full name.
- **Refresh** reloads the remote list.
- Each row shows `Public`/`Private` and either `wiki enabled` or `wiki will be enabled`.
- **Connect** clones the repository. The button changes to **Cloning…** while it works, then the
  row is marked **Connected**.

Connecting also:

- tries to enable the wiki when it is disabled (best effort; this needs admin rights),
- clones the wiki repository,
- leaves syncing manual, so nothing polls until you press **Sync**.

Connecting a repository whose wiki has no pages still succeeds, but the repository is marked
**wiki pending** and a warning explains that the first page must be created on GitHub. Use
**Sync** in the workspace after creating it.

The **Connected repositories** list shows each local repository, its wiki page count, and
whether the wiki is still pending. **Remove** disconnects the repository and deletes its clones.

### Enter workspace

**Enter workspace** calls `POST /api/setup/complete`, which validates all three requirements
server-side: at least one provider, a GitHub account, and at least one connected repository.
Success stores `completed: true` and opens the workspace; failure returns a toast.

## Error handling

- Provider validation and connection failures appear inline in the provider form and, for
  unexpected request errors, as a toast.
- GitHub sign-in and repository errors appear as toasts; repository-list errors appear in the
  dialog that triggered them.
- Toasts dismiss automatically after six seconds.
- Closing the app mid-setup preserves anything already saved; the next launch resumes at the
  appropriate step.
