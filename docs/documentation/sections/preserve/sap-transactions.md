---
title: "SAP transactions"
description: "Replay SAP transactions over an archive with the same selection screen and output as in SAP, and the list of transactions available."
sidebar_position: 8
---

# SAP transactions

**SAP transactions** replays SAP transactions over a Preserve archive. You type the transaction code, fill a selection screen laid out like SAP's, and get the same list or document SAP showed, read from the archive. Transactions are verified by running them in SAP and in Preserve and comparing the results; the badge on each transaction shows its status.

Open **Preserve** → **SAP transactions**. The archive must be **Queryable**.

:::note
In this version, SAP transactions run over archives stored in **PostgreSQL**. Over other destinations, the transaction answers with an error.
:::

---

## Find a transaction

The launcher asks **Which SAP transaction do you need?**

1. Type a code or a description in **Search transactions** (for example `FBL3N` or `balance`).
2. Optionally, choose a module in **Filter by module** (or **All modules**).
3. Click the transaction.

Each transaction shows its module, its title and a badge:

| Badge | Meaning |
|---|---|
| **Verified** | Its results matched SAP on the verification cases. |
| **Not verified** | Not yet compared with SAP. |
| **Answered in SAP** | The archive lacks a table the transaction needs (*The archive lacks* the table). Archive it together with the other tables the transaction needs (each extraction creates a new archive), or answer the question in SAP. |

<!-- screenshot: SAP transactions launcher with the search box and module filter -->

---

## The selection screen

The selection screen is drawn as in SAP: one frame per block, one row per field.

- **Transaction code**: type another code to switch transaction. `/nFBL3N` and `fbl3n` both work, as in the SAP command field.
- **Ranges**: fill **from** and **to**. The button next to a range opens **Multiple selection**, where you add single values or ranges, one per row (**Add row**, **Copy (F8)**). You can paste a column of values into a row.
- **Dates** are entered as `YYYYMMDD`. Use `*` in a single value to match a pattern.
- Fields shown disabled are on SAP's screen but mean nothing over an archive (**Not used in Preserve**). Hover the information icon to see why, or how a field differs from SAP.
- **Variants**: save the filled screen as a view with your own name and reuse it later. **Standard** is the default. Saved views are kept in your browser.

Click **Execute (F8)**.

<!-- screenshot: FBL3N selection screen in the transaction viewer -->

---

## List and document views

Most transactions show a **list**, like an SAP ALV list:

- Rows grouped as in SAP (for example by account), with their totals. Totals are the ones verified against SAP and are not recalculated on screen.
- **First account**, **Previous account**, **Next account**, **Last account** to move between groups; **Expand all** and **Collapse all**.
- **Find in the list**, sorting and filtering per column, and **Columns** to show, hide and reorder them. Save the column layout to reuse it (kept in your browser).
- Click a line item to see its detail (archive table, fiscal year, line item, posting date).
- **Information** opens **List information**: transaction, program, archive, number of line items, source tables, **Verified against SAP** and the selections used.

Display transactions (FB03, VA03, VA23, VD03, VF03, VL03N and the tax return S_ALR_87012357) show a **document** with its header and views, as in SAP.

The toolbar has **Back (F3)**, **Export CSV**, **View the query** and **Full screen**. The archive selector and both archive dates stay visible above the viewer. Click **All transactions** to return to the launcher.

### View the query

**View the query** shows **The query behind this list**: the exact SQL run against the archive, with its parameters. **Hide the query** closes it.

### Verified against SAP

The badge **Verified against SAP · N/M lists match** means that N of M verification lists captured in SAP matched the result in Preserve. The **Information** dialog shows the date, the SAP system it was verified against and the cases used.

### Warnings and errors

- *This list rests on assumptions SAP would not make*: an optional table (for example exchange rates or texts) is not in the archive, so the list states what it assumed.
- *No line items match these selections.*: nothing matches; widen the selection.
- *The archive could not answer*: see [Troubleshooting](./troubleshooting.md).

---

## Transactions available in version 2.0

Version 2.0 includes **47 transactions**. Each one shows its verification status with the badge described above. More transactions are planned for version 2.1.

| Module | Code | Title |
|---|---|---|
| **FI** | FBL3N | G/L Account Line Item Display |
| | FBL1N | Vendor Line Item Display |
| | FBL5N | Customer Line Item Display |
| | FS10N | G/L Account Balance Display |
| | FK10N | Vendor Balance Display |
| | FD10N | Customer Balance Display |
| | FAGLL03 | G/L Account Line Item Display (New G/L) |
| | F.01 | Balance Sheet/Profit and Loss Statement |
| | FB03 | Display Document |
| | S_ALR_87012357 | Advance Return for Tax on Sales/Purchases |
| | AR01 | Asset Balances |
| | S_ALR_87011963 | Asset Balances: Group Totals |
| | S_ALR_87011990 | Asset History Sheet |
| **SD** | VA03 | Display Sales Order |
| | VA05 | List of Sales Orders |
| | VD03 | Display Customer (Sales Area) |
| | V.02 | Incomplete Sales Orders |
| | VA23 | Display Quotation |
| | VA25 | List of Quotations |
| | VL03N | Display Outbound Delivery |
| | VL06F | List of Outbound Deliveries |
| | VL06G | Outbound Deliveries for Goods Issue |
| | VF03 | Display Billing Document |
| | VF05 | List of Billing Documents |
| **MM** | ME2N | Purchasing Documents per Document Number |
| | ME2M | Purchasing Documents per Material |
| | ME2L | Purchasing Documents per Supplier |
| | ME2K | Purchasing Documents per Account Assignment |
| | MB51 | Material Document List |
| | MB52 | Warehouse Stocks of Material |
| | MB5B | Stocks for Posting Date |
| | MMBE | Stock Overview |
| **CO** | KSB1 | Cost Centers: Actual Line Items |
| | KSB2 | Cost Centers: Commitment Line Items |
| | KSB5 | Display Actual Cost Documents |
| | KOB1 | Orders: Actual Line Items |
| | KOB2 | Orders: Commitment Line Items |
| **PM** | IW29 | Display Notifications |
| | IW39 | Display PM Orders |
| | IW47 | Display PM Order Confirmations |
| | IW49N | Display Order Operations |
| **QM** | QA32 | Change Data for Inspection Lot |
| | QA33 | Display Data for Inspection Lot |
| | QM11 | Display Quality Notifications |
| **PP** | COOIS | Production Order Information System, with its lists **Production Orders: Items** and **Production Orders: Operations** |
| | COOISPI | Process Orders, with its lists **Process Orders: Items** and **Process Orders: Operations/Phases** |
| **PS** | CN43N | Structure Overview: WBS Elements |

:::note
Over an archive, transactions only display data. QA32 shows the inspection lot data as it was archived; nothing can be changed.
:::

---

## Related pages

- [Querying the archive](./query.md)
- [Archives](./archives.md)
- [Troubleshooting](./troubleshooting.md)
