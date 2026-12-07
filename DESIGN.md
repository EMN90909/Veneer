# Noqeri UI design rules

These rules are the visual contract for every new component and example in this repository.

## Visual language

- Use a quiet graphite/ivory foundation with signal amber for primary actions and active states.
- Keep hierarchy simple: one clear heading, one supporting sentence, then the action or content.
- Prefer spacing, alignment, and type before borders or shadows.
- Use one radius family per composition; the Noqeri theme uses soft 14px surfaces and compact 10px controls.
- Keep surfaces calm. Do not turn every element into a floating card or stack cards inside cards.
- Keep copy concrete and short. Component APIs should name the object or action rather than use generic filler.

## Spacing and layout

- Use the existing 4/8/12/16/24/32/48px rhythm through `--nui-space-*`.
- Keep primary content inside `nui-container`; use `nui-frame` for deliberate full-width shells.
- Use `nui-cluster`, `nui-stack`, `nui-auto-grid`, and `nui-layout-sidebar` before inventing one-off layout CSS.
- Keep interactive controls at least `--nui-control-height` tall.

## Motion

- Use motion to clarify entry, state, or feedback: reveal, pop-in, press/tap feedback, accordion/collapse, and origin-aware disclosure.
- Prefer transform and opacity; never use motion that changes layout unexpectedly.
- Keep interaction motion short and quiet. Respect `prefers-reduced-motion`.
- Do not add decorative loops, tilt, parallax, or scroll-jacking to component primitives.

## Accessibility

- Prefer native HTML controls and browser-managed disclosure.
- Preserve visible focus rings, labels, semantic roles, and forced-colors behavior.
- Components that look interactive must be links or buttons, not styled static elements.
- Documentation must state when a primitive is styling-only rather than a complete stateful widget.

## Implementation checks

- New components must be added to `src/components.noqeri`, the catalog, and the coverage fixture.
- New visual tokens must be CSS variables; avoid component-specific raw colors when a token is available.
- New motion must include a reduced-motion fallback.
