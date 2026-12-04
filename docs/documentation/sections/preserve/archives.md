---
title: "Archives"
description: "Historical vaults: archive codes, the two archive dates, the Tables, Checks, Catalog and Extractions tabs, and the query connection."
sidebar_position: 6
---

# Archives (Historical vaults)

Each **archive** is a copy of the source frozen at a date. Open **Preserve** → **Historical vaults** to see every archive of the workspace.

<!-- screenshot: Historical vaults list with an archive selected and its tabs -->

---

## The archives list

| Column | Meaning |
|---|---|
| **Archive** | The archive code, for example `ARC-ECC-PRD-2024-12`. It is built from the source connection name and the cut-off month; a second archive with the same base gets `-2`, `-3`… |
| **Source** | The source connection and the detected version (for example *SAP ECC 6.0* or *S/4HANA*). |
| **Cut-off date** | The date written when the archive was created. |
| **Destination** | The platform and connection the archive was loaded into, and the connection it is read with: **Queried with** *connection*, or **Queried with the load connection** (not recommended). |
| **Volume** | Size in the source, and **tables · rows**. |
| **Status** | **Queryable**, or **Extracting N%**. |

Click an archive to open its tabs below the list. While it is still being extracted, only the **Extractions** tab has content: *This archive is still being extracted.*

---

## Cut-off date and archived date

Every archive has **two dates**, always shown together at the top of the Preserve screens and in the SAP transaction viewer:

| Date | Who sets it | Meaning |
|---|---|---|
| **Cut-off date** | You, in the wizard. | The date the archive represents, for example when the system was frozen. **It does not filter what was extracted.** |
| **Archived date** | Preserve. | When the tables were actually read from the source. If the tables were read on different days, it shows a range (from – to). |

Preserve always copies whole tables. If you read only the cut-off date, you could think the data is from that date, when it was actually read later. That is why both dates are always shown.

Each archive table in the destination also carries two extra columns: `_archive_code` (the archive code) and `_archived_at` (when the source was read for that table). A query straight against the destination can tell the date its data is true at.

:::note
A frozen archive is not "old": it is correct as of its archived date. Questions about the current state (open orders, current stock) are answered as of that date. Only SAP can tell how they are today.
:::

---

## Tables tab

Lists the archive tables with **Table**, **Description**, **Component**, **Data class**, **Records**, **In the archive** and **Reconciliation** (**Matches** or *N rows missing*).

The **In the archive** column says how each table can be used from an archive:

- **Servable**: answers questions about the past the same way it did in SAP.
- **Servable as of cut-off**: master data, shown as it was at the cut-off.
- **Not servable from an archive**: operational tables that change with daily operations. Their "current" state needs SAP; they can be queried as-of.

Code lists of the source that were not archived are listed at the end as **Not extracted** / **Not in the dump**, so you can add them in a later extraction. Click a table to open its fields.

Tables keep their SAP names in the destination. If the source connection is no longer available, the tab only lists the archived table names.

## Checks tab

The seven dump checks, before extracting and in the destination. See [Readiness and checks](./readiness-checks.md).

## Catalog tab (preview)

The catalog lists which archived tables the validated questions need, for the Analyze chat. It belongs to a later version and currently shows example content or *Waiting for validation*. The tables you can browse today are in the Dataset catalog. See [Datasets](./datasets.md).

## Extractions tab

The extractions of this archive: the first one and any re-extraction of missing rows. Click one to open it in **Extractions**. See [Extractions](./extractions.md).

---

## Where the archive is stored

Each archive gets its own schema in the destination, named after the archive code in lower case (for example `ARC-ECC-2026-10` becomes `arc_ecc_2026_10`).

- **PostgreSQL, SQL Server, Fabric SQL database and Fabric Warehouse**: one table per SAP table, typed from the SAP dictionary.
- **Fabric Lakehouse**: Delta tables in `Tables/` under the archive schema. The Lakehouse SQL analytics endpoint shows a new table about 40 seconds after it is written.

---

## The query connection

The **query connection** is the read-only user that SAP transactions (and, in later versions, the query grid and Analyze) use to read the archive. It is chosen in the wizard, in **Cut-off and destination**. It must be a connection of the same type as the destination, pointing to the same server and database with another user.

This lets one user load while another, read-only, queries: nothing that reads the archive from Crestone can modify it.

- **PostgreSQL**: Preserve grants the query user read access to the archive schema, including tables loaded later by re-extractions.
- **SQL Server and Fabric**: grant the read access yourself. See [Getting started](./getting-started.md).

### Change the query connection

The query connection of an existing archive can be changed, for example to move from the load user to a read-only user. On PostgreSQL, Preserve first grants the new user read access; if it cannot, the change is not made and the reason is shown. Changing it requires the permission to manage Preserve.

:::note
The **Historical vaults** screen does not have a button to change the query connection yet. Ask your Crestone administrator to change it.
:::

---

## Related pages

- [SAP transactions](./sap-transactions.md)
- [Querying the archive](./query.md)
- [Datasets](./datasets.md)
