---
title: "Getting started"
description: "Discover roles and access, and a walkthrough of your first scan."
sidebar_position: 2
---

# Getting started with Discover

This page explains who can do what in Discover and walks you through your first scan, from choosing a connection to reviewing the results.

---

## Roles and access

Discover works **per workspace**: you only see the workspaces where you are an active member, and only their connections, scans and findings.

Inside a workspace, each member has a Discover role. Roles are cumulative: each one can do everything the previous one can.

| Role | What it can do |
|---|---|
| **viewer** | Reads everything; cannot change anything. Can export rules. |
| **reviewer** | Also launches, cancels and retries scans, manages scan schedules, reviews findings, adds manual labels, tests rules and edits impact assessments (drafts and sending them to review). |
| **admin** | Also manages detection rules, exposure criteria and factors, the compliance inventory, alert settings, approval of impact assessments, data subject search and access. |

- A member **without an assignment** is a **reviewer**.
- A tenant **superadmin** is always an **admin**.

Buttons your role cannot use are disabled; hover over them to see the role they require (for example *Requires the admin role*).

### Assign roles (Access screen)

Only admins see the **Access** entry.

1. In the Discover sidebar, under **Administration**, click **Access**.
2. In the **Members** table, find the member.
3. In the **Discover role** column, choose a role: **Default (reviewer)**, **viewer**, **reviewer** or **admin**.

The change is saved immediately (*Discover role updated.*). Superadmins appear as **admin (superadmin)** and cannot be changed.

<!-- screenshot: Access screen with the Members table -->

> **Note:** Roles apply to Discover only. Workspace membership itself is managed in Crestone **Settings** → **Workspace**.

---

## Before you start

- You need the **reviewer** or **admin** role to launch a scan.
- The workspace must have at least one supported connection (database, data warehouse or file storage). See [Repositories and sources](./repositories-and-sources).
- The connection user needs **read permission** on the tables or files you want to scan.

---

## Your first scan

### 1. Open Scans

1. In the main Crestone sidebar, under **Discover**, click **Findings**.
2. Check the workspace selector at the bottom of the Discover sidebar.
3. Click **Scans** and then **New scan**.

### 2. Choose the connection

Select one of the workspace connections. Each one shows its type (for example **Warehouse** or **Storage**). Click **Next**.

### 3. Choose the scope

Select the tables (databases and warehouses) or files (storage) to read. Use **Search** or **File name starts with** to narrow the list, or **Include all listed**. Items with a lock cannot be read with the connection's current permissions. Click **Next**.

### 4. Set the limits

Keep **Sample (recommended)** for a first scan: it reads a random sample of rows per column and has low impact on the source. Review the estimates and click **Next**.

### 5. Confirm and launch

Review the summary and click **Launch scan**. The scan appears in the list with its progress.

<!-- screenshot: Scans list with a running scan -->

### 6. Review the results

When the scan is **Complete**:

1. Open **By category** to see which kinds of personal data were found.
2. Open **Findings** and confirm or dismiss each finding. See [Findings and categories](./findings-and-categories).
3. Open **By repository** to see the exposure and priority of the connection.

For all scan options, see [Scans](./scans).
