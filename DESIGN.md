# Design System: ScienceLab — Precision Optical Workbench

## 1. Visual Theme & Atmosphere

ScienceLab is a dark-room **Precision Optical Workbench** designed for NCERT Class 10 Light Optics ray diagrams. Synthesizing schematic clarity from `diagram-design` and `archify` with anti-slop craft from `hallmark`, `taste-skill`, `ui-ux-pro-max`, `stitch-skills`, and Jakub Krehel’s `better-*` principles, the interface reads like a calibrated laboratory instrument rather than a generic SaaS template.

- **Density:** Focused Workbench (`6/10`) — left control column (`320px`) paired with a wide, unobstructed optical bench stage (`minmax(0, 1fr)`) and a bottom schematic legend + telemetry readout deck.
- **Hierarchy:** Restrained graphite surfaces separated by `1px` hairlines and subtle lightness steps (`+4% L`); a single optical-amber signal accent (`#e08b36`) marks active selections and keyboard focus.
- **Schematic Discipline:** The legend lives in a dedicated horizontal strip below the canvas—never floating over the optical bench where rays or focal labels can collide with it.

---

## 2. Color Palette & Roles

All UI and schematic colors are defined once in `:root` custom properties. No raw hex literals appear outside the token block, and no purple-to-blue gradients or neon glow shadows exist anywhere in the system.

| Role | Token | Value | Functional Usage |
|---|---|---|---|
| **Graphite Canvas** | `--bg` | `#0d1014` | Primary page ground (cool-tinted obsidian, never pure `#000000`) |
| **Instrument Surface** | `--surface` | `#141920` | Control cards, telemetry panels, legend strip |
| **Recessed Well** | `--stage-bg` | `#0f1318` | Optical bench canvas backdrop and segmented control tracks |
| **Surface Hover** | `--surface-hover` | `#1b222c` | Subtle elevation step on interactive controls |
| **Hairline Border** | `--border` | `rgba(218, 226, 238, 0.11)` | Structural card edges, table rules, panel dividers |
| **Strong Border** | `--border-strong` | `rgba(218, 226, 238, 0.22)` | Active control edges, slider track borders |
| **Primary Ink** | `--ink` | `#edf1f7` | Headings, active labels, primary telemetry values (contrast >= 15:1) |
| **Secondary Ink** | `--ink-secondary` | `#a8b3c4` | Descriptions, axis labels, legend keys (contrast >= 7.5:1) |
| **Muted Ink** | `--ink-muted` | `#7e8b9f` | Field labels, helper text, minor ticks (contrast >= 4.7:1 AA) |
| **Optical Amber Accent** | `--accent` | `#e08b36` | Single brand accent for active tabs, slider thumb, focal indicators |
| **Accent Ink** | `--accent-ink` | `#120c05` | High-contrast dark ink on solid amber fills (contrast >= 8.5:1) |
| **Accent Tint** | `--accent-soft` | `rgba(224, 139, 54, 0.14)` | Selected preset pills and active optic badges |
| **Focus Signal** | `--focus` | `#f0a85c` | Instant `:focus-visible` keyboard focus outline (contrast >= 7:1) |

### Schematic Ray & Element Tokens
- **Optical Element (`--ray-optic`):** `#7cb5d9` — concave/convex mirrors and lenses
- **Incident Ray (`--ray-incident`):** `#f2c94c` — incoming parallel and pole/center rays
- **Reflected / Refracted Ray (`--ray-output`):** `#56c596` — outgoing real rays
- **Virtual Extension (`--ray-virtual`):** `#8a96a8` — dashed (`5, 5`) virtual tracebacks
- **Object Arrow (`--ray-object`):** `#e86f5c` — upright physical object at distance `u`
- **Image Arrow (`--ray-image`):** `#e08b36` — formed image at distance `v` (solid for real, dashed for virtual)

---

## 3. Typography Rules

