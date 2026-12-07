# Noqeri UI design contract

- Defaults: graphite text, white surfaces, soft slate borders, configurable primary (Noethric orange shown in the example), clean system typography.
- Tokens: `--nui-primary`, `--nui-primary-hover`, `--nui-surface`, `--nui-background`, `--nui-text`, `--nui-muted`, `--nui-border`, `--nui-radius`, `--nui-radius-sm`, `--nui-radius-lg`, `--nui-ring`.
- Universal focus: `:focus-visible` outlines; hover never substitutes for keyboard focus.
- Accessible by default: native form labels, status/alert roles, reduced-motion CSS, semantic links, native details/summary toggles.
- Responsive utilities: 720px breakpoint collapses grids and adjusts spacing. No viewport-height-dependent UI logic.
- Typography: use `nui-h1`, `nui-h2`, `nui-h3`, `nui-muted`, and `nui-lead`.
- Dark mode: an ancestor with `nui-theme-dark` overrides background/surface/text/border tokens. Note that CSS dark-mode badge tones are tuned for readable color combinations but must be audited on all browser/color configurations.

## Exclusions and known gaps

The current Noqeri view parser does not expose general component child slots, arbitrary event props, `dialog`, `popover`, generic CSS style attributes, a complete listbox/combobox primitive, or robust runtime portal/focus-trap support. We intentionally do not fake these with a styled static div. Advanced interactions await compiler extensions and browser tests.

## Noqeri theme

Use `nui-root nui-theme-noqeri` for the branded system:

- Light: ivory background `#f4efe6`, warm white surface `#fffdf8), graphite text `#211f1b`, amber primary `#d5a447`.
- Dark: charcoal background `#111412`, deep green-black surface `#191d1a`, warm off-white text `#f5f0e5`, amber primary `#e2b45d`.
- Radius: 10px compact controls, 14px surfaces, 20px large surfaces.
- Elevation: `--nui-shadow-sm`, `--nui-shadow`, and `--nui-shadow-raised`; use elevation sparingly.
- Layout: `nui-frame`, `nui-container`, `nui-layout-sidebar`, `nui-toolbar`, `nui-action-row`, and `nui-stack-lg`.
- Motion: `nui-reveal` and `nui-pop-in` are finite entrance/feedback patterns. Buttons and linked cards use short hover lift and press/tap feedback. Every premium motion pattern has a reduced-motion fallback.

The visual direction and implementation rationale are documented in [DESIGN_DIRECTION.md](DESIGN_DIRECTION.md). The repository-wide rule file is [DESIGN.md](../DESIGN.md).
