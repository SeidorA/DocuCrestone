---
title: "Overview"
description: "What CRESTONE Discover is, the key concepts behind it and a map of its screens."
sidebar_position: 1
---

# CRESTONE Discover overview

**CRESTONE Discover** finds and classifies personal data (PII) in the systems Crestone already connects: databases, data warehouses and file storage. It helps your organization know **where** personal data lives, **what kind** it is and **how exposed** it is, so you can respond to data-protection regulation.

Discover is multi-country. Its initial focus is Chile's **Ley 21.719** (which reforms Ley 19.628 and is in force from **1 December 2026**), with detection for other countries delivered as additional rule sets and compliance profiles.

<!-- screenshot: Discover "By category" home screen -->

---

## Why Discover

Data-protection laws require organizations to know which personal data they process, where it is stored and how it is protected. Discover gives you:

- An **inventory** of candidate personal data per repository, table, column or file.
- A **review workflow** to confirm or dismiss each finding.
- **Exposure and priority** per repository, to decide what to remediate first.
- **Compliance outputs** such as the compliance inventory and impact assessments.

---

## Key concepts

| Concept | Description |
|---|---|
| **Repository** | A Crestone connection (for example a PostgreSQL database or an S3 bucket) seen from Discover. Discover has no connections of its own: it reuses the ones in the workspace. |
| **Scan** | A run that reads a selection of tables or files from one connection and looks for personal data. Scans can read a sample or the full content, and can repeat on a schedule. |
| **Unit** | One table or one file inside a scan. Each unit has its own result (read, no findings, not scannable, could not read). |
| **Finding** | A detected type of personal data (an *entity*, for example a Chilean RUT, an email or a phone number) in a column or file. Findings start as unreviewed until someone confirms or dismisses them. |
| **Category / class** | Findings are grouped into categories (Identification, Contact, Health, Financial, Other) and data classes (personal, sensitive, health). |
| **Rule set** | A package of detection rules, usually per country or domain (for example `cl-core` for Chile, `ar-core`, `es-core`, `us-core`, `global-core`, `fin-core`). See [Detection rules](./detection-rules). |
| **Evidence** | What Discover keeps to justify a finding: a **masked** example, a keyed hash and metadata (location, counts). |

### Evidence: actual values are never shown

Discover is designed so that the personal data it finds does not leave your network and is never shown in clear:

- Values are read and analyzed inside the customer network by a local detector. Optical character recognition (OCR) of images also runs locally; no external service is called.
- Only a **masked value**, a keyed hash (**HMAC-SHA256**) and metadata are stored. The hash lets Discover recognize the same value again without ever storing or displaying it.
- Values are never written to logs, exports, alerts or reports.

> **Note:** Because values are never kept, Discover cannot "show you the data". To look at a specific record you must use the source system itself, with its own permissions.

---

## How Discover fits with Crestone connections

Discover works on the connections you already created in **Management connection**. Credentials stay where they are; Discover only reads, always read-only, and with limits on rows, bytes and time. A connection becomes a **repository** in Discover once it has scans, findings or declared exposure factors.

See [Repositories and sources](./repositories-and-sources) for the supported connection types.

---

## Screen map

Open Discover from the main Crestone sidebar: under the **Discover** heading, click **Findings**. The Discover sidebar is organized as follows:

| Group | Entry | What you do there |
|---|---|---|
| **Inventory** | **By category** | Overview of candidate personal data by category and class. See [Findings and categories](./findings-and-categories). |
| | **By repository** | Exposure, impact and priority of each repository. See [Repositories and sources](./repositories-and-sources). |
| | **Findings** | Review findings one by one (the counter shows unreviewed findings). |
| **Scanning** | **Scans** | Launch, follow, schedule and compare scans. See [Scans](./scans). |
| | **Alerts** | In-app alerts about new personal data and scan problems. See [Alerts](./alerts). |
| | **Detection rules** | Rule sets and custom rules. See [Detection rules](./detection-rules). |
| **Measurement** | **Quality** | Precision and estimated recall of detection. See [Quality and reports](./quality-and-reports). |
| **Compliance** | **Compliance inventory** | Inventory of personal data per treatment. See [Compliance inventory](./compliance-inventory). |
| | **Impact assessments** | Draft and approve impact assessments. See [Impact assessments](./impact-assessments). |
| | **Data subject search** | Find where a person's identifier appears (admins only). See [Data subject search](./data-subject-search). |
| **Administration** | **Access** | Assign Discover roles (admins only). See [Getting started](./getting-started). |

The workspace selector at the bottom of the Discover sidebar switches between the workspaces where you are a member.