- **Interface Sans (`--font-sans`):** `'Plus Jakarta Sans', ui-sans-serif, system-ui, sans-serif` — clean geometric character, unitless line-height `1.5`, `text-wrap: balance` on headings, `text-wrap: pretty` on body copy.
- **Technical Monospace (`--font-mono`):** `'IBM Plex Mono', ui-monospace, SFMono-Regular, monospace` — used strictly for numeric readouts (`u`, `v`, `f`, `m`), formulas, and optical axis coordinates with `font-variant-numeric: tabular-nums` so numbers never jitter while scrubbing.
- **Label Discipline:** Every panel heading and field label uses clean sentence case (`Configuration`, `Object position (u)`, `Position (v)`, `Nature and size`) with zero tracked micro-capitals.
- **Banned Fonts:** `Inter` and blanket `JetBrains Mono`.

---

## 4. Component Stylings

- **Segmented Mode Switcher:** Recessed `--stage-bg` track with `1px solid var(--border)` and `44px` minimum button height; active mode uses solid `--accent` with `--accent-ink` for unambiguous state separation.
- **Optic Type Buttons & NCERT Presets:** Flat instrument keys with `1px` structural borders, `6px–8px` corner radii (`diagram-design` disciplined geometry), tactile `scale(0.96)` press feedback on `:not(:disabled):active`, and `aria-pressed` state mirroring.
- **Range Slider (`#u-slider`):** Full-width precision track with `44px` vertical hit area, custom `18px` amber thumb, and paired keyboard/pointer control.
- **Optical Bench Canvas:** Crisp DPR-scaled HTML5 `<canvas>` with subtle calibrated coordinate grid, principal axis ticks, high-contrast focal markers (`P`, `O`, `F`, `C`, `F₁`, `2F₁`, `F₂`, `2F₂`), and pointer drag support along the principal axis.
- **Bottom Legend Strip:** Horizontal key bar anchored below the optical bench with exact stroke-style swatches (solid vs. dashed) matching the canvas rays.
- **Telemetry Deck:** Live NCERT mirror/lens equation (`1/v + 1/u = 1/f` or `1/v - 1/u = 1/f`), numeric readouts (`u`, `v`, `f`, `m`), and clear `Position (v)` + `Nature and size` descriptions inside a polite `role="status"` live region.

---

## 5. Layout & Responsive Principles

- **Containment:** Centered container capped at `1440px` (`max-width: 1440px`) so gutters expand gracefully up to `1920px` without stretching the optical bench uncontrollably.
- **Horizontal Safety:** `overflow-x: clip` on both `html` and `body`; `minmax(0, 1fr)` on all grid tracks; `min-width: 0` on flex children; zero `100vw` declarations.
- **Responsive Collapse:** Two-column workbench (`320px minmax(0, 1fr)`) on desktop (`>= 1024px`), stacking cleanly to a single column on tablets and phones (`320px–1023px`) with `44×44px` touch targets throughout.

---

## 6. Motion & Interaction Philosophy

- **Composited Transitions Only:** Explicit `transition-property` naming only `background-color`, `border-color`, `color`, `transform`, and `opacity` — zero `transition: all` and zero layout-property transitions.
- **Timing:** `120ms` micro press (`scale(0.96)`), `180ms` hover/state color transitions using `cubic-bezier(0.2, 0, 0, 1)` ease-out.
- **Hover Gating:** All hover rules wrapped in `@media (hover: hover)` so touch taps never stick.
- **Reduced Motion:** Full `@media (prefers-reduced-motion: reduce)` rule collapsing all transitions and animations immediately.

---

## 7. Anti-Patterns (Banned)

- No purple-to-blue gradients or violet accents (`from-sky-400 to-indigo-400`, `#c084fc`, `indigo-*`).
- No neon glow shadows (`shadow-[0_0_15px_...]`).
- No `transition: all` or Tailwind CDN runtime bloat.
- No floating legend boxes colliding with optical rays.
- No emoji UI icons, no `Inter` font, no pure `#000000` background, no tracked-caps labels.
