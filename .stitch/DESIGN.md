# Design System: PVM Studio Cockpit — Panel de Pon & Pikiinya!

Synced from Stitch Design System `assets/586b469ad27f44cbb749d55edf137808` (`PVM Studio Cockpit`) for project `13555392236217033323`.

## 1. Visual Theme & Atmosphere
- **Aesthetic**: Studio-grade Sony PVM broadcast CRT arcade cabinet cockpit. Deep obsidian and charcoal chassis surfaces frame the vivid SNES puzzle boards without visual distraction, loud rainbow gradients, or neon bloom.
- **Tactile Cues**: Recessed CRT playfields and telemetry wells (`inset 0 2px 6px rgba(0, 0, 0, 0.75)`), crisp `1px` hairline structural borders (`#262B36`), and flat machined switch buttons with tactile `1px` active depression.

## 2. Color Palette & Roles
- **Deepest Chassis / Well** (`#0B0D10` / `#0C0E11`) — Outer canvas, recessed playfield background, telemetry & input wells.
- **Primary Surface** (`#111317` / `#12151B`) — Panels, sidebars, top console bar, and card chassis.
- **Elevated Surface** (`#181C24` / `#1E2023`) — Interactive switches, hover surfaces, modals, and secondary controls.
- **Hairline Border** (`#262B36`) — Precision `1px` dividers between cockpit zones, cards, and log rows.
- **Border Strong** (`#333946`) — Monitor bezel rims, focus rings, modal borders.
- **Primary Ink** (`#F3F4F6` / `#E2E2E6`) — Headlines, scores, active labels.
- **Secondary Ink** (`#9CA3AF`) — Descriptions, subtitles, inactive mode tabs.
- **Primary Accent — Arcade Amber** (`#F59E0B` / `#FFC174` highlight, `#0B0D10` on-accent ink) — Active game tab, active mode indicator, primary CTA (`SWAP`, `START ONLINE MATCH`, `Create Room`), high-emphasis readouts.
- **Secondary Accent — Calibration Cyan** (`#38BDF8` / `#7BD0FF`) — Pikiinya! theme highlight, opponent/rival indicators, live telemetry tags, P2 controls.
- **Danger / Alert** (`#F43F5E` / `#FFB4AB`) — Top-row stack warning, CPU pressure alert badge, error states.

## 3. Typography Rules
- **Display / Headings**: `Space Grotesk` (`500`, `600`, `700`), tight tracking (`-0.01em`).
- **UI Body**: `Geist` (`400`, `500`, `600`) for modal copy, rules, and descriptions.
- **Telemetry & Micro-Labels**: `JetBrains Mono` (`400`, `500`, `700`) with `font-variant-numeric: tabular-nums` enforced on all scores, timers, chain counters, and room codes.
- **Retro Micro Accent**: `Press Start 2P` optional only on compact arcade overlays if needed.

## 4. Component Stylings
- **Buttons**: Flat machined switches (`0.25rem`–`0.5rem` radius), `1px` border (`#262B36`), subtle `translateY(1px)` tactile press, `>= 36px` / `44px` comfortable targets on touch.
- **Mode Pills**: Clean understated tabs; active mode has crisp bottom/left border indicator + high-contrast accent ink (`WCAG 1.4.1` non-color indicator).
- **PVM Monitor Bezels**: Matte-dark `#141820` housing, `1px solid #303746`, recessed playfield screen well, slim integrated top header (`1P` / `2P` tag, rise progress bar, inline `UP` & `Pause` controls).
- **Modals**: Elevated `#14171F` card, `1px solid #303746`, `#0B0D10` recessed input wells transitioning to `#F59E0B` (or `#38BDF8`) on focus.

## 5. Layout Principles
- **Top Console Bar**: Single unified slim horizontal bar combining segmented Game Switcher, centered/balanced Mode Pill Strip, and right Utility Icon Dock.
- **Three-Zone Arcade Cockpit (`grid-template-columns: 272px minmax(0, 1fr) 268px` on `>= 1180px`)**:
  - **Left Telemetry Rail**: Rival/stage identity card + contextual VS/Online/Puzzle panel + 2x2 `tabular-nums` telemetry grid.
  - **Center Dual-Board Stage**: Side-by-side vertical boards inside recessed PVM CRT bezels, responsive aspect-ratio sizing fitting comfortably inside `100dvh` without clipping.
  - **Right Action & Feed Rail**: Match control bar (with collapsible touch D-Pad drawer on mobile/toggle), scrollable Combat/Andes log (`scrollbar-gutter: stable`, `overscroll-behavior: contain`), and compact legend/rules card.
- **Responsive Collapse**: Collapses to 2 columns on medium tablets (`>= 768px`) and single column below `768px` with zero horizontal scroll (`max-inline-size: 100%`).

## 6. Explicit Anti-Patterns
- No multi-color neon button gradients or glowing outer shadows.
- No pure black `#000000` outer canvas (use obsidian `#0B0D10`–`#111317`).
- No layout-shifting un-tabularized numbers or `100vw` horizontal overflow.
