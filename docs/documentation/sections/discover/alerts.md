---
title: Discover alerts
description: Get notified when a Discover scan finds new personal data or needs attention.
sidebar_position: 7
---

# Discover alerts

Discover alerts tell you when a scan finds something new, such as personal data in a column that did not have it before, or when a scan needs attention. They are evaluated after every scan, manual or scheduled, and are separate from the job alerts in **Settings** (see [Alerts & Notifications](../Settings/alerts)).

Open **Discover** → **Scanning** → **Alerts**. The sidebar shows the number of unread alerts.

<!-- screenshot: Discover alerts list with severity chips -->

---

## Alert types

| Alert | When it is raised | Severity |
|---|---|---|
| **New personal data** | An entity appears on a column or file that the previous finished scan of that connection did not flag. | Medium |
| **New repository with personal data** | The first finished scan of a connection finds personal data. | High |
| **New sensitive category** | A category (health, minors, financial, sensitive) appears that the previous scan did not have. | High |
| **Scan failed** | A scan failed (High) or finished with errors (Medium). Lists the units that could not be read and why. | High / Medium |
| **Scan on hold** | The detector went down during the scan. | Medium |

At most one alert of each type is raised per scan.

> **Note:**
> Alerts list units, columns, entities, categories and counts. They never include a value, a masked example or a hash.

---

## Read alerts

1. Click an alert to expand its details (**Unit**, **Column**, **Entity**, **Category**, **Count**, **Reason**).
2. Click **Mark read** on an alert, or **Mark all read** at the top.

Any workspace member can read alerts and mark them read. The list shows the newest alerts first.

---

## Configure alerts

Requires the **admin** Discover role. Other members can see the settings but not change them.

1. In **Alert settings**, under **Alert me about**, tick the alert types you want.
2. Under **Channels**, choose **In the app** and/or **Email**.
3. If you choose **Email**, select at least one person in **Email recipients** (workspace members only).
4. Click **Save settings**.

By default every alert type is on, in-app alerts are on and email is off. Emails use your organization's SMTP settings. If in-app alerts are turned off, the alerts list stays empty.

> **Note:**
> Webhooks for SIEM and ticketing tools are planned for a later phase.

---

## Related pages

- [Scans](./scans)
- [Findings and categories](./findings-and-categories)
