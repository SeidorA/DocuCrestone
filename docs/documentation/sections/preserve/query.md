---
title: "Querying the archive"
description: "The ways to query a Preserve archive today, the as-of rule, and the Query screen preview."
sidebar_position: 7
---

# Querying the archive

An archive can be queried once its status is **Queryable**, that is, when every table of the extraction has arrived. In this version there are two ways to query it:

1. **SAP transactions** over the archive, with the same selection screen and output you had in SAP. This is the main way. See [SAP transactions](./sap-transactions.md).
2. **SQL straight against the destination**, with your own tools and the read-only query user.

The **Query** screen with a grid and filters, and the **Analyze** chat over the archive, belong to a later version (see [Query screen preview](#query-screen-preview)).

---

## Every answer has a date

An archive is frozen. Every answer from it is true **as of its archived date**, not today. Preserve distinguishes three kinds of answers:

| Kind | Example | How it is answered |
|---|---|---|
| **Answer** | Billing per customer in 2024. | The archive answers it. The date does not matter: 2024 billing is the same today as in a year. |
| **As-of answer** | Which purchase orders are open? | Answered as of the archive date, with what was open then. It is an answer, not an error. |
| **Needs SAP** | Current stock, open deliveries, orders in progress today. | An archive cannot answer them honestly. They are answered in SAP. |

This is why the **Cut-off date** and the **Archived date** are always visible at the top of the Preserve screens and in the transaction viewer. See [Archives](./archives.md).

---

## Query the destination with SQL

The archive is a set of ordinary tables in your destination, so any tool that can read it (a SQL client, Power BI, a notebook) can query it.

1. Connect with the **read-only query user**, never with the load user.
2. Find the archive schema: the archive code in lower case, with `-` replaced by `_` (for example `arc_ecc_2026_10`).
3. Query the tables by their SAP names (EKKO, BKPF, VBRK…).

Keep in mind the same rules the dump checks protect:

- **Client**: client-dependent tables keep their MANDT column. Include it in every join.
- **Amounts**: CURR fields are stored as SAP stores them. For currencies with other than two decimals, scale them with TCURX, as SAP does.
- **Codes**: use the code lists and DD07T for texts.
- **Dates**: each row carries `_archive_code` and `_archived_at`. Report `_archived_at` with your results.

:::tip
To see a working example, open an SAP transaction, execute it and click **View the query**: it shows the exact SQL that produced the list, and you can reuse it as a starting point.
:::

---

## Query screen preview

The **Query** screen (in the **Query** group of the Preserve sidebar) shows how the query grid of a later version will work:

- Choose a **Validated question or table** and filter it (for example **Company code**, **Year**, **Vendor**).
- A fixed header shows the archive, its date and the state of the latest extraction (**Extracted**, **Reconciled**, **Checked**, **Validated**).
- Each result shows the tables it comes from, **View the query** with the exact SQL, and **Export**.
- Questions about "now" are answered as of the archive date (*This is the state as of* the date), with a link to the rows there were.
- Questions the archive cannot answer appear under **What this archive doesn't answer**, marked **Needs SAP**, instead of being hidden.

:::note
In this version, running queries from this screen against the destination is not built yet. The questions, figures and vendors it shows are **illustrative example data**, as are the **Validated questions** and **Audit log** screens. Use SAP transactions or SQL against the destination to query your archive.
:::

<!-- screenshot: Query screen preview with the result grid and the frozen-as-of header -->

---

## Analyze

The **Ask in Analyze** link on the archive bar is not available for archives yet: *Analyze can't query this archive yet*. Chat over the archive is planned for a later version.

Every archived table is registered in the Dataset catalog and starts **not enabled for Analyze**. See [Datasets](./datasets.md).

---

## Related pages

- [SAP transactions](./sap-transactions.md)
- [Archives](./archives.md)
- [Roles and permissions](./roles-and-permissions.md)
