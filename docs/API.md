# Veneer public API

Veneer 0.4 has two API layers:

- **Stable primitives**: `ButtonVariant`, `LinkVariant`, `Progress`, `StatusBadge`, `FieldMessage`, layout helpers, typography, fields, disclosure and navigation.
- **Compatibility catalog**: the older named helpers in `components.noqeri`, retained so existing Noqeri applications do not break.

Prefer the stable primitives for new work. Variants are values, not separate component names:

```noqeri
ui.ButtonVariant("Save", "primary", "md")
ui.ButtonVariant("Delete", "danger", "sm")
ui.LinkVariant("View record", "/records/1", "outline", "md")
ui.Progress("Importing", "75", "100")
ui.StatusBadge("Ready", "success")
```

`components.noqeri` is now a compatibility surface. New controls must be added to the stable API first and must include semantic HTML, accessible naming, keyboard behavior inherited from native elements, a reduced-motion state, and browser/fallback documentation.

## Design contract

Veneer uses quiet surfaces, restrained elevation, clear focus rings, compact controls, and one primary action per region. Interaction is native HTML or a Noqeri server action. A visual component must never imply that it provides behavior that it does not implement.

## Package contract

The canonical package version is `0.4.0`, declared in `package.noqeri`, `project.nqon`, and `nodules.toml`. The release artifact is `.stash`; `.ndl` remains supported only for historical packages in the registry.
