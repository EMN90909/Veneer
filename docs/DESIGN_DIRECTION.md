# Premium component direction

## Visual thesis

Noqeri UI should feel like a language toolchain: precise, quiet, and warm enough to invite use. The foundation is graphite text on ivory in light mode and warm off-white text on charcoal in dark mode. Amber is a signal color, reserved for actions, progress, selection, and status—not decoration.

## Component rhythm

1. **Orient** with a kicker, heading, and short supporting line.
2. **Group** with spacing and alignment before adding a surface.
3. **Act** with one primary control and a restrained secondary control.
4. **Confirm** with a status, toast, notice, or progress primitive.
5. **Recover** with useful empty, error, loading, and validation states.

## New component families

- Shells: `Frame`, `LayoutSidebar`, `NavRail`, `Toolbar`.
- Actions: `ActionRow`, `CommandTrigger`, `IconAction`, `CalloutAction`.
- Data: `MetricCard`, `TrendIndicator`, `ActivityItem`, `ProgressRing`.
- Feedback: `StatusPill`, `ToastAction`, `EmptyStateAction`.
- Content: `Kicker`, `DisplayHeading`, `CodeHeader`, `SplitFeature`.

## Motion vocabulary

- Hero or page entrance: **reveal** with a small vertical translate and opacity change.
- Related controls entering together: **stagger** through the existing `tern-stagger` helper.
- Button feedback: **press/tap feedback** using a bounded scale-down.
- Native disclosure: **accordion/collapse** with a short pop-in for the panel.
- Status change: **pop in** for a new pill or toast; never an infinite attention loop.

## Quality bar

A component is ready when it is semantically named, composable in Noqeri, keyboard-visible, responsive at narrow widths, and still understandable with motion disabled.
