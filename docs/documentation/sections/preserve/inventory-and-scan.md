---
title: "Inventory and scan"
description: "Scan an SAP or Oracle source, read the source inventory and choose the tables to archive."
sidebar_position: 3
---

# Source inventory and scan

The **Source inventory** lists everything the source has: tables, their classification, how many records each one holds and how much space it takes. It is the basis for choosing what to archive. You cannot start an extraction from a source that has not been scanned.

Open **Preserve** → **Source inventory**.

<!-- screenshot: Source inventory with the KPI row, filters and the table list -->

---

## Scan the source

1. Choose the **Source connection**. Only SAP and Oracle connections of the workspace are listed.
2. Click **Scan the source** (first scan) or **Scan again**.
3. A progress box shows **Scanning** with each step and how many tables it has done.

You can keep working while the scan runs. The previous inventory, if any, is kept until the new scan finishes. Click **Cancel** to stop it: *Scan cancelled. The previous inventory is kept.*

Scanning requires the permission to manage Preserve. See [Roles and permissions](./roles-and-permissions.md).

### What the scan reads

The scan **never reads business data**.

- **SAP**: it reads the ABAP dictionary over RFC: tables, type, delivery class and texts, data class, application component and the base tables of views. Record counts come from the database statistics, without counting; where the system has no statistics function, each table is counted. Size and indexes come from the database catalog.
- **Oracle**: it reads the database catalog with the connection's user. Schemas that Oracle maintains (SYS, SYSTEM and similar) are skipped. Tables without statistics are counted.

Fields, domain fixed values and indexes are not read up front: they are read from SAP the first time you open a table.

### Scan steps

| Step | What happens |
|---|---|
| **dictionary** | Tables, data class, texts, components and view base tables. |
| **statistics** | Estimated records, from the database statistics. |
| **counting** | Records per table, counted (only on systems without statistics). |
| **sizes** | Size and indexes of the tables with data. |
| **saving** | Saving the inventory. |

If something could not be obtained (for example sizes), the inventory shows it under **Not obtained in the last scan**.

### Scan age

The header shows **Last scan** with its date, duration and who ran it. When the scan is older than 30 days, Preserve warns *The scan is more than 30 days old*: record counts may have changed and there may be new tables. Scan again before extracting.

If the last scan failed, the previous inventory is kept. Check the connection in **Connections** and scan again.

---

## Read the inventory

The KPI row shows the **detected version** (for example ECC 6.0 or S/4HANA), the **dictionary objects**, **transparent tables**, **tables with data** and the **total volume**.

### Inventory columns

| Column | Meaning |
|---|---|
| **Table** | SAP table name (or `OWNER.TABLE` for Oracle). |
| **Description** | Text in the connection language. |
| **Component** | SAP application component (for example MM, SD, FI), from the dictionary. |
| **Type** | **Transparent**, **View** or **Cluster**. |
| **Delivery class** | **Application**, **Customizing**, **Temporary** or **System**. |
| **Data class** | **Master**, **Transactional**, **Customizing** or **Dictionary**. |
| **Fields** | Number of fields (once read). |
| **Records** | Estimated from database statistics, or counted. The exact count is taken when extracting and is the baseline for reconciliation. |
| **Size** | Size in the source database. |
| **Note** | The classification flag, if any. |

### Classification

Preserve classifies each table from the dictionary and flags those that need a decision:

| Flag | Rule | What it means |
|---|---|---|
| **View: not extracted** | The table type is a view. | It has no data of its own. Extract the tables it reads instead. Views are never extracted. |
| **Technical** | Delivery class L (shown as **Temporary**). | System logs and temporary data: heavy and not useful for business questions. |
| **Code list** | Customizing tables, and domain fixed values (DD07L, DD07T). | Small support tables that give codes their texts. |
| **Operational** | In Preserve's curated list (for example stock tables such as MARD). | Changes with daily operations. It can be archived, but only SAP can tell its current state. |
| **Client Z table** | Name starts with Z or Y. | Custom development. Confirm with the business what it holds. |

### Table detail

Click a table to open its detail: component, type, delivery and data class, records (estimated or counted), size, the **Fields** (key, data type, length, decimals, reference field, fixed values) and the **Indexes**. The first time, Preserve reads the fields from SAP (*Reading the fields from SAP…*). The panel also says which rule classified the table. Use **Select** or **Remove from selection** from there.

---

## Choose the tables

1. Use **Search table or description**, **Component**, **Delivery class** and **Only with data** to narrow the list.
2. Tick the tables, or use **Select all N matching tables** in the header to tick every table the filters show.
3. Click **Use in a new extraction**. The wizard opens on the **Tables** step.

:::tip
Tables with zero records do not need to be extracted to keep their structure: Preserve creates them empty in the destination, with their columns. See [Extractions](./extractions.md).
:::

---

## Support tables

Many fields depend on small support tables to be read correctly: code lists such as T161 (with their text tables), **TCURX** to scale amounts per currency, and **DD07L/DD07T** for the texts of fixed values. Without them, an answer shows technical codes, or amounts with the wrong number of decimals.

When you select tables, the wizard checks which support tables they use and the selection lacks, and shows *Support tables missing* with **Add it** or **Add all N**. They weigh almost nothing. Fields are read from SAP up to 100 tables at a time; click **Check again** to go on with the rest.

---

## Related pages

- [Readiness and checks](./readiness-checks.md)
- [Extractions](./extractions.md)
