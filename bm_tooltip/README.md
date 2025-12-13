# BM Tooltip Agent

## Scope

Defines how to use the shared `bm_tooltip` system (Twig helper, library, accessible markup) throughout the project.
Only applies when a task needs tooltip markup, tooltip CSS or JS, or converting legacy tooltips to the shared pattern.

## Rules
- Attach the `bm_tooltip/tooltip` library exactly once per render array (forms, controllers, bm_panels, etc.).
- Prefer the Twig helper `{{ tooltip(text, label, options) }}`; do not hand-roll HTML unless you must replicate the helper output.
- When outputting raw markup, the tooltip text goes in `data-tip="…"` and the trigger gets `class="tooltip tooltip--{position} tooltip--dark tooltip--edge-aware"`.
- Every interactive trigger must be focusable (`tabindex="0"` on `<span>`, default for `<button>`), and you should supply `aria-label` if the icon has no readable text.
- For nested tooltips (e.g. inside bm_panels controls), add `tooltip--is-parent` to the outer trigger so the helper can manage stacking properly.
- Never insert tooltip content via CSS pseudo-elements; the text must stay in HTML for accessibility and translations.
- Tooltips are short, inline hints, not paragraphs. If the text is longer than ~2 sentences, render an info panel instead of a tooltip.
- Match the existing theme tokens: `theme` option can be `dark` or `brand`; `position` is `top`, `bottom`, `left`, or `right`; set `edge` (bool) for auto realignment near edges.

## Examples

### Twig helper
```twig
{{ tooltip('Explain the selector.', 'Bundle selector', {
  theme: 'dark',
  position: 'bottom',
  edge: true,
  class: 'bm-panel__title-text'
}) }}
```

### Raw markup (only if helper is not available)
```twig
<button type="button"
        class="tooltip tooltip--bottom tooltip--dark tooltip--edge-aware"
        tabindex="0"
        aria-label="Panel info"
        data-tip="Select a content type to load its ERD.">
  <span class="fa-solid fa-circle-info" aria-hidden="true"></span>
</button>
```

## Testing
- Visual: ensure the tooltip attaches to the trigger, does not clip inside bm_panels, and respects `edge` handling.
- Keyboard: focus the trigger and confirm the tooltip shows on focus (not just hover).

