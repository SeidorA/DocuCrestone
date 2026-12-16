---
title: "Extractions"
description: "Start an extraction with the wizard, follow its progress, read the reconciliation and fix what did not arrive."
sidebar_position: 5
---

# Extractions

An **extraction** copies the selected tables from the source into the destination, reconciles each table by count and runs the dump checks in the destination. Each extraction creates a new archive, except a re-extraction of missing rows, which completes the archive it belongs to.

Open **Preserve** → **Extractions** to follow them, or click **New extraction** to start one. Starting an extraction requires the permission to manage Preserve.

---

## New extraction wizard

The wizard has four steps. Use **Next** and **Back** to move between them, and **Cancel** to leave.

### Step 1: Source

Choose the SAP or Oracle connection. Each card shows the detected version, or **Not scanned yet**. If there are none, add one in **Connections** first.

### Step 2: Tables

The step shows the tables you ticked in the source inventory, grouped by **Component**, with **Tables**, **Records** and **Size**. Click **Change in the inventory** to add or remove tables. Views are never extracted, even if selected.

Preserve warns about table types **before** extracting:

- **Support tables missing**: code lists, TCURX or DD07L/DD07T the selection uses. Click **Add it** or **Add all N**.
- **Operational tables** (*these tables change with daily operations*): archived, they show how things were at cut-off, not how they are today. Click **Extract anyway** to keep them, or **Don't extract this type** to remove them.
- **Technical tables (class L)**: system logs and temporary data. Click **Don't extract this type** to remove them.

Your decisions are recorded with the extraction (*extracted anyway* / *left out*) and shown on its detail.

If you are on a trial, this step also shows how many tables you have left. See [Limits and FAQ](./limits-and-faq.md).

### Step 3: Cut-off and destination

| Field | What to enter |
|---|---|
| **Cut-off date and time** | The date the archive represents, for example the go-live of the new system. It defaults to the end of the previous month. It is written on the archive and does not filter what is extracted. |
| **Destination** | Where the archive is loaded. The query dialect of that destination is shown below it. |
| **Query connection** | The connection that reads the archive: a read-only user on the same destination. **Same as the destination (not recommended)** reads with the user that loads, which can write. |

Tables and fields keep their SAP names in the destination (for example EKKO, NETPR). Amounts are scaled with each field's decimals from the SAP dictionary.

### Step 4: Confirm

Review the summary: **Source**, **Tables**, **Cut-off date**, **Destination**, **Queried with**, what happens **Afterwards** (table-by-table reconciliation and the seven dump checks) and the **Dataset catalog** entry. Below it:

- **How it runs**: the execution plan (see below).
- **Pre-extraction checks, from the inventory**. See [Readiness and checks](./readiness-checks.md).

Click **Start extraction**. Preserve shows *EXT-00N queued. Progress is shown in Extractions.* and opens it.

<!-- screenshot: Confirm step with the summary, How it runs and the pre-extraction checks -->

---

## Execution plan and parallelism

**How it runs** shows how the selection is extracted:

- **Tables and lanes**: for example *1,200 tables (12 groups of small tables) in 4 parallel lanes*.
- **Small tables are extracted in groups**: tables of up to 10,000 records are grouped, because each read has a fixed cost of several seconds.
- **Empty tables are not read**: they are created empty in the destination with their columns. If one has records by the time the extraction runs, it is extracted like the others.
- **In parallel**: the number of lanes. The default is marked **(recommended)**.
- A **duration** at the top. For SAP it is a lower bound, from the fixed cost of each read; data volume adds on top. For Oracle it is an estimate from the rows to read.

For SAP, there is one lane per **Parallel Extraction** slot configured for your organization (up to 16). Without slots, the lanes share one SAP connection, up to 4 at once. See [Parallel Extraction](../Settings/parallelExtraction.md). For Oracle, each lane is one connection to the database, up to 8.

Biggest tables start first and each lane runs one job after another. Very large tables are read in key ranges, one part at a time.

---

## How it runs in Crestone

Preserve does not move data itself: it creates ordinary Crestone **jobs** and runs them with the same engine as **Run job**. A job is a set of Crestone nodes; Preserve speaks only of jobs. The jobs are named like `Preserve EXT-001 · tables 0001` and their executions appear in [Monitor](../monitor.md).

These jobs, and the nodes inside them, are marked as part of a Preserve archive. If you edit or delete one in **Jobs** or **Nodes**, Crestone asks for confirmation: *This is part of a Preserve archive. Changing it can break the archive.* Click **Cancel** to leave it as it is, or **Change it anyway**.

