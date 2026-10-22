---
title: "Impact assessments"
description: "Draft, review and approve a data protection impact assessment (EIPD) per repository (Chile: art. 15 ter of Ley 21.719)."
sidebar_position: 10
---

# Impact assessments

**Impact assessments** let you draft, review and approve a data protection impact assessment (EIPD, *evaluación de impacto en protección de datos*) for each repository. Discover pre-fills the technical section from your scans; your team adds purpose, legal basis, necessity, risks and mitigations.

Open it from the sidebar: **Compliance › Impact assessments**.

> **Note:** An assessment built in Discover is a draft. It is not legal advice. Validate it with your DPO or legal team before approval.

---

## 1. Legal context (Chile)

Art. 15 ter of Ley 19.628, as amended by Ley 21.719, requires an impact assessment before starting a processing operation that is likely to involve a high risk for data subjects' rights, because of its nature, scope, context or purposes.

Each assessment is linked to the same **treatment** as the [Compliance inventory](./compliance-inventory), so purpose, legal basis and owner are reused. Other countries are supported through their own compliance profile.

---

## 2. When an assessment is suggested

The **Repositories** table shows every repository in the inventory and, under **Suggested by**, the triggers it meets. Triggers are suggestions only: they never block anything.

| Trigger | Legal reference | Met when |
|---|---|---|
| **Sensitive data** | Art. 15 ter d) | The repository holds Health or Sensitive categories. |
| **Large-scale processing** | Art. 15 ter b) | The repository volume is at or above the large-scale threshold. |
| **Data of minors** | Art. 15 ter | The Minors category was found, or **Data subjects** in the treatment includes **Minors**. |

### Large-scale threshold

The **Large-scale threshold** box sets the volume (in TB) from which a repository counts as large-scale processing. The default is 1 TB. Admins can change it and select **Save**.

<!-- screenshot: Impact assessments page with Repositories table and trigger chips -->

---

## 3. Create a draft

1. In the **Repositories** table, select **Create draft** on the repository row. You can also do this from the **EIPD** column of the Compliance inventory.
2. The draft opens with purpose, legal basis and owner taken from the treatment.

Each repository can have only one assessment. If it already has one, select **Open**.

---

## 4. Fill in the assessment

The assessment page has:

- **Technical section · from the scan** — tables and files, columns, categories, sensitive categories, manual labels, volume, last scan, territorial scope and whether there is an international transfer. It updates live from the scans.
- **Assessment** — the fields people edit:

| Field | Limit |
|---|---|
| **Purpose** | Up to 2000 characters |
| **Legal basis** | One option from the profile, or **Not chosen** |
| **Necessity and proportionality** | Up to 2000 characters |
| **Owner of the assessment** | Up to 150 characters |
| **Risks and mitigations** | Up to 30 risks |

To add a risk:

1. Select **Add risk**.
2. Describe the **Risk** and set **Likelihood** and **Impact** from 1 (low) to 3 (high).
3. Enter the **Mitigation** and the **Mitigation owner**.

To save, enter a **Reason for the change** and select **Save new version**. Every save is kept as a version.

> **Note:** Only an assessment in **Draft** can be edited. Return or reopen it to change it.

### Risk matrix

The risk matrix places each risk by likelihood × impact and gives it a level:

| Likelihood × impact | Level |
|---|---|
| 6 or more | High |
| 3 to 5 | Medium |
| 1 or 2 | Low |

---

## 5. Workflow

**Draft → In review → Approved**

| Button | From → To | Minimum role |
|---|---|---|
| **Send to review** | Draft → In review | Reviewer |
| **Return to draft** | In review → Draft | Admin |
| **Approve** | In review → Approved | Admin |
| **Reopen** | Approved → Draft | Admin |

You can add an optional **Note** (up to 500 characters) to each transition. The history shows every transition with who made it and when.

**Send to review** and **Approve** require:

- **Purpose**
- **Legal basis**
- **Necessity and proportionality**
- at least one risk, each with a mitigation

When approved, Discover stores a copy of the technical section as it was at approval time.

---

## 6. To review after a rescan

After each finished scan, Discover checks approved assessments. If the repository now holds sensitive categories (Health, Minors, Financial or Sensitive) that were not present at approval, the assessment gets a **To review** chip and a history entry "Marked to review after a scan".

The status stays **Approved** until an admin selects **Reopen** to update the assessment.

---

## 7. Print or save as PDF

On the assessment page, select **Print or save as PDF** and use your browser's "Save as PDF". The printout contains categories, counts and metadata only, never personal data values.

---

## 8. Who can do what

| Action | Minimum Discover role |
|---|---|
| View assessments and suggestions | Viewer |
| Create a draft, edit a draft, **Send to review** | Reviewer |
| **Return to draft**, **Approve**, **Reopen**, change the large-scale threshold | Admin |
