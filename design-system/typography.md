# RoadWatch Typography System

**Project:** RoadWatch — Traffic Intelligence  
**Document version:** 0.1  
**Status:** Initial specification for design review

## 1. Purpose

This document establishes the typography rules for the RoadWatch application.

Typography must communicate information hierarchy, improve operational readability and maintain a consistent visual identity across desktop, laptop, tablet and smartphone experiences.

The system must work with both dark and light themes, including translucent Liquid Glass surfaces.

## 2. Typography Philosophy

RoadWatch typography should feel:

- Professional and contemporary.
- Precise without appearing mechanical.
- Highly readable during extended operational use.
- Consistent across data-heavy and general interface content.
- Visually refined without sacrificing information density.

Typography is a functional part of the operational interface, not merely decoration.

## 3. Typeface Selection

### Primary candidate: Inter

Inter is the initial candidate because of its strong screen readability, extensive weight range and suitability for data-oriented interfaces.

### Fallback strategy

Use a system sans-serif fallback when the primary font cannot load.

Recommended CSS stack:

`Inter, ui-sans-serif, system-ui, sans-serif`

The final font selection must be validated in the actual application before implementation approval.

## 4. Typography Scale

The following values are initial desktop reference specifications.

| Role | Size | Weight | Line height |
|---|---:|---:|---:|
| Display | 36 px | 700 | 44 px |
| Page title | 28 px | 650 | 36 px |
| Section heading | 20 px | 600 | 28 px |
| Card heading | 16 px | 600 | 24 px |
| Body large | 16 px | 400 | 24 px |
| Body default | 14 px | 400 | 20 px |
| Supporting text | 13 px | 400 | 18 px |
| Caption | 12 px | 400 | 16 px |
| Micro label | 11 px | 500 | 14 px |

The scale is a starting specification, not permission to use every size everywhere.

Avoid unnecessarily small text. Critical information must remain comfortably readable.

## 5. Typography Hierarchy

### Page titles
Identify the current operational destination clearly.

### Section headings
Separate meaningful content groups and establish scanning order.

### Card headings
Identify the purpose of individual dashboard cards and panels.

### Body text
Explain information, provide instructions and describe operational conditions.

### Labels
Identify fields, filters, table columns and controls.

### Supporting text
Provide secondary explanations, timestamps and contextual information.

Hierarchy should remain consistent across screens.

## 6. Operational Data Typography

RoadWatch contains information that users must interpret quickly.

Use tabular numerals for values that need vertical alignment, such as:

- Vehicle counts.
- Processing durations.
- Timestamps.
- Percentages.
- Performance metrics.

Use clear, consistent formatting for units and numerical precision.

Do not use decorative typography for critical operational values.

Alert titles must remain distinguishable from supporting descriptions.

Camera identifiers, connection states and processing statuses must be readable without relying on color alone.

## 7. Liquid Glass Compatibility

Typography must remain readable when displayed over translucent surfaces.

### Requirements

- Maintain sufficient foreground/background contrast.
- Avoid placing important text over visually complex or moving content.
- Use appropriate surface opacity and backdrop treatment.
- Preserve clear hierarchy between navigation labels and active destinations.
- Avoid thin font weights for essential labels.
- Ensure text remains readable when backdrop blur is unavailable.

Liquid Glass is a surface treatment, not a replacement for proper text contrast.

## 8. Theme Behavior

The same typography scale and hierarchy must be preserved across dark and light themes.

Text colors should use semantic tokens rather than individually assigned colors.

Primary text, secondary text, muted labels, disabled text and alert text must each have defined theme-aware values.

## 9. Responsive Typography

Typography must adapt to available space and reading context.

- Desktop: use the complete reference hierarchy.
- Laptop: preserve hierarchy while preventing unnecessary wrapping.
- Tablet: adapt headings and panel labels to available width.
- Smartphone: prioritize readability and concise content.

Responsive adjustments must not make critical operational information too small.

## 10. Accessibility

- Maintain adequate contrast.
- Do not communicate status through typography or color alone.
- Support browser and operating-system text scaling.
- Avoid long passages in all-uppercase text.
- Provide visible focus indicators for interactive elements.
- Avoid excessively thin font weights.
- Preserve readability over glass and translucent surfaces.

## 11. Implementation Guidelines

Typography should be implemented through reusable design tokens and shared text styles.

Avoid arbitrary per-screen font sizes and weights.

The design system should define semantic text roles so that components remain consistent across the application.

## 12. Validation and Approval

Before approval, validate typography in:

- Dashboard KPI cards.
- Camera monitoring panels.
- Video management tables.
- Incident review screens.
- Analytics charts.
- Navigation in both themes.
- Liquid Glass surfaces.
- Tablet and smartphone layouts.

**Current status:** Initial typography specification. Typeface, exact scale and responsive behavior require visual validation before final approval.

## 13. Change History

| Version | Status | Change |
|---|---|---|
| 0.1 | Draft | Established typography philosophy, candidate typeface and initial scale. |
