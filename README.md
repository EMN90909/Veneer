# Veneer

**A native UI library for Noqeri. Built without a JavaScript runtime.**

Veneer is a component library and UI foundation for building web interfaces with [Noqeri](https://github.com/EMN90909/Noqeri). It provides a collection of reusable UI components, layout primitives, form controls, data displays and browser-native interaction patterns.

Veneer compiles to standard **HTML and CSS**. Its shipped views do not require JavaScript, TypeScript, Node.js, npm, hydration or a browser framework. Where interaction is needed, Veneer uses native browser capabilities and Noqeri's server-side HTTP actions.

> Current release: **0.4.0** · Native component system for Noqeri

---

## Why Veneer?

Many web UI libraries depend on a client-side JavaScript runtime, a framework, or a large dependency toolchain. Veneer takes a different approach.

- **No client runtime:** rendered interfaces do not ship a JavaScript bundle or hydration layer.
- **Native browser behavior:** HTML forms, dialogs, popovers, disclosure elements, inputs and CSS handle supported interactions.
- **Noqeri-first:** components are authored for Noqeri and exposed through its native UI loader.
- **Composable:** use ordinary Noqeri and HTML elements to build application layouts.
- **Accessible foundations:** semantic markup, keyboard-native controls, visible focus styles, forced-colors support and reduced-motion fallbacks are part of the design.
- **Honest boundaries:** browser-native patterns are deliberately scoped. Veneer does not claim to replace every capability of a full client-side framework.

## Features

The library includes:

- Buttons, links, badges, typography and page headers
- Text fields, specialized inputs, validation states and form patterns
- Cards, panels, notices, empty states and feedback components
- Navigation, breadcrumbs, pagination and mobile navigation
- Tables, data rows, statistics and metric displays
- Disclosure, dialog, popover and tooltip patterns
- Progress indicators, skeletons, charts and CSS carousels
- Responsive layout and theme primitives
- CSS motion with reduced-motion handling
- Native server-action patterns for request handling and state changes

The compatibility catalog contains 204 declarations, while the stable 0.4 API uses composable, variant-based primitives. This distinction is intentional: the number of declarations is not the number of behavioral controls.

The newer 0.5 component layer expands the catalog with announcement bars, icon and button groups, segmented controls, responsive tables, metric grids, toasts, steppers, skeleton tables and donut metrics.

See the [component reference](docs/COMPONENTS.md) and [0.5 catalog](docs/CATALOG.md) for the documented APIs.

## Requirements

Before building Veneer, you need:

- A compatible Noqeri compiler
- CMake and a C compiler toolchain for building Noqeri
- Python 3 for the development test harness
- A modern browser for previewing the generated output

The declarative controls require [Noqeri compiler PR #152](https://github.com/EMN90909/Noqeri/pull/152), commit `e36a03ce1422f0ea31af163abe7cefd942a6ed27`, or a compatible later compiler.

## Build

Clone Veneer alongside your Noqeri source repository:

```text
workspace/
├── Noqeri/
└── Veneer/
```

Build the Noqeri web compiler and CLI:

```sh
cmake -S ../Noqeri -B ../Noqeri/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DNOQERI_GRAPHICS_PORTABLE_BUILD=ON

cmake --build ../Noqeri/build --target noqeri-web noqeri -j2
```

Build the advanced example:

```sh
NOQERI_SOURCE=../Noqeri bash scripts/native.sh build \
  ./dist/advanced ./examples/advanced/main.noqeri
```

The generated site is static HTML and CSS. Preview it with:

```sh
python3 -m http.server 8173 --directory ./dist/advanced
```

Or run the native localhost server when you need regular HTTP actions:

```sh
NOQERI_SOURCE=../Noqeri bash scripts/native.sh serve 8080
```

The native loader uses `import "noqeri/ui" as ui` and `NOQERI_WEB_UI_PATH` to assemble the core UI and Veneer components. Direct native registry imports for UI components are not yet supported by the compiler.

## Quick example

```noqeri
import "noqeri/ui" as ui

route "/" {
    main class: "nui-root nui-theme-blue" {
        ui.CoreHeading("Welcome to Veneer")

        ui.CoreLead("A native UI foundation for Noqeri applications.")

        ui.CoreCard("Getting started") {
            ui.CoreNotice("Built with HTML, CSS and Noqeri.")
            ui.CoreLinkButton("Explore components", "/components")
        }

        ui.NativeModal(
            "account",
            "Open account",
            "Account",
            "Edit your preferences"
        )

        ui.NativeBarChartThree(
            "Sales",
            "100",
            "Jan", "12",
            "Feb", "30",
            "Mar", "20"
        )
    }
}
```

This illustrates the native UI namespace and representative component APIs. For the complete signatures and supported patterns, consult the documentation.

## Composition and theming

Veneer components can be combined with ordinary HTML elements in Noqeri views. Use HTML elements and CSS classes when you need custom composition rather than relying on arbitrary component slots.

Available theme classes:

- `nui-theme-neutral`
- `nui-theme-blue`
- `nui-theme-green`
- `nui-theme-dark`

The default spacing scale is based on 4, 8, 12, 16, 24, 32 and 48 pixels at the default root font size. Layout helpers include responsive shells, grids, clusters, scroll areas, aspect ratios, sticky headers and reduced-motion-safe entry animations.

See [composition and theming](docs/COMPOSITION.md) for examples.

## Native interactions and architecture

Veneer favors browser capabilities over a custom client-side runtime.

| Pattern | Implementation |
|---|---|
| Dialogs and drawers | Native HTML dialog and declarative controls |
| Popovers and menus | HTML popover behavior and links |
| Tooltips | CSS hover/focus patterns |
| Selects and autocomplete | Native select and datalist |
| Date ranges | Native date inputs with server-side validation helpers |
| Charts | Native meters and accessible disclosure patterns |
| Carousels | CSS scroll snap and anchor links |
| Editing | Form controls and local contenteditable |
| Tables | Semantic HTML tables and Noqeri data helpers |
| State changes | Native server actions and regular HTTP form submissions |
| Motion | CSS animations and reduced-motion fallbacks |

No browser JavaScript runtime is included. The native web host handles supported actions through HTTP requests and server-side state.

### Important limitations

Veneer is intentionally not a feature-for-feature replacement for Mantine, shadcn/ui or a client-side application framework.

For example:

- A command menu is a link menu, not a fuzzy-search command palette.
- Native datalist suggestions are not an arbitrary interactive combobox.
- Visual tab primitives are not a complete WAI-ARIA tabs implementation.
- Tables do not automatically virtualize or dynamically integrate application data.
- Charts do not provide live canvas rendering, zooming or interactive plotting.
- Arbitrary client-side reactive signals and reusable component event callbacks are not provided by the native web path.
- Full offline client-side application interactivity would require a browser host/runtime bridge, which is not shipped.

Use server-side validation and application routes for operations such as persistence, filtering, sorting, pagination and state mutations. Check browser support for native controls and use the documented fallbacks where necessary.

See [advanced controls and limitations](docs/ADVANCED.md) for details.

## Verification

Run the native test suite:

```sh
NOQERI_SOURCE=../Noqeri bash scripts/test-native.sh
```

The development-only Playwright harness checks generated output with JavaScript disabled across Chromium, Firefox and WebKit. Native browser feature support varies by browser version.

The test suite is not a substitute for manual keyboard, touch and screen-reader testing, and automated markup checks are not a WCAG certification.

No equivalent performance benchmark has been measured yet. Veneer therefore makes no unverified performance advantage claims.

## Package

Pack a release as a `.stash` package:

```sh
noqeri pkg pack . dist/veneer-0.3.0.stash
```

New releases are published separately to the **Stashes** registry. Previously published legacy `.ndl` archives are immutable and should not be overwritten.

## Documentation

| Document | Description |
|---|---|
| [Advanced controls](docs/ADVANCED.md) | Native interaction patterns, browser support and limitations |
| [Component reference](docs/COMPONENTS.md) | Core exports, component architecture and server-driven interactions |
| [Component catalog](docs/CATALOG.md) | Documented 0.5 component APIs |
| [Composition and theming](docs/COMPOSITION.md) | Layout composition, themes and styling |
| [Vendor attribution](vendor/README.md) | Pinned registry modules and their licenses |

## Licensing

Veneer and its pinned vendor modules are licensed under the **MIT License**, with third-party attribution documented in [vendor/README.md](vendor/README.md).

Core components loaded from the Noqeri compiler's UI library are licensed under **Apache-2.0**. See the relevant source repository and license notices for the applicable terms.
