---
title: "Datasets"
description: "How archived tables and scanned source tables appear in the Crestone Dataset catalog."
sidebar_position: 9
---

# Preserve in the Dataset catalog

Every table Preserve archives is registered in the Crestone **Datasets** catalog, next to the tables loaded by Move jobs. This lets you find archived tables, see their structure and know which archive and which date they belong to, without opening Preserve.

---

## Archived tables

As each table of an extraction is reconciled, Preserve saves it in the Dataset catalog. This always happens: there is no option to turn it off. Tables that failed are not registered.

Each archived table appears with:

| Field | Meaning |
|---|---|
| **Origin** | **Preserve** (*Created by Preserve*). |
| **Connection** | The destination connection the archive was loaded into. |
| **Fields** | The columns of the archive table, including `_archive_code` and `_archived_at`. |
| **Archive** | The archive code, for example `ARC-ECC-PRD-2024-12`. |
| **Archived** | The archived date: when the source was read for this table. |
| **Extraction** | The extraction that archived it, for example `EXT-001`. |
| **Cut-off date** | The cut-off date of the archive. |
| **Jobs and nodes** | The Crestone job and node that loaded it. |

When missing rows are re-extracted later, the dataset keeps the archived date and extraction of the load that archived the table, not those of the re-extraction.

<!-- screenshot: Dataset detail of an archived table with Archive, Archived, Extraction and Cut-off date -->

---

## Not enabled for Analyze by default

An archived table starts **not enabled for Analyze**, like any new dataset. The **Dataset catalog** line of the wizard's **Confirm** step reminds you of this.

Chat over Preserve archives is planned for a later version. See [Querying the archive](./query.md).

---

## Source tables from the inventory

The scan of the source also feeds the catalog. When you open a table in the **Source inventory** and Preserve reads its fields from SAP, the source table's dataset is updated with:

- **Records in the source** (marked *estimated* when it comes from database statistics).
- **Size in the source** and **Indexes**.
- **Fields read**.

These values are marked **Measured by Preserve**. Inventory tables that already have a dataset link to it.

---

## Find archived tables

1. Open **Datasets** from the main Crestone sidebar.
2. Search by table name (for example `BKPF`). The **Origin** column shows **Preserve** for archived tables.
3. Open a dataset to see its archive, archived date and fields.

---

## Related pages

- [Archives](./archives.md)
- [Extractions](./extractions.md)
