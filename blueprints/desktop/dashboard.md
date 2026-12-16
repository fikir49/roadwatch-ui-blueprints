# RoadWatch Dashboard Blueprint

## Document Information

| Field | Value |
|---|---|
| Screen name | Dashboard |
| Blueprint ID | RW-UI-001 |
| Version | 1.0 |
| Status | Draft — system data and authorization dependencies unresolved |
| Platform | Desktop web application |
| Primary reference size | 1440 × 900 |
| Additional reference size | 1280 × 800 |
| Related requirements | System design and requirements-analysis references not yet available |
| Last updated | 2026-12-16 |

## 1. Purpose and Scope

### 1.1 Purpose

Provide an at-a-glance view of confirmed RoadWatch recorded-video processing activity, available vehicle-detection information, congestion estimates and suspected incidents requiring human review. The dashboard is an entry point to the documented upload and processing-results workflows; it does not replace their detailed screens.

### 1.2 Intended users

System actors, user roles and access permissions have not been confirmed in the reviewed project documentation. Do not assign access to this screen or its actions to an invented role. Resolve authorization and information visibility from the reviewed system design and requirements analysis.

### 1.3 Scope

This screen includes:

- Four primary operational metrics.
- Vehicle detections over time as the primary visualization.
- A congestion-classification distribution only when supported by actual system categories and aggregated data; otherwise, an unavailable state.
- A recent processing-jobs table.
- A separate attention area for suspected incidents and failed processing jobs.
- The primary actions **Upload Video** and **View Processing Results**.

The initial implementation baseline is recorded-video upload and processing. This screen does not imply operational live CCTV feeds, external enforcement integrations, or any capability not confirmed by system requirements.

## 2. Functional Specification

| Function | Description | Authorized role | Expected result |
|---|---|---|---|
| Upload Video | Open the existing recorded-video upload workflow. Do not invent a route or upload behavior here. | Unresolved; follow confirmed system authorization. | The user reaches the supported upload workflow. |
| View Processing Results | Open the existing processing-results workflow. Do not invent a route or result behavior here. | Unresolved; follow confirmed system authorization. | The user reaches available processing results. |
| Inspect recent jobs | Review the recent processing jobs returned by the system. | Unresolved; follow confirmed system authorization. | The user can distinguish available job states and open details only where supported. |
| Review attention items | Identify suspected incidents awaiting human review and failed processing jobs from confirmed system states. | Unresolved; follow confirmed system authorization. | The user can follow supported review or recovery paths; no decision or enforcement action is implied by the dashboard. |

Do not imply that AI-generated suspicion is a final human decision. Do not expose actions or information contrary to confirmed authorization rules.

## 3. Data Specification

No system data schema, API contract, confirmed aggregation rules or backend status vocabulary is available in the reviewed repository. The data descriptions below are requirements for truthful presentation, not claims about existing endpoints or fields.

| Dashboard content | Required meaning and source | Display behavior |
|---|---|---|
| Vehicles detected | Actual vehicle-detection results and a defined aggregation window from the processing system. The unit, time basis and aggregation remain to be confirmed. | Show a value only when the system supplies a valid aggregate and its context. Otherwise show an unavailable or empty state; never substitute invented counts. |
| Congestion estimates | Actual congestion estimates with a defined aggregation window and supported meaning. | Show a value only when its source and aggregation are confirmed; otherwise show an unavailable or empty state. |
| Processing jobs | Actual jobs returned by the processing system. Field names and ordering are not confirmed. | Show only fields the system supplies and whose meanings are documented. |
| Suspected incidents awaiting human review | Actual suspected-incident records mapped to a confirmed review state. | Count and list only when the system provides a defined review state and supports this aggregation. Do not present suspicion as a confirmed incident or enforcement outcome. |
| Vehicle detections over time | Actual detection results with timestamps and a defined time basis. | Plot only valid system results. Identify the time period and units from confirmed source metadata; do not invent a time range, series or trend. |
| Congestion classification distribution | Actual classifications, supported categories and a defined aggregation. | Render the distribution only if all three are supported. Otherwise render the unavailable state defined in Section 4. |
| Failed processing jobs | Actual processing jobs mapped to a confirmed failure state. | Separate from suspected incidents in the attention area. Include only if failure status is confirmed by the system. |

