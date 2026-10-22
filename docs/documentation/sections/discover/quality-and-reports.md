---
title: Quality and reports
description: Measure how accurate Discover is in your workspace and produce the assessment report.
sidebar_position: 8
---

# Quality and reports

Discover measures its own accuracy from your team's reviews. The **Quality** screen shows how often the detector is right (precision) and estimates how much it misses (recall). The **Assessment report** summarizes scope, coverage, results and what could not be seen, ready to print or save as PDF.

---

## Quality

Open **Discover** → **Measurement** → **Quality**.

<!-- screenshot: Quality screen with precision table and recall card -->

### Precision: how often the detector is right

The table is built from the decisions taken in **Findings**, one row per entity and detection level.

| Column | Description |
|---|---|
| **Entity** | The detected data type (RUT, Email, ...). |
| **Detection** | Pattern, Language model, Context, Pattern and context, or Own rule. |
| **Reviews** | Confirmed plus discarded findings. |
| **Confirmed** / **Discarded** | Review outcomes. |
| **Estimated precision** | Confirmed ÷ (confirmed + discarded). |
| **Most frequent discard reasons** | For example *Not personal data*, *Test data*. |

A figure is shown only once an entity has at least **30 reviews**; below that the row says **No figure**. Findings confirmed with *justified processing* count as hits. Manual labels do not appear, because there is no detector to measure.

> **Note:**
> If there are not enough reviews yet, use **Go review** to open Findings. Every confirm or discard fills in this screen.

### Recall: what the detector missed

Precision only covers what the detector flagged. To estimate what it did **not** flag, review a random sample of scanned columns that have no findings.

1. In **Recall: what the detector missed**, click **Build a random sample of columns without findings** (reviewer role or higher).
2. Enter the **Number of columns** (1–500, default 50) and optionally pick a connection, then click **Build sample**.
3. Click **Review** on the sample. For each column, only its location and table description are shown, never its values.
4. Answer **No personal data** or **Has personal data**. For the latter, pick a category and optionally describe what it contains, then **Save answer**. This also labels the column manually, so it enters the inventory.
5. When every column is answered, the sample is completed and counts in the estimate.

The card then shows:

- The share of columns without findings that hold personal data, with a 95 % (Wilson) interval.
- The estimated number of columns missed, out of all scanned columns without findings, with its range.
- How many reviewed columns the estimate is based on.

---

## Assessment report

The assessment report is a printable summary of the workspace. It contains only counts and metadata, never original values or masked examples.

### Open the report

1. Go to **Findings** and click **Export** (or **Export** on the By category screen).
2. Choose **Assessment report (PDF): scope, coverage, results and what could not be seen**.
3. Click **Export**. The report opens with the print dialog.
4. Choose **Save as PDF** in the print dialog, or print it. On the report screen you can also click **Print or save as PDF** at any time.

<!-- screenshot: Assessment report ready to print -->

### Report sections

| Section | Content |
|---|---|
| **Scope** | Number of repositories and scans, the date range, and the criteria version used for exposure, impact and priority. Shows who generated it and when. |
| **Coverage** | Per repository: units scanned against the total, coverage percentage and evaluation. |
| **Results** | Findings by class (personal, sensitive, health) and by status (confirmed, unreviewed, discarded), manual labels, repositories evaluated, and a priority table with exposure and impact per repository. |
| **What could not be seen** | Repositories not evaluated, units not scannable (permissions or encryption), units that could not be read or stopped at a read limit, scans that did not finish cleanly, and sensitive categories no detector can find that nobody labeled manually. |

---

## Other exports

From the same **Export** dialog in Findings you can also download the **Full inventory** and the **Summary by repository** as CSV or Excel. See [Findings and categories](./findings-and-categories#export).

---

## Related pages

- [Findings and categories](./findings-and-categories)
- [Compliance inventory](./compliance-inventory)
- [Impact assessments](./impact-assessments)
