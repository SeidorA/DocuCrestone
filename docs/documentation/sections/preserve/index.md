---
title: "Overview"
description: "What CRESTONE Preserve is, how an archive is built and a map of its screens."
sidebar_position: 1
---

# CRESTONE Preserve overview

**CRESTONE Preserve** archives a legacy SAP system (ECC or S/4HANA), or an Oracle database, before it is decommissioned. It copies the tables you choose into a destination on your own data platform, proves by count that every row arrived, and keeps the archive queryable. For SAP archives you can open the same SAP transactions you used before (FBL3N, VA03, ME2N and others) and get the same lists, read from the archive and verified against SAP.

<!-- screenshot: Preserve Overview screen with the Archives, Latest extraction and Dump checks boxes -->

---

## Why Preserve

When a legacy system is switched off, auditors, tax authorities and business users still need its history. Preserve gives you:

- An **archive in your own platform**, in open tables (PostgreSQL, SQL Server or Microsoft Fabric). You decide how long to keep it.
- **Proof that the archive is complete**: a row count per table, in the source and in the archive, with the missing rows listed when they differ.
- **SAP transactions over the archive**, with the same selection screen and output as in SAP.
- **Clear dates**: every archive shows its cut-off date and its archived date, so nobody reads frozen data as if it were current.

---

## Key concepts

| Concept | Description |
|---|---|
| **Source** | The SAP or Oracle connection of the workspace that is archived. Preserve uses the connections you already have in **Connections** and never asks for its own credentials. |
| **Source inventory** | The result of scanning the source: every table, its type, classification, record count and size. It is the basis for choosing what to archive. |
| **Extraction** | One run that copies the selected tables into the destination and reconciles them. Its code looks like `EXT-001`. |
| **Archive** | The frozen copy of the source in the destination. Its code is built from the source and the cut-off month, for example `ARC-S4P-2025-03`. Archives are listed in **Historical vaults**. |
| **Cut-off date** | A date you write when you create the archive. It is informative: it does not filter what is extracted. |
| **Archived date** | The date and time the tables were actually read from the source. Preserve sets it; you do not choose it. |
| **Reconciliation** | The row-by-row count comparison between what left the source and what arrived in the archive. |
| **Dump checks** | Seven verifications run before extracting and again in the destination. See [Readiness and checks](./readiness-checks.md). |

:::note
Preserve copies **whole tables**: all fields and all rows, without filters. You only choose which tables to archive. From client-dependent SAP tables it reads the rows of the client (MANDT) the connection logs on to; to archive several clients, create one archive per client.
:::

---

## How it works

1. **Scan the source.** Preserve reads the SAP dictionary (or the Oracle catalog), never business data, and builds the source inventory. See [Inventory and scan](./inventory-and-scan.md).
2. **Choose the tables.** Tick the tables in the inventory. Preserve warns about views, operational and technical tables, and about support tables (code lists, currency decimals) the selection needs.
3. **Set the cut-off date and the destination.** Choose where the archive lives and which read-only connection queries it.
4. **Check before extracting.** The seven dump checks are calculated from the inventory and shown before you confirm.
5. **Extract.** Preserve creates the Crestone jobs and nodes, runs them in parallel and shows the progress. See [Extractions](./extractions.md).
6. **Reconcile.** Each table is counted in the source and in the archive. Missing rows are listed and can be re-extracted alone.
7. **Check in the destination.** The seven checks run again on what the destination holds.
8. **Query.** When every table has arrived, the archive becomes **Queryable**: open SAP transactions over it, or query its tables in the destination. See [SAP transactions](./sap-transactions.md).

Every archived table also enters the Dataset catalog with its archive code and archived date. See [Datasets](./datasets.md).

---

## Screen map

Open Preserve from the main Crestone sidebar. The Preserve sidebar has three groups:

| Group | Entry | What you do there |
|---|---|---|
| **Archive** | **Overview** | Summary of the archives, the latest extraction and its reconciliation, and the dump checks. |
| | **Readiness** | Phases of the archive after extraction (preview). See [Readiness and checks](./readiness-checks.md). |
| | **Historical vaults** | Your archives with their tables, checks and extractions. See [Archives](./archives.md). |
| | **Source inventory** | Scan a source and choose the tables to archive. See [Inventory and scan](./inventory-and-scan.md). |
| | **Extractions** | Progress and reconciliation of each extraction, and the **New extraction** wizard. See [Extractions](./extractions.md). |
| **Query** | **Query** | Query screen (preview). See [Querying the archive](./query.md). |
| | **Validated questions** | Questions measured against SAP (preview). See [Querying the archive](./query.md). |
| | **SAP transactions** | Replay SAP transactions over the archive. See [SAP transactions](./sap-transactions.md). |
| **Compliance** | **Audit log** | Query log (preview). |
| | **Retention policies** | Screen to be defined. |

A bar at the top of most screens shows the **Archive** in use, its **Cut-off date** and **Archived date**, the source, the volume, the number of tables and whether it is **Queryable**. Use its selector to switch archives.

---

## Related pages

- [Getting started](./getting-started.md)
- [Roles and permissions](./roles-and-permissions.md)
- [Limits and FAQ](./limits-and-faq.md)
