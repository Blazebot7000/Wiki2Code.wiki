# Model Settings

Wiki2Code separates three things:

- **Model selection** — which model reviews, rewrites, and plans right now.
- **Model visibility** — which models are listed in the dropdown at all.
- **Provider connections** — which AI services and keys are available.

All three are persisted server-side. Hiding a model never removes its provider connection or API
key, and adding or removing a provider updates the model list automatically.

## Model dropdown

The dropdown in the workspace top bar shows the current model and a `Free` tag when applicable.
Clicking it opens a provider-grouped list. Long names may be truncated to fit; hovering the
trigger or any option shows the full model label in a tooltip.

### Grouping

- Models are grouped by **connection**, not merely by provider. Connecting OpenRouter twice
  therefore produces two groups.
- The group heading is the connection label (a custom label, the provider account label, or the
  provider name).
- If the label differs from the provider name, the provider name appears as a subheading.

### Options

Each option shows:

- model label, with a tooltip containing the full name,
- `Free` when the model costs nothing to use,
- a check mark for the current selection.

The trigger displays `No models visible` if the visible list is empty.

### Keyboard and accessibility

- The trigger is a button with `aria-haspopup="listbox"` and `aria-expanded`.
- Enter, Space, ArrowDown, or ArrowUp opens the list.
- ArrowUp/ArrowDown move and wrap; Home/End jump to the ends.
- Enter or Space selects the active option.
- Escape closes and returns focus to the trigger.
- Tab closes the menu.
- Typing matches option labels with a 600 ms typeahead buffer.
- Clicking outside closes the menu.
- Choosing an option closes the menu and returns focus to the trigger.
- The list uses `role="listbox"`, `role="option"`, `aria-selected`, and
  `aria-activedescendant`. Groups have accessible labels.
- The dropdown is disabled while a review is running.

### Footer action

**Manage models & providers…** closes the dropdown and opens the Settings dialog.

## Settings dialog

Open it with **Settings** in the top bar or **Manage models & providers…** in the dropdown.

The dialog has two tabs:

- **Models** — choose which models appear in the dropdown.
- **Providers (N)** — connect, inspect, and remove AI providers. `N` is the number of
  connected connections.

Switching tabs does not discard model-visibility edits; each tab keeps its own state until the
dialog closes.

### Tabs and keyboard

The tabs use `role="tablist"` / `role="tab"` / `role="tabpanel"` with `aria-selected` and
`aria-controls`. ArrowLeft and ArrowRight move between tabs and focus the newly selected tab.
Clicking a tab also selects it.

### Models tab

The Models tab lists **all** models from connected providers, including hidden ones.

#### Toolbar

- Explains that visibility only affects the dropdown, not providers or keys.
- **Filter models…** searches model labels and ids. It is auto-focused.
- **Show all** clears every hidden key in the draft.
- **Hide all** hides every model in the draft.
- A live count reports `<visible> of <total> models visible`.

#### Groups

Models are grouped by connection exactly like the dropdown. Each group shows:

- heading and optional provider subheading,
- `visible/total` count,
- **Show** and **Hide** buttons that apply to the whole group,
- one checkbox row per model.

Rows include the model label and, when applicable, the `Free` tag. Hovering a label shows its full
name in a tooltip. Checking a row makes the model visible; unchecking hides it.

#### Validation

- The **Save** button is disabled while saving or when every model is hidden.
- Hiding every model shows: "Keep at least one model visible so reviews and fixes can run."
- The server enforces the same rule and rejects an all-hidden payload.
- If no models exist yet, the tab shows a short message and a **Connect a provider** button
  that switches to the Providers tab.

#### Saving and cancelling

- **Save** calls `PUT /api/models/visibility` with the hidden-model keys, applies the returned
  state, closes the dialog, and shows the toast `Model list updated.`
- **Cancel**, the close button, and a backdrop click discard the draft changes.
- If the saved selection is now hidden, the server prefers a provider-recommended visible model
  (recommendation is internal metadata, not a visible tag), then the first visible one, so
  reviews always have a model.

### Providers tab

The Providers tab manages connections without leaving the workspace.

#### Connected providers

Each connection row shows:

- a status dot,
- the connection label and provider name,
- the masked API key (`local` for keyless providers such as Ollama),
- the number of models captured from that provider,
- **Refresh** and **Remove**.

**Refresh** re-validates the stored connection with its saved key (no key re-entry) and replaces
its model list with the provider's current catalog, so newly released models appear without
removing and re-adding the connection. The saved selection and hidden-model keys are preserved;
a key that no longer validates marks the connection invalid and shows the provider's message
inline.