:::warning
Do not change or delete the jobs of an archive. They are the record of how the archive was loaded.
:::

---

## Follow the progress

The **Extractions** list shows each extraction with **Extraction**, **Archive**, **Scope**, **Status**, **Progress**, **Started** and **Duration**. Statuses:

| Status | Meaning |
|---|---|
| **Extracting** | Still running. |
| **Complete · matches** | Every table matches the source count. |
| **Complete · with differences** | Every table arrived, but at least one has fewer or more rows than the source. |
| **Failed** | At least one table failed. The archive cannot be queried until every table arrives. |
| **Stopped** | A user stopped it. What had arrived stays in the archive; the tables that didn't finish are **Stopped**. |

Select an extraction to see its tables: **Table**, **Left SAP**, **Arrived in the archive**, **Progress**, **Difference**, **Time** and **Result**, with a link to its **Job**. When a table has an error, the message appears under its row.

<!-- screenshot: Extraction detail with the reconciliation table -->

---

## Stop an extraction

A running extraction shows **Stop extraction** above its tables, for whoever can manage Preserve. After you confirm:

- No new job starts, and the jobs of the extraction that are running are cancelled. They show as cancelled in [Monitor](../monitor.md).
- The extraction ends as **Stopped** within a few seconds, and so do its tables that hadn't finished. A table whose data was already on its way is reconciled as usual.
- The tables that had arrived stay in the archive. The archive cannot be queried, as after a failed extraction.
- A stopped extraction does not start again when Crestone restarts.

If a table is being read in SAP when you stop, Crestone stops waiting for it, but the SAP work process goes on until its read ends (you can see it in SM50).

To extract the stopped tables, choose them in a new extraction.

## Pause and resume an extraction

Next to **Stop extraction**, a running extraction shows **Pause**, for whoever can manage Preserve. It needs no confirmation:

- As when you stop it, no new job starts and the running jobs are cancelled. No try again and no final retry starts while it is paused.
- The extraction shows as **Paused**, with who paused it. The tables that had finished stay as they are; those that hadn't wait as **Paused**.
- A paused extraction stays paused when Crestone restarts.

**Resume** runs only the paused tables again, each one from the start: what a cancelled job may have loaded is replaced, and the tables already in the archive don't run again. If the jobs the pause cancelled are still ending, Resume asks you to try again in a moment.

A paused extraction can also be stopped with **Stop extraction**.

## Reconciliation by count

As each table finishes, Preserve counts the table in the source at that moment and compares it with the rows in the archive. It uses the source count, not what the jobs say they delivered, so lost rows cannot hide.

| Result | Meaning |
|---|---|
| **Matches** | Same number of rows in the source and in the archive. |
| **Doesn't match** | The counts differ. When the archive is short, Preserve loads the table's keys from the source and lists the rows that did not arrive. |
| **Failed** | The table could not be extracted or loaded. |

Reconciliation proves that no rows are missing or duplicated. It does not compare the content of each value.

### Values left empty

Sometimes SAP stores a value that isn't of its field's type: a time field that holds `740`, or a packed number with damaged bytes. SAP itself can't show those values as a time or a number.

Preserve archives the table anyway. The value stays empty in the archive, and the table's row says which field, how many values, and an example. For example: *AETIM: 6 value(s) SAP has are not a valid time and were left empty, e.g. '740'.* The table still **Matches**, because every row arrived.

A packed number whose bytes are all zeros never held a value, so it stays empty without a note, like an initial date.

### Re-extract missing rows

When rows are missing, the detail shows *N rows are missing* and the table **The N rows that didn't arrive**, with their key fields and a **Context** column (up to 1,000 rows per table are listed; the count says the rest).

Click **Re-extract the N rows**. Preserve starts a new extraction on the same archive (scope *Re-extraction of N rows*) that reads only those rows, not the whole table.

---

## When tables fail

1. Preserve retries failures that usually clear on their own (RFC and gateway errors) up to three times.
2. When every lane has ended, each failed table is retried **alone**, one at a time. If it fails again, its message ends with *Retried alone at the end and it failed again.*
3. If a table still failed, the extraction ends as **Failed** and shows *N of M tables failed.*

Read each failed table's message, fix the cause and start a new extraction. A new extraction creates a new archive; tables already archived do not count again against a trial. See [Troubleshooting](./troubleshooting.md).

---

## Related pages

- [Archives](./archives.md)
- [Datasets](./datasets.md)
- [Troubleshooting](./troubleshooting.md)
