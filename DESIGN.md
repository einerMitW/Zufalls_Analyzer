---
name: Terminal Blueprint
colors:
  surface: '#1f0f0d'
  surface-dim: '#1f0f0d'
  surface-bright: '#493431'
  surface-container-lowest: '#190a08'
  surface-container-low: '#281715'
  surface-container: '#2d1b18'
  surface-container-high: '#382522'
  surface-container-highest: '#44302d'
  on-surface: '#fbdbd6'
  on-surface-variant: '#e6bdb7'
  inverse-surface: '#fbdbd6'
  inverse-on-surface: '#3f2c29'
  outline: '#ac8883'
  outline-variant: '#5c403b'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690000'
  primary-container: '#da291c'
  on-primary-container: '#fff5f3'
  inverse-primary: '#be0f09'
  secondary: '#c8c6c6'
  on-secondary: '#303030'
  secondary-container: '#474747'
  on-secondary-container: '#b6b5b4'
  tertiary: '#a1c9ff'
  on-tertiary: '#00325a'
  tertiary-container: '#0074c8'
  on-tertiary-container: '#f5f7ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930001'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#d2e4ff'
  tertiary-fixed-dim: '#a1c9ff'
  on-tertiary-fixed: '#001c37'
  on-tertiary-fixed-variant: '#004880'
  background: '#1f0f0d'
  on-background: '#fbdbd6'
  surface-variant: '#44302d'
typography:
  display-2xl:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: -0.01em
  body-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Work Sans
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.1em
  label-micro:
    fontFamily: Work Sans
    fontSize: 10px
    fontWeight: '400'
    lineHeight: '1'
    letterSpacing: 0.05em
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  container-padding: 1.5rem
---

## Brand & Style
The brand identity is rooted in **Industrial Cyber-Brutalism**, evoking the aesthetic of high-stakes technical terminals, military interfaces, and architectural blueprints. It targets a technical audience that values precision, raw utility, and "under-the-hood" transparency.

The UI avoids soft decorative elements in favor of structural integrity. It utilizes a blueprint grid background, sharp borders, and mono-spaced technical metadata to create an atmosphere of a live system monitoring tool. The emotional response is one of focus, authority, and systematic control.

## Colors
The palette is dominated by **Ferrari Red (#DA291C)**, used as a high-visibility accent color for critical paths, interactive states, and structural dividers. This is set against a deep technical gray background.

- **Primary:** Ferrari Red is reserved for active selection, borders of primary cards, and status indicators.
- **Surface:** The background uses a custom "Blueprint" texture—a dark gray base (#303030) with a subtle 8px light-gray grid.
- **Neutral:** A range of grays from near-black (#0D0D0D) to muted light gray (#B0B0B0) provides hierarchy for secondary technical data and inactive states.

## Typography
The system uses a dual-font approach to balance readability with technical flair:
- **Manrope** is used for all headlines and body content. Its geometric nature fits the structural theme while remaining highly legible in dark modes. Headlines are consistently uppercase to reinforce the "terminal" feel.
- **Work Sans** is used exclusively for labels, metadata, and "system output." It is typically set at small sizes (10px-11px) with increased letter spacing and uppercase casing to mimic code comments and technical spec sheets.

## Layout & Spacing
The layout follows a **Fixed Technical Grid**. Content is housed within a central container that aligns with a blueprint-style background grid (8px increments). 

- **Grid Alignment:** Elements should snap to 8px intervals.
- **Section Dividers:** Sections are separated by heavy vertical accents (2px red border-left) and horizontal "trace lines" (1px muted gray lines).
- **Margins:** Large top-padding (32px+) is used to create "breathing room" for the fixed header, mimicking a HUD (Heads-Up Display).

## Elevation & Depth
Depth is created through **Structural Layering** rather than shadows:
- **Level 0:** The Blueprint Grid background.
- **Level 1:** Subject Cards and Header. These use a slightly lighter gray (#303030) or darker black (#121212) than the environment, but remain flat.
- **Level 2:** Modals and Locked Overlays. These use higher contrast borders and backdrop blurs/grayscale filters on underlying layers to simulate system state changes.
- **Depth Markers:** Technical indicators (e.g., vertical text specs in the bottom-left) sit on the lowest visual plane, often with reduced opacity (40%).

## Shapes
The shape language is strictly **Sharp and Angular**. 
- All containers, cards, and buttons use a 0px border radius to maintain the brutalist, industrial aesthetic.
- Occasional 2px rounding is permitted for "Terminal Access" buttons to provide a microscopic hint of interactively, but the default is sharp.
- Dividers use 1px or 2px stroke weights.

## Components
### Buttons
- **Primary:** Transparent background, 1px Ferrari Red border, red text. Label is 11px uppercase Work Sans.
- **Secondary/Ghost:** 1px Muted Outline (#666666) border. On hover, the border switches to Ferrari Red.
- **Terminal Style:** Integrated with icons, using 1px borders and high-contrast hover states (surface-container-highest).

### Cards (Subject Tiles)
- Background: #303030.
- Border: 1px Ferrari Red.
- Hover State: Increased brightness (110%) to suggest activation.

### Charts & HUDs
- Bar charts use a "Tank" metaphor: a background container (gray) with a fill level indicated by a top-border (red for active/highest, muted for others).

### Locked State
- Components in a locked state are desaturated (grayscale filter) and blurred (1px), overlaid with a high-contrast system message box featuring a lock icon.

### Metadata Labels
- Encased in "Code Tags": Small background blocks with muted borders, using 10px micro-typography.