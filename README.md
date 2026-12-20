# Automated Student Intervention Attendance System

**Griffith University | Industry capstone, 2026**  
**My role:** Business Analyst & Developer · **Delivery:** Client-accepted prototype (June 2026)

An end-to-end attendance collection and reporting solution that connects Microsoft Forms, Power Automate, Excel and Power BI. I independently developed the three automation workflows within a collaborative university capstone team and also developed the Power BI reporting dashboard.

## Business problem

Attendance at student intervention and engagement events was collected using fragmented manual or semi-digital processes. Inconsistent records and separate reporting inputs made it difficult to associate attendance with the correct event, consolidate participation data and report on engagement.

The solution standardises event creation and provides two attendance capture paths: QR-based student check-in and a manual fallback for organisers.

## System architecture

![System architecture showing event registration, dynamic QR generation, two attendance workflows, shared attendance storage and Power BI reporting](system-architecture.png)

Three event-driven Power Automate workflows connect the components:

| Workflow | Implementation |
| --- | --- |
| Event organiser | Retrieves event details, creates a timestamp-based Event ID, builds prefilled student and manual attendance links, constructs a QuickChart QR image URL, inserts an event record and emails the organiser. |
| QR attendance | Processes a submitted student form, retrieves registered events, compares Event IDs, enriches matching records and inserts an attendance row with `EntryType = QR`. |
| Manual attendance | Provides organiser-entered fallback processing; uses the same event lookup and shared attendance table with `EntryType = Manual`. |

[Read the technical workflow details and data model](technical-workflows.md).

## My individual contributions

- **Power Automate development:** Independently designed and implemented all three workflows, including dynamic expressions, prefilled URLs, external QR image URL generation, conditional Event ID validation, event metadata enrichment, Excel integration and email notification.
- **Business analysis:** Gathered and validated requirements, contributed to stakeholder discussions, mapped the attendance process and incorporated client feedback into the prototype.
- **Forms development:** Collaborated on event creation and attendance form implementation and refinement.
- **Power BI:** Developed attendance visualisations and interactive reporting, then refined the portfolio report with metric definitions and a dedicated insights and recommendations page.
- **Delivery:** Contributed to troubleshooting, demonstrations, documentation and handover within the project team.

## Technology stack

| Layer | Technology |
| --- | --- |
| Data collection | Microsoft Forms, university SSO for QR form access |
| Automation and transformation | Power Automate (Compose, expressions, loops, conditions, dynamic field mapping) |
| QR image generation | QuickChart QR endpoint |
| Data storage | Excel Online (Business) and Microsoft 365 storage |
| Notifications | Office 365 Outlook |
| Analytics | Power BI |

## Data model and analytics

Event records and attendance records are associated by Event ID. Both attendance capture methods populate the same attendance table, making it possible to analyse records by campus, event, time period and entry method.

The portfolio report contains an attendance overview, academic-period trends, and an insights and recommendations page. The insights page is a fixed demonstration-data snapshot, not a live, slicer-responsive set of recommendations.

### Demonstration dataset profile

The uploaded portfolio dataset includes seeded records. The figures below illustrate the analytical capability of the prototype, not verified university-wide performance or operational impact.

| Metric | Value |
| --- | ---: |
| Distinct registered event IDs | 327 |
| Attendance records | 4,046 |
| Distinct student email values | 1,010 |
| QR attendance records | 3,019 |
| Manual attendance records | 1,027 |
| QR adoption (share of attendance records) | 74.6% |

An attendance record represents a submitted attendance entry, not necessarily a unique person. Distinct email values are used as a proxy for distinct participants.

### Selected insights and recommendations

| Illustrative finding | Business implication and recommendation |
| --- | --- |
| **QR adoption:** 74.6% of records are QR-based, while 25.4% are manual. | Retain QR as the primary method and preserve the fallback; capture manual-entry reasons to assess accessibility and SSO issues. |
| **Event volume versus participation:** April 2026 recorded 235 attendance entries across 27 events, compared with 210 across 17 events in April 2025. This is a 29.5% reduction in attendance records per registered event (12.35 to 8.70), despite higher overall attendance. | Evaluate event scheduling, format and outreach before expanding event volume. |
| **Campus participation:** Gold Coast recorded 811 attendance entries (20.0% of the snapshot), followed by Mt Gravatt with 752. | Review event mix and capacity alongside raw participation totals before allocating resources. |
| **Repeat engagement:** 934 of 1,010 distinct email values are linked to more than one Event ID. | Track participation across events using privacy-approved, stable identifiers. |
| **Data quality:** Nine registered Event IDs have no attendance records; one attendance entry has no matching registered Event ID; there are 27 repeated email–event combinations beyond the first record. | Introduce reconciliation alerts, review repeated submissions and standardise campus and event metadata. |

The demonstration figures were calculated from the event and attendance spreadsheets. The original records are not included in this repository.

## Power BI Dashboard

### Attendance Overview

![Attendance Overview](dashboard-overview.png)

Provides an overview of registered events, attendance records,
distinct student email values, QR adoption and campus participation.

### Attendance Trends

![Attendance Trends](dashboard-trends.png)

Analyses monthly attendance, trimester trends and participation
across academic periods.

### Insights & Recommendations

![Insights and Recommendations](dashboard-insights.png)

Translates analytical findings into actionable recommendations
for event planning, attendance automation and data quality.

> Figures are derived from a demonstration dataset and do not
> represent verified university-wide performance.

## Testing and delivery

The team conducted unit, integration and user acceptance testing of event registration, QR and manual attendance collection, data storage, automated notifications and Power BI reporting.

The agreed deliverables—including forms, automation workflows, event and attendance databases, dashboard and user manual—were formally accepted by the client on **2 June 2026**.

This project demonstrates delivery of a working, client-accepted prototype. It does not assert a university-wide production rollout, measured time savings or improved student outcomes.

## Limitations and recommended improvements

- Timestamp-based Event IDs can collide if events are processed in the same second; use a collision-resistant identifier.
- The Excel lookup and iteration approach may need pagination or a more scalable storage design as record volumes grow.
- Matching Event IDs does not by itself prevent duplicate attendance or validate every student identity; add appropriate business validation and duplicate review.
- The external QR endpoint requires a privacy and dependency review because the attendance URL is encoded in the request.
- The manual fallback relies on organiser input accuracy, and Forms SSO does not automatically expose the student number.
- The reporting snapshot contains unmatched and repeated records that should be investigated rather than silently discarded.
- A future release could use SharePoint Lists or Dataverse, structured exception logging and refresh-aware insight measures after appropriate governance review.

## Repository scope

This repository is a portfolio case study, not an executable deployment of Griffith's live system. It includes a reconstructed system architecture and technical documentation. Actual student records, live forms and links, account identifiers, client correspondence, signed acceptance documents and university-specific flow packages are excluded.

Original project: NextGen Attendance team, Griffith University industry capstone. Individual contributions are described above.
