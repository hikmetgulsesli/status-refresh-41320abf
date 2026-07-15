---
name: Monolith Status
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#ffffff'
  on-tertiary: '#002e6a'
  tertiary-container: '#d8e2ff'
  on-tertiary-container: '#0060ce'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.08em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style

This design system is engineered for maximum operational clarity and technical reliability. It targets DevOps engineers, system administrators, and site reliability teams who require immediate, unambiguous data visualization during high-stakes monitoring.

The design style is **Functional Minimalism**—a utility-first aesthetic that prioritizes information density over decoration. It leverages a rigorous grid, subtle tonal layering, and a monochromatic foundation to ensure that when status colors appear, they carry significant visual weight. The emotional response is one of calm, professional control and architectural durability.

## Colors

The palette is optimized for dark mode to reduce eye strain during long monitoring sessions.

- **Primary:** Pure White (#FFFFFF). Used exclusively for high-priority text and critical iconography against the dark background.
- **Secondary (Success):** Emerald Green (#10B981). The signature "Reliability Green" used to indicate healthy systems and resolved incidents.
- **Neutral/Background:** Deep Slate (#0F172A). A cool-toned dark navy that provides better depth and legibility than pure black.
- **Accents:** 
    - **Warning:** Amber (#F59E0B) for degraded performance.
    - **Critical:** Rose (#F43F5E) for system outages.
    - **Info:** Blue (#3B82F6) for maintenance and updates.

Surface tiers are created using incremental shifts in the Slate palette, moving from the base (#0F172A) to surface-container (#1E293B).

## Typography

This design system utilizes **Inter** for all primary interface elements due to its exceptional legibility and tall x-height, which is critical for reading logs and metrics. 

For technical metadata, timestamps, and status codes, **JetBrains Mono** is employed. The monospaced nature of the label fonts ensures that fluctuating numerical data (like uptime percentages or latency) does not cause layout shifts and remains scannable.

Text contrast is strictly managed: `body-md` uses a secondary grey (#94A3B8) for secondary info, while headers and primary labels use high-contrast white.

## Layout & Spacing

The layout is built on a **12-column fluid grid** for desktop and a **4-column grid** for mobile. A strict 4px baseline shift is used to maintain a rhythmic vertical flow.

- **Dashboard Layout:** Utilizes a sidebar-navigation model. Content is organized into "Modules" (Cards) that occupy 3, 4, 6, or 12 columns depending on data complexity.
- **Information Density:** High. Margins are kept at a functional 16px to 24px to allow more data to fit "above the fold."
- **Reflow:** On mobile, the sidebar collapses into a bottom-bar or "hamburger" menu, and dashboard cards stack vertically to 100% width.

## Elevation & Depth

This design system eschews heavy shadows in favor of **Tonal Layering** and **Low-Contrast Outlines**.

1. **Level 0 (Background):** Base surface (#0F172A).
2. **Level 1 (Cards/Modules):** Raised surface (#1E293B) with a subtle 1px border (#334155). No shadow.
3. **Level 2 (Modals/Popovers):** Surface (#1E293B) with a sharp 4px ambient shadow (Black, 40% opacity) and a brighter border (#475569) to separate it from the card layer.

Depth is communicated through brightness: the closer an object is to the user, the lighter its background hex value becomes.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a clean, modern edge that feels structured and systematic rather than "bubbly."

- **Standard Buttons & Inputs:** 4px radius (0.25rem).
- **Cards & Larger Modules:** 8px radius (0.5rem).
- **Status Indicators (Pills):** Fully rounded (Pill-shaped) to distinguish them from interactive buttons.
- **Charts:** Bar charts and sparklines should have slight 2px rounding on top edges to prevent a "harsh" brutalist look while maintaining precision.

## Components

- **Buttons:** Primary buttons are Solid White with Slate-900 text. Secondary buttons are Ghost-style (1px border) with White text. Status-specific buttons (e.g., "Resolve") use the Success Green as a background only on hover.
- **Status Chips:** High-contrast background (low opacity) with bold text color. Example: Success chip is Green-500/20 background with Green-400 text.
- **Lists:** Data tables and lists use thin borders (#334155) for row separation. Hover states for rows use a subtle background shift to #1E293B.
- **Input Fields:** Darker background than the card surface (#0F172A), 1px border, 4px radius. Focus state uses a 2px Blue-500 outline.
- **Cards:** The primary container for metrics. Must include a `label-sm` header and a clear horizontal separator.
- **Uptime Bars:** A custom component consisting of vertical 2px wide bars. Color-coded by status (Green/Amber/Red) with a 1px gap between bars to represent time-slices.