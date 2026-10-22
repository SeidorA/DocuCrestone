---
title: "Scans"
description: "Run, limit, schedule, follow and cancel Discover scans."
sidebar_position: 4
---

# Scans

A **scan** reads a selection of tables or files from one connection and looks for personal data. Open **Scans** in the Discover sidebar to launch scans, follow their progress, compare them and manage schedules.

Launching, cancelling and retrying scans, and managing schedules, require the **reviewer** role or higher.

---

## Launch a scan

1. Go to **Scans** and click **New scan**. The wizard has four steps.

### Step 1 — Connection

Choose a connection of the workspace. Databases, warehouses (**Warehouse** chip) and storage (**Storage** chip) are listed. Click **Next**.

### Step 2 — Scope

Choose what to read:

- **Databases and warehouses:** pick a schema (or dataset/namespace) and tick the tables.
- **Storage:** pick a container or folder and tick the files. Use **File name starts with** to filter by prefix.

Use **Search** to filter and **Include all listed** to select everything shown. Items with a lock cannot be read with the connection's current permissions; files of unsupported types are marked as out of scope.

> **Note:** If the table list of a connection is not available, type each table by hand (schema and table) and click **Add table**.

### Step 3 — Limits

Choose the read mode:

| Mode | What it reads | When to use it |
|---|---|---|
| **Sample (recommended)** | A random sample of rows per column (**Rows per column**: 50, 100 or 500). For documents: first, last and random pages (10 pages by default). | Regular inventory. Low impact on the source. |
| **Full table** / **Full file** | Every row of each table or file, in batches. | When a sample is not enough. Higher impact on the source. |

For a full read you must tick **I understand the impact and want to read full tables** (or files): reading full tables competes with other loads on the same source.

Then set the limits:

| Field | Options | Description |
|---|---|---|
| **Cap per table or file** | 5 min, 15 min | Maximum time reading one table or file. |
| **Bytes-read cap** | Sample: 50 KB, 2 GB (default), 10 GB, No cap. Full: 50 KB, 250 GB (default), No cap | Maximum data read per table or file. |
| **Max scan duration** | Sample: 1 h, 4 h. Full: 4 h, 8 h | Upper bound for the scan. |

The scan stops reading a table or file at the bytes cap or at the time limit (the shorter of the per-unit cap and the scan duration). That unit is reported as **partial** (*Stopped at the bytes cap* / *Stopped at the time limit*) and keeps the findings from what was read. A partial unit is not an error.

The **Estimated duration** and **Estimated read** tiles are approximations.

### Step 4 — Confirm

Review the summary: what will be read, where it is processed and what is stored (masked value, hash and metadata only). Under **When** you can also set a repetition (see [Scheduled scans](#scheduled-scans)).

Click **Launch scan** (or **Launch scan and schedule** if it repeats).

> **Note:** If the detector is not available, the button reads **Queue scan**: the scan is queued and starts on its own when the detector is back.

<!-- screenshot: New scan wizard, Limits step -->

---

## Follow a scan

The **Scans** list shows every scan with **Scan** (code, for example `ESC-0001`), **Scope**, **Connection**, **Status**, **Progress**, **Start** and **Duration**. Scheduled runs are marked **Scheduled run**; manual ones show who launched them. The list refreshes on its own while a scan is running.

<!-- screenshot: Scans list with a running scan -->

### Status

| Status | Meaning |
|---|---|
| **Queued** | Waiting to start. |
| **Running** | Reading tables or files. |
| **On hold · detector unavailable** | The detector stopped responding. The scan pauses without losing work and resumes on its own. If the detector does not return within 10 minutes (default), the remaining units are marked unread. |
| **Complete** | Finished. |
| **Complete with errors** | Finished, but some tables or files could not be read. |
| **Failed** | No unit could be scanned. |
| **Cancelled** | Stopped by a user. |

Click a scan to open its detail: progress and the result of each unit (**Read**, **No findings**, **Not scannable**, **Could not read**, **Out of scope**, with details such as rows read and findings). See [Repositories and sources](./repositories-and-sources#not-scannable-and-other-unit-results) for the meaning of each result.

### Retry a unit

When a scan is finished, a unit with **Could not read** shows a **Retry** button. Only that table or file is read again.

### Compare with the previous scan

In the scan detail, click **Compare with previous scan** to see what is new, changed or gone since the latest finished scan of the same connection. "Gone" only means it was not detected this time (a sample may explain it); it does not confirm deletion.

### Cancel a scan

In the scan detail, click **Cancel scan**. You can cancel queued, running or on-hold scans. The scan stops between tables; units already read keep their findings.

---

## Scheduled scans

A schedule repeats a scan with the same connection, scope and limits.

### Create a schedule

1. Configure a scan in the **New scan** wizard.
2. In the **Confirm** step, under **When**, choose **Repeat**:

| Option | Settings |
|---|---|
| **Does not repeat** | One-off scan. |
| **Daily** | **Time**. |
| **Weekly** | **Day of the week** and **Time**. |
| **Monthly** | **Day of the month** (1–28) and **Time**. |
| **Custom (cron)** | A 5-field **Cron expression**, for example `0 2 * * 1-5`. |

3. Click **Launch scan and schedule**.

> **Note:** A scan can run at most **once an hour**. A run is skipped if the previous run of the same schedule is still queued, running or on hold.

### Manage schedules

The schedule list on **Scans** shows **Connection**, **Scope**, **Repeats**, **Next run**, **Last run** and **Status** (**Active** / **Paused**).

- **Pause** / **Resume:** stop or restart future runs.
- **Edit:** change the repetition (the connection cannot change).
- **Delete:** removes the schedule. Past scans are kept.

Each run can raise alerts (new personal data, new sensitive category, failed or on-hold scans). See [Alerts](./alerts).

---

## Good practices

- Start with **Sample** scans and use **Full** reads only where a sample is not conclusive.
- Schedule heavy scans outside the source's busy hours.
- Rescan after changing detection rules, so findings reflect the new rules.