### Chart and table content

- **Vehicle detections over time:** Chart title is “Vehicle detections over time.” The horizontal axis uses timestamps from the confirmed source time basis; the vertical axis uses the source-provided detection count and unit. Show a legend only when multiple supported series exist. Do not select an arbitrary time window or add a filter.
- **Congestion distribution:** If supported, identify the categories using the system's confirmed names and show the actual aggregation unit. Do not create labels or a legend for undocumented categories.
- **Metric tiles:** Keep the requested metric labels exactly as specified in Section 1.3. Show a numeric value, unit and time context only when supplied or confirmed by the system. Do not add comparisons, trends or secondary statistics without a documented source.
- **Recent processing jobs:** Use these columns, in order, when their source fields are supported: Video / job, Status, Progress, Started, Completed. The Video / job cell may contain the job identifier and associated video; use system-provided identifiers and names. The Progress column is included only when meaningful progress is reported; otherwise omit it rather than showing an invented percentage. Omit unsupported timestamp columns, and format supplied timestamps consistently as described in `design-system/components.md`, Section 8. Use the source's confirmed newest-first ordering; its timestamp basis remains to be confirmed.
- **Attention items:** Identify each item by the actual record fields and confirmed review/failure state supplied by the system. Do not invent incident categories, job failure reasons or event times.

### Data authenticity

- Production values and records must come only from actual system output.
- Do not invent operational statistics, AI results, processing progress, timestamps, categories or integrations.
- Use a progress value only when the system reports a meaningful measurable value; otherwise use an indeterminate activity state as specified in `design-system/components.md` and `design-system/interaction-guidelines.md`.
- If a Figma prototype requires illustrative records, visibly label the affected content **Sample data**. Do not present sample content as actual output.
- An empty result is valid only after the relevant source has loaded successfully and confirmed that there are zero matching records. A failed or unavailable source must not appear as zero.

## 4. Layout and Visual Specification

### 4.1 Application shell

Use the existing RoadWatch application shell: primary navigation sidebar, top-level page header and main content area. Mark Dashboard as the active destination. Do not redesign or duplicate shell navigation in this blueprint. See `design-system/foundations.md`, Section 3; `design-system/components.md`, Section 4; and `design-system/spacing-and-layout.md`, Section 4.

### 4.2 Content hierarchy

1. Page heading **Dashboard** and the two primary actions.
2. Four operational metrics: Vehicles detected, Congestion estimates, Processing jobs, and Suspected incidents awaiting human review.
3. Vehicle detections over time, the primary visualization.
4. Congestion classification distribution, only if its data prerequisites are met; otherwise an unavailable state.
5. Recent processing jobs.
6. Attention area with distinct suspected-incident and failed-processing-job sections.

The attention area must remain visually distinct from the main trend visualization without using excessive cards, nested containers or decorative borders. Follow the task-first hierarchy and avoid unnecessary card nesting described in `design-system/foundations.md`, Sections 4–6, and `design-system/components.md`, Sections 7–8 and 14.

### 4.3 Screen composition

Use the following screen-specific placement on the existing desktop grid. These are Dashboard layout choices, not new global layout rules.

| Region | Placement in the 12-column content grid | Alignment and content |
|---|---|---|
| Page header | Full width | “Dashboard” aligned left; **Upload Video** and **View Processing Results** aligned right on the same row. Keep the header above all dashboard data. |
| Metrics | Four equal tiles, each 3 columns, across one row | Keep all four metric labels and values aligned consistently. The metric row follows the page header. |
| Visualization row | Vehicle detections: 8 columns; congestion distribution: 4 columns | Place the primary time-series visualization on the left. Keep the conditional congestion distribution on the right, in the same position when showing its unavailable state. |
| Operations row | Recent processing jobs: 8 columns; attention area: 4 columns | Place the jobs table on the left. Place the attention area on the right, with suspected incidents and failed processing jobs in separate vertically ordered subsections. |