**Remove** is disabled when only one connection remains, with the tooltip
"Keep at least one provider connected", because reviews and fixes need a model. A hint explains
the rule while exactly one connection is present.

#### Connect a provider

The panel shows a compact card for every provider definition: OpenAI, Anthropic, Google Gemini,
OpenRouter, OpenCode Zen, and Ollama. Cards show `N connected` when that provider already has
connections, and otherwise whether it needs an API key or is local.

Choosing a card reveals the same fields as the setup wizard:

- **API key** for providers that require one, with a link to the provider's key page,
- **Base URL (optional)** pre-filled with the provider default as placeholder,
- **Label (optional)** to distinguish multiple connections to the same provider (for example,
  two OpenRouter accounts).

**Validate & connect** first calls `POST /api/providers/validate` and only saves with
`POST /api/providers` when validation succeeds. The button is disabled while a key is required
but empty. Success shows
`<label> connected — N models available.` and clears the key and label fields. Failures show the
validation or API message inline. Keys are stored encrypted; the UI only ever sees the masked
form.

#### Removing a provider

**Remove** calls `DELETE /api/providers/:id`. The list and model catalog refresh immediately, so:

- the provider disappears from the Models tab and the dropdown,
- model visibility keys for that connection are dropped from the local draft,
- if the removed connection owned the selected model, the server falls back to another visible
  model.

#### When provider changes are blocked

While a review is running, provider changes are disabled on the Providers tab, with the warning
"A review is running. Provider changes are disabled until it finishes." This prevents a job
from losing its model mid-run.

#### Provider changes and the workspace

After every add, refresh, or remove the dialog refetches `GET /api/providers` and `GET /api/models`
and hands the new model state to the workspace. The top-bar model switcher and status bar update
without a page reload.

#### Rate-limit fallback and the switcher

When a review hits a rate limit, ai-svc tries the requested model first, then visible models from
other connections, then the remaining models from the same connection, retrying the unfinished
batch each time. The successful fallback is saved as the selected model, so later reviews and
fixes avoid the exhausted one. While the job is active, the top-bar switcher follows the model
doing the work; a completed historical job from the event stream does not override a choice you
made afterwards.

### Focus behavior

The dialog is a modal dialog (`role="dialog"`, `aria-modal="true"`):

- focus moves into the search field when it opens on the Models tab,
- Tab and Shift+Tab stay inside the dialog,
- Escape closes it,
- on unmount, focus returns to the element that opened the dialog.

The footer adapts to the tab: **Cancel** / **Save** on Models, **Done** on Providers.

## Connecting providers outside the wizard

The Providers tab reuses the wizard's validate-then-connect flow, so the same rules apply:
a connection is only saved after its key (or local endpoint) responds successfully, and the
provider catalog is captured at that moment. Removing the last remaining connection is blocked
in the UI; at least one model-capable provider must stay connected for reviews and fixes.

## How visibility is stored

Each model has a stable key:

```
<connectionId or provider>::<modelId>
```

The same model id can be offered by several providers, so the connection is part of the key.
`hiddenModels` is stored in ai-svc state and returned by `GET /api/models` along with:

- `models` — visible models only,
- `allModels` — every available model,
- `hiddenModels` — hidden keys,
- `selectedModel` and `selectedProviderId`.

When a model is selected, the connection is stored too, so duplicate model ids route to the
provider the user picked.

## Tags, tooltips, and model order

- The UI renders only a `Free` tag, or no tag at all. The old `★ Recommended` tag has been
  removed; recommendation is internal metadata used for ordering and fallback, never a badge.
- Long model names keep their full text in a `title` tooltip on the dropdown trigger, each
  dropdown option, and every Settings row.
- **Ollama** models are always marked free.
- **OpenRouter** models whose ids end in `:free` are marked free, and so is the Free Models
  Router alias `openrouter/free` (its id does not use the suffix). OpenRouter catalogs are capped
  at 160 models and sorted Recommended → Free → id, so free options survive the cap.
- **OpenCode Zen** free-tier models (`big-pickle` and ids ending in `-free`) are intentionally
  omitted from the catalog because they only work inside OpenCode itself; Wiki2Code lists the
  paid models that work with an API key.
- **Recommended** flags still come from provider-specific model patterns and sort to the top,
  but they are not displayed.

Provider model catalogs are captured when the connection is validated and saved. Use **Refresh** on
the Providers tab to re-fetch a catalog with the stored key; removing and re-adding the provider
also works but is not required.

## Related

- [Setup Wizard](Setup-Wizard) — connecting providers and validating keys.
- [Review and Fixes](Review-and-Fixes) — how the selected model is used.
- [Architecture](Architecture) — ai-svc state and routing.
