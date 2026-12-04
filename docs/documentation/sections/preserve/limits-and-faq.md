---
title: "Limits and FAQ"
description: "Preserve trial limits, volume limits and answers to common questions."
sidebar_position: 11
---

# Limits and FAQ

---

## Trial limits

Preserve can be tried before it is bought. The trial license has its own end date and a **cap on the number of tables** you can archive (3 tables in the standard trial).

- The cap counts the **distinct tables** your organization has sent to archive, per source system, over the **whole trial**, not per extraction.
- Re-extracting a table already archived does not count again.
- A table from a failed extraction, or from an archive deleted later, still counts.
- The **Tables** step of the wizard shows *N of M tables used in the Preserve trial*. If the selection adds more new tables than you have left, it shows *The trial archives up to M tables* and you cannot start the extraction until you remove some.

With Preserve bought there is no table cap.

---

## Volume and time limits

:::note
The volume and time limits of a Preserve license (for example the archived volume included, or the duration of the archiving project) are still being defined. This page will be updated when they are.
:::

What the product does today:

- Tables with more than one billion records are flagged in the checks as needing partitioning. They are not refused.
- Very large tables are read in key ranges, so a single table does not need to fit in one read.
- The duration shown in the plan before extracting is a lower bound for SAP: the real time depends on data volume, the number of Parallel Extraction slots and the destination.

---

## FAQ

### Does Preserve change anything in SAP?

No. Preserve only reads. It does not write, create objects or delete anything in the source.

### Can I archive only some columns or only some years?

No. Preserve copies whole tables, with all their fields and rows. You choose which tables to archive. The cut-off date does not filter rows. See [Archives](./archives.md).

### Does the cut-off date filter the data?

No. It is informative. The **Archived date** says when the data was actually read. See [Archives](./archives.md).

### Which SAP client is archived?

The client the source connection logs on to. To archive several clients, create one archive per client, each with a connection to that client.

### Do I need to scan again before every extraction?

Not always, but Preserve recommends it when the scan is more than 30 days old: counts may have changed and there may be new tables. See [Inventory and scan](./inventory-and-scan.md).

### Can I query the archive while it is still being extracted?

No. An archive becomes **Queryable** when every table has arrived. If any table failed, it stays not queryable. See [Extractions](./extractions.md).

### Some rows are missing. Do I have to extract the whole table again?

No. Click **Re-extract the N rows** on the extraction: only the missing rows are read again. See [Extractions](./extractions.md).

### Does reconciliation compare the values?

No. It compares row counts per table, in the source and in the archive. It proves no rows are missing or duplicated, not that every value is identical.

### Can I archive into Snowflake or Databricks?

Not yet. See the supported destinations in [Getting started](./getting-started.md).

### Can I edit the jobs and nodes Preserve created?

You can, after confirming, but you should not: changing them can break the archive. See [Extractions](./extractions.md).

### Who decides how long the archive is kept?

You do. The archive lives in your destination and stays there as long as you keep it. The **Retention policies** screen is still to be defined.

### Why does a transaction say "Answered in SAP"?

The archive lacks a table that the transaction needs. A transaction only reads the archive you selected, and each new extraction creates a new archive: include every table the transaction needs in the same extraction. See [SAP transactions](./sap-transactions.md).

### Can I chat with the archive in Analyze?

Not yet. It is planned for a later version. See [Querying the archive](./query.md).

---

## Related pages

- [Troubleshooting](./troubleshooting.md)
- [Roles and permissions](./roles-and-permissions.md)