Use 24 px initial page padding and 24 px grid/section gaps, reusing `space-6` from `design-system/spacing-and-layout.md`, Sections 3 and 10. Keep the page header and metric row aligned to the same content edges. Use the existing component padding guidance; do not assign fixed card or chart heights where the system does not define them. The standard sidebar width, header height and exact chart/table heights are not specified by the foundations and must not be invented as global values.

### 4.4 Reference-size behavior

**1440 × 900:** Use the existing desktop application shell and provisional grid guidance. Give the primary detections visualization sufficient width for legible time-series interpretation. Keep metrics, recent jobs and attention content scannable in the hierarchy above.

**1280 × 800:** Preserve the same region order, grid proportions and access to both primary actions. Use the existing compact desktop guidance to reduce unnecessary margins while retaining the 8/4 visualization and operations split where content remains legible. Allow the page to scroll vertically rather than hiding essential information. Keep any necessary horizontal overflow within the relevant table or panel, not the application shell.

Use the existing desktop grid guidance (up to 12 columns, with adaptive or reduced-column arrangements where appropriate) and shared spacing scale in `design-system/spacing-and-layout.md`, Sections 3, 9 and 10. Those values are initial design references, not final breakpoint or device-support approvals. Do not add a new breakpoint or fixed screen-specific dimensions in this blueprint.

### 4.5 Components

Reuse the initial component patterns documented in `design-system/components.md`:

- KPI cards for the four metrics.
- A chart/panel for detections over time and the conditional congestion distribution.
- A data table for recent processing jobs.
- Status indicators and separate attention sections.
- Shared page header and primary/secondary action buttons.

These are references to the existing component inventory, not approvals of final component visuals or variants. Follow the component state and data-authenticity rules in `design-system/components.md`; do not define new global components, token scales, radii, elevations or status enums here.

### 4.6 Color and typography

- Dark is the default theme. Use the existing Dark semantic tokens from `design-system/colors.md`, Section 3.
- Support Light using its existing semantic tokens from `design-system/colors.md`, Section 4.
- Preserve the same information hierarchy and status meanings across themes.
- Vibrant is an official theme direction, but its semantic surface, foreground, border and status combinations remain incomplete. Liquid Glass is a later visual refinement for this screen; do not independently apply glass treatments or imply that Vibrant rendering is validated. See `design-system/theme-system.md`, Sections 2–3, and `design-system/colors.md`, Section 6.
- Use the candidate Inter/system sans-serif stack and existing semantic hierarchy in `design-system/typography.md`, Sections 3–6. Typography values remain initial references and require validation.
- Use semantic status colors and pair status with text or another meaningful indicator. Do not introduce colors or assign colors to unsupported meanings.

## 5. Interaction Specification

### Primary actions

- **Upload Video:** Open the confirmed upload workflow. If that destination or permission is not available, surface the existing application-standard unavailable or authorization behavior; do not invent a workflow.
- **View Processing Results:** Open the confirmed processing-results workflow. Do not imply that results exist when none are available.

Both actions must have clear accessible names, keyboard focus visibility and immediate interaction feedback. Follow `design-system/components.md`, Section 5, and `design-system/interaction-guidelines.md`, Sections 4, 6 and 8.

### Data and navigation behavior

- Keep the dashboard on the Dashboard destination while the user reviews its content.
- Use only navigation destinations and routes confirmed by the application; preserve the shared shell.
- Do not add filters, date-range controls, sorting rules or drill-down destinations unless supported by confirmed requirements.
- A record may open details only when that destination and behavior exist in the implemented workflow.
- State changes must not rely on color alone and must provide visible keyboard focus.

## 6. Screen and Component States

State labels below follow the initial design vocabulary in `design-system/foundations.md`, Section 7, and `design-system/components.md`, Section 18. They are interface-design labels, not backend enums. Map them to actual system states only after the system design and data contracts are reviewed.

