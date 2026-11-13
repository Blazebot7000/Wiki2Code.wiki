# Model Settings

Wiki2Code separates two things:

- **Model selection** — which model reviews, rewrites, and plans right now.
- **Model visibility** — which models are listed in the dropdown at all.

Both are persisted server-side. Hiding a model never removes its provider connection or API key.

## Model dropdown

The dropdown in the workspace top bar shows the current model and a `Free` tag when applicable.
Clicking it opens a provider-grouped list.

### Grouping

- Models are grouped by **connection**, not merely by provider. Connecting OpenRouter twice
  therefore produces two groups.
- The group heading is the connection label (a custom label, the provider account label, or the
  provider name).
- If the label differs from the provider name, the provider name appears as a subheading.

### Options

Each option shows:

- model label,
- `Free` when the model costs nothing to use,
- `★ Recommended` for provider-recommended models,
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

**Manage models…** closes the dropdown and opens the Model Settings dialog.

## Model Settings dialog

Open it with **Settings** in the top bar or **Manage models…** in the dropdown.

The dialog lists **all** models from connected providers, including hidden ones.

### Header and toolbar

- Explains that visibility only affects the dropdown, not providers or keys.
- **Filter models…** searches model labels and ids. It is auto-focused.
- **Show all** clears every hidden key in the draft.
- **Hide all** hides every model in the draft.
- A live count reports `<visible> of <total> models visible`.

### Groups

Models are grouped by connection exactly like the dropdown. Each group shows:

- heading and optional provider subheading,
- `visible/total` count,
- **Show** and **Hide** buttons that apply to the whole group,
- one checkbox row per model.

Rows include the model label and the `Free` / `★ Recommended` tags. Checking a row makes the
model visible; unchecking hides it.

### Validation

- The **Save** button is disabled while saving or when every model is hidden.
- Hiding every model shows: "Keep at least one model visible so reviews and fixes can run."
- The server enforces the same rule and rejects an all-hidden payload.

### Saving and cancelling

- **Save** calls `PUT /api/models/visibility` with the hidden-model keys, applies the returned
  state, closes the dialog, and shows the toast `Model list updated.`
- **Cancel**, the close button, and a backdrop click discard the draft changes.
- If the saved selection is now hidden, the server chooses the recommended visible model or the
  first visible one, so reviews always have a model.

### Focus behavior

The dialog is a modal dialog (`role="dialog"`, `aria-modal="true"`):

- focus moves into the search field when it opens,
- Tab and Shift+Tab stay inside the dialog,
- Escape closes it,
- on unmount, focus returns to the element that opened the dialog.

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

## Free and recommended tags

- **Ollama** models are always marked free.
- **OpenRouter** models whose ids end in `:free` are marked free. OpenRouter catalogs are capped
  at 160 models and sorted Recommended → Free → id, so free options survive the cap.
- **OpenCode Zen** free-tier models (`big-pickle` and ids ending in `-free`) are intentionally
  omitted from the catalog because they only work inside OpenCode itself; Wiki2Code lists the
  paid models that work with an API key.
- **Recommended** flags come from provider-specific model patterns and sort to the top.

Provider model catalogs are captured when the connection is validated and saved. There is no
in-place catalog refresh; remove and re-add a provider to pick up newly released models.

## Related

- [Setup Wizard](Setup-Wizard) — connecting providers and validating keys.
- [Review and Fixes](Review-and-Fixes) — how the selected model is used.
- [Architecture](Architecture) — ai-svc state and routing.
