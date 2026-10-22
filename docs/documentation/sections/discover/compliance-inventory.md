---
title: "Compliance inventory"
description: "Keep an inventory of the personal data in your repositories, per country compliance profile (Chile: art. 49 c of Ley 21.719)."
sidebar_position: 9
---

# Compliance inventory

The **Compliance inventory** lists, per repository, which categories of personal data Discover found, plus the facts a scan cannot infer (purpose, legal basis, data subjects, and so on). It is built for a **compliance profile**: a country and regulation. The first profile is **Chile · Prevention model inventory (art. 49 c)**.

Open it from the sidebar: **Compliance › Compliance inventory**.

> **Note:** The inventory is a draft to support your compliance work. It is not legal advice. Have your data protection officer (DPO) or legal team review it before using it as an official record.

---

## 1. Legal context (Chile)

Ley 21.719, which amends Ley 19.628 and is in force from **1 December 2026**, encourages organizations to adopt a prevention model. Art. 49 c) asks that this model identify the type of information processed, the territorial scope, the categories of data or databases managed, and the characterization of the data subjects.

Discover fills the technical part from your scans and lets you declare the rest by hand. Other countries are added as new compliance profiles, each with its own fields and legal references.

The inventory never contains personal data values, in clear or masked form: only categories, entity types, counts and metadata.

---

## 2. What the inventory shows

The **Repositories** table has one row per repository that has scans, findings, manual labels, a connection profile or a treatment.

| Column | Content |
|---|---|
| **Repository** | Connection name and type. |
| **Categories (columns)** | Data categories found (Identification, Contact, Health, Financial, Other) with the number of open columns, plus any manual labels. |
| **Sensitive** | Sensitive categories found: Health, Minors, Financial, Sensitive. |
| **Volume** | Estimated volume of the repository. |
| **Last scan** | Date of the last scan, or **Never**. |
| **Treatment** | Manual fields declared for the repository; missing ones show **Not declared**. |
| **EIPD** | Impact assessment status, or the triggers that suggest one. See [Impact assessments](./impact-assessments). |

Dismissed findings are not counted.

<!-- screenshot: Compliance inventory page with the Repositories table -->

---

## 3. Declare the treatment of a repository

A **treatment** holds the fields the scan cannot infer. There is one treatment per repository and workspace; the impact assessment uses the same treatment.

Fields in the Chile profile:

| Field | Type | Legal reference |
|---|---|---|
| **Territorial scope** | Multiple choice: Chile (national), Specific regions of Chile, Other countries (international transfer) | Art. 49 c) |
| **Data subjects** | Multiple choice: Customers, Employees, Suppliers, Job applicants, Minors, Other | Art. 49 c) |
| **Purpose** | Text, up to 1000 characters | Art. 14 a) |
| **Legal basis** | One of: Consent of the data subject, Performance of a contract, Legal obligation, Legitimate interest, Vital interest, Public function | Arts. 12, 13 and 14 a) |
| **Internal owner** | Text, up to 150 characters | Art. 49 c) |

To declare or change it:

1. In the **Repositories** table, select **Edit** on the repository row.
2. Fill in the fields. Leave a field as **Not declared** if it does not apply yet.
3. Enter a **Reason for the change** (required, up to 500 characters).
4. Select **Save new version**.

Each save creates a new treatment version with the full set of fields. Previous versions remain visible in the panel's history.

---

## 4. Record the data protection officer

The data protection officer (Arts. 49 a) and 50) is recorded once per tenant and shared by all workspaces.

1. In the **Data protection officer** box, select **Record** (or **Change** if one already exists).
2. Enter **Name**, **Email** and **Appointment date** (cannot be in the future).
3. Select **Save**.

Every change is kept as a new version.

---

## 5. Versions and changes

Discover stores a new inventory **version** only when its content changes:

| Trigger | When |
|---|---|
| **After a scan** | A scan finished and changed the inventory. |
| **After an edit** | A treatment or the DPO was saved. |
| **On refresh** | The inventory was opened and something had changed. |

The **Changes** box lists what changed since the previous version, for example a new repository, a category added or removed, a new sensitive category, new or removed entity types, volume changes, a changed treatment field or a new DPO. For changed treatment fields only the field name is shown, not its text.

To view an older version, pick it in the **Inventory version** selector. Select **Current version** to go back. Older versions are read-only; open the current version to edit.

---

## 6. Export

Use the buttons at the top of the page:

| Button | Output |
|---|---|
| **Excel** | `.xlsx` workbook. |
| **CSV** | `.csv` file. |
| **Print or save as PDF** | Printable view; use your browser's "Save as PDF". |

Exports include the date, the inventory version and the DPO, and contain no personal data values.

---

## 7. Who can do what

| Action | Minimum Discover role |
|---|---|
| View the inventory, versions and exports | Viewer |
| Edit treatments, record the DPO, change the compliance profile | Admin |

If your role does not allow editing, the **Edit** buttons are disabled.