| State | Screen behavior |
|---|---|
| Loading | Preserve the page heading and action placement. Show loading feedback in each region whose data is loading; do not use placeholder numbers that could be mistaken for results. |
| Populated | Show only successfully retrieved, valid data with its confirmed units, time context and state labels. Keep the four metrics, primary chart, recent jobs and separate attention sections in the stated hierarchy. |
| Empty | When a source has loaded successfully and confirms no records, explain that the relevant section has no items. Do not conflate an empty list with unavailable data. |
| Warning | Show a warning only for a condition reported by the system and mapped to a confirmed meaning. Explain the affected data or action in text; do not invent a degraded condition. |
| Error | Clearly identify the section or operation that failed and provide a recovery action only when supported. Do not replace errors with zero values or successful-looking empty states. |
| Unavailable | For a metric, chart or source that is unsupported or unavailable, state that it cannot currently be shown. Distinguish unsupported data from a retrieval error and from a confirmed empty result. |

### Conditional congestion distribution

If supported categories, actual classification records and a valid aggregation are all confirmed, render the distribution with labels and accessible supporting information. Otherwise, keep the section in the layout and show: **Congestion distribution unavailable**. Do not substitute invented categories, percentages or a simulated chart.

### Attention area

Keep suspected incidents awaiting human review and failed processing jobs as separate groups. Populate each only from confirmed system records and state mappings. If a group has successfully loaded and has no matching records, show its empty state. If its data source is unavailable or errors, show that state rather than a zero count.

## 7. Accessibility

Follow `design-system/spacing-and-layout.md`, Section 15; `design-system/colors.md`, Section 10; `design-system/typography.md`, Section 10; and `design-system/interaction-guidelines.md`.

- Preserve clear reading order and meaningful section headings.
- Provide keyboard access and visible focus for actions, links and any interactive visualization or table controls.
- Do not communicate status, chart meaning or attention solely through color.
- Provide a text or tabular alternative for meaningful chart information.
- Maintain readable contrast in Dark and Light; actual theme contrast validation remains outstanding.
- Respect text scaling, zoom and reduced-motion preferences.
- Do not rely on hover for essential information or actions.

## 8. Theme Behavior

- **Dark:** Default presentation, using the existing graphite/slate semantic tokens.
- **Light:** Supported alternate presentation, using the existing Light semantic tokens and preserving the same structure and meaning.
- **Vibrant:** Preserve this screen's information architecture and behavior. Liquid Glass styling is deferred until the missing semantic tokens and component relationships are defined and validated; this blueprint does not specify those values or claim validation.

## 9. Technical Specification and Dependencies

This blueprint is framework-independent and does not define API contracts, backend enums, data-refresh behavior, job status mappings, congestion taxonomies or authorization rules.

Before implementation, confirm:

- Data sources and schemas for each metric, chart and table.
- Metric definitions, units, aggregation windows and timestamp basis.
- Whether congestion categories and distribution aggregation exist.
- The canonical processing-job states and which states count as failures.
- The definition and source of suspected incidents awaiting human review.
- Available destinations for Upload Video and View Processing Results.
- System actors, permissions and information-visibility requirements.
- Whether any dashboard records or metrics are sample, simulated or actual data.

If a dependency is not confirmed, represent the corresponding content as unavailable or leave it out of the populated state; do not infer a capability.

## 10. Design Review and Approval

| Review criterion | Result | Notes |
|---|---|---|
| Follows shared shell and design system | Pending | Foundation files are referenced; final visual review remains required. |
| Data accurately represented | Blocked | System data schema, sources and aggregation rules are not available in the reviewed repository. |
| Congestion distribution supported | Blocked | Categories and aggregation must be confirmed; use the unavailable state unless supported. |
| Operational states mapped | Blocked | Canonical backend states and mappings are not documented. |
| Authorization and destinations confirmed | Blocked | Actors, permissions and workflow routes are unresolved. |
| Responsive behavior at reference sizes | Pending | Validate at 1440 × 900 and 1280 × 800 without treating provisional breakpoints as approved. |
| Accessibility and theme rendering | Pending | Validate contrast, charts, focus and states in rendered designs. |

**Approval status:** Draft; not approved for implementation until blocked data, workflow and authorization dependencies are resolved.

**Review notes:** This blueprint defines a truthful screen structure and unavailable states without inventing operational output. The dashboard must not imply live CCTV capability.

## Change History

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-16 | Initial dashboard blueprint aligned to the existing RoadWatch design system. |
| 1.1 | 2026-12-16 | Clarified desktop region placement and data-dependent chart/table content for Figma review. |
