# RoadWatch Color System

**Document status:** Initial specification  
**Project:** RoadWatch — Traffic Intelligence System  
**Version:** 1.0

## 1. Purpose

This document defines the shared color palette and semantic color rules used throughout RoadWatch.

The color system must create a recognizable visual identity while maintaining readability, operational clarity, accessibility, and consistency across themes and devices.

All interface components should use semantic color tokens rather than independently selecting arbitrary colors.

## 2. Brand Color Palette

The following colors establish the initial RoadWatch identity.

| Token | Hex value | Purpose |
|---|---|---|
| Graphite | #171B24 | Primary dark background |
| Slate | #252D3A | Secondary dark surface |
| Electric Blue | #3978F6 | Primary brand accent |
| Cyan | #25B8C8 | Secondary accent |
| Cloud | #F4F6FA | Primary light background |
| White | #FFFFFF | Light surfaces and contrast |

Electric blue is the primary interactive accent. Cyan provides a complementary identity for selected visualizations and secondary highlights.

These colors must not be used indiscriminately. Their application must follow the semantic roles below.

## 3. Dark Theme

**Default application theme:** Dark.

| Semantic token | Initial value | Application |
|---|---|---|
| Background | #171B24 | Main application background |
| Surface primary | #252D3A | Primary panels |
| Surface secondary | #202733 | Secondary sections |
| Surface elevated | #303B4C | Dialogs and elevated panels |
| Text primary | #F4F6FA | Main content |
| Text secondary | #B7C1D0 | Supporting content |
| Text muted | #8995A7 | Less prominent information |
| Border default | #394557 | Panel and component boundaries |
| Border subtle | #303B4C | Low-emphasis separation |
| Accent primary | #3978F6 | Primary actions and active states |
| Accent secondary | #25B8C8 | Secondary highlights |

Dark surfaces should provide enough separation to establish visual hierarchy without creating excessive contrast between every component.

## 4. Light Theme

The light theme must be a complete design mode, not simply an inverted dark theme.

| Semantic token | Initial value | Application |
|---|---|---|
| Background | #F4F6FA | Main application background |
| Surface primary | #FFFFFF | Primary panels |
| Surface secondary | #EDF1F7 | Secondary sections |
| Surface elevated | #FFFFFF | Dialogs and floating panels |
| Text primary | #171B24 | Main content |
| Text secondary | #536174 | Supporting content |
| Text muted | #748196 | Less prominent information |
| Border default | #D9E0EA | Panel boundaries |
| Border subtle | #E8EDF4 | Low-emphasis separation |
| Accent primary | #2866DF | Primary actions and active states |
| Accent secondary | #087F91 | Secondary highlights |

The light theme must preserve the same hierarchy, interaction meanings, and brand character as the dark theme.

## 5. Semantic Status Colors

Status colors must have consistent meanings throughout the application.

| Status | Initial color | Meaning |
|---|---|---|
| Success | #2DAA72 | Completed or successful |
| Warning | #E5A33A | Attention required |
| Danger | #E05252 | Error or critical condition |
| Information | #3978F6 | Informational state |
| Neutral | #8995A7 | Inactive or unspecified |

Status colors must be paired with readable text, labels, or icons. Color alone must never communicate a critical operational state.

Both themes require appropriate foreground and background combinations for each status.

## 6. Navigation and Liquid Glass Colors

Liquid Glass is a signature visual treatment reserved primarily for the main navigation and selected high-value controls.

### Dark navigation

- Base material: translucent graphite.
- Glass surface: rgba(37, 45, 58, 0.78).
- Active indicator: electric blue with restrained transparency.
- Secondary highlights: cyan.
- Navigation text: primary and secondary text tokens.
- Border: subtle translucent light boundary.

### Light navigation

- Base material: translucent white.
- Glass surface: rgba(255, 255, 255, 0.78).
- Active indicator: electric blue.
- Secondary highlights: cyan.
- Navigation text: dark primary and secondary text tokens.
- Border: subtle translucent dark boundary.

### Glass treatment rules

- Use background blur only where supported.
- Preserve sufficient contrast against changing backgrounds.
- Use a subtle edge highlight to communicate the material.
- Avoid excessive glow and strong reflections.
- Keep navigation labels and icons readable.
- Provide a solid-surface fallback when backdrop filtering is unavailable or unsuitable.
- Avoid applying glass effects to every card, table, and content panel.

Glass appearance must adapt to both light and dark themes.

## 7. Visualization Colors

Data visualizations require a consistent but distinguishable palette.

Initial series palette:

- Electric Blue: #3978F6
- Cyan: #25B8C8
- Violet: #8B79E6
- Green: #2DAA72
- Amber: #E5A33A
- Coral: #E07862

Usage rules:

- Use consistent series colors across related reports.
- Do not use the same color for unrelated meanings in the same visualization.
- Maintain sufficient contrast against the chart background.
- Provide labels, legends, or additional visual distinctions.
- Avoid decorative gradients that make numerical interpretation difficult.

The final chart palette must undergo accessibility and contrast validation.

## 8. Interactive States

Every interactive component must use consistent color behavior.

### Default

Uses the component's normal semantic tokens.

### Hover

Provides a subtle visual indication that an element is interactive.

### Focus

Displays a clearly visible focus indicator, including for keyboard navigation.

### Active or selected

Uses the appropriate brand accent and a distinguishable visual treatment.

### Disabled

Uses reduced emphasis while preserving readable text and recognizable boundaries.

### Error

Uses the semantic danger color and communicates what requires correction.

### Loading

Maintains component identity while communicating that an operation is in progress.

No interaction state should rely exclusively on a subtle color change.

## 9. Customization

Users may switch between supported themes.

The initial theme options are:

- Dark.
- Light.
- System preference.

Navigation customization may later include:

- Expanded or collapsed desktop navigation.
- Alternative navigation density.
- Optional reduced visual effects.
- User-selected theme.

Customization must not change the semantic meaning of status colors or compromise accessibility.

## 10. Accessibility and Validation

All color combinations must be tested against WCAG contrast requirements.

Initial targets:

- Normal text: minimum contrast ratio of 4.5:1.
- Large text: minimum contrast ratio of 3:1.
- Meaningful interface components and graphical indicators: minimum contrast ratio of 3:1 against adjacent colors.

Validation must cover:

- Dark and light themes.
- Text and icons.
- Buttons and inputs.
- Navigation states.
- Glass surfaces over different backgrounds.
- Status indicators.
- Data visualizations.

Transparency, blur, and gradients must be evaluated in their actual rendered context.

The initial hexadecimal values are design tokens, not proof of accessibility compliance. Values may be adjusted following contrast testing.

## 11. Implementation Rules

- Store color values as centralized design tokens.
- Use semantic variables in component styles.
- Avoid hardcoding individual colors across unrelated components.
- Support theme changes without duplicating entire component implementations.
- Keep glass effects optional and progressively enhanced.
- Ensure fallback surfaces remain usable.

**Design principle:** RoadWatch colors must be recognizable, purposeful, accessible, and consistent. Visual effects should reinforce information rather than compete with it.
