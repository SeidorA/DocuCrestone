---
title: "Readiness and checks"
description: "The seven dump checks Preserve runs before extracting and again in the destination, and the Readiness screen."
sidebar_position: 4
---

# Readiness and checks

Before you extract, Preserve tells you whether the selection has what it needs to be read correctly later. After extracting, it checks the same things again on what actually arrived in the destination. These are the **seven dump checks**.

---

## The seven dump checks

Each check is first calculated from the inventory, before extracting, without reading business data. After the extraction it runs again in the destination, from the archive tables, the fields read during the scan and the reconciliation. It does not call SAP again.

| # | Check | Before extracting (inventory) | In the destination |
|---|---|---|---|
| 1 | **MANDT exists and joins include it** | Counts the client-dependent tables with MANDT in the key. | Every client-dependent table arrived with its client field. |
| 2 | **The material document has a real date** | MKPF (ECC) or MATDOC (S/4HANA) is selected and its posting date (BUDAT) is a date type. | BUDAT arrived as a date column, not as text. Otherwise date filters would compare text. |
| 3 | **Implicit decimals per field** | TCURX is selected, so amounts can be scaled per currency. | Every amount or quantity field (CURR, QUAN) has its reference field loaded, and TCURX has rows. |
| 4 | **ACDOCA or BSEG** | S/4HANA: ACDOCA holds the line items and BSEG is a view, not extracted. ECC: BSEG is a cluster table, extracted together with BKPF. | S/4HANA: ACDOCA rows. ECC: BSEG arrived together with BKPF, its document header. |
| 5 | **Code lists present** | The code lists and domain fixed values the selected fields use are in the selection. | Those support tables have rows in the archive. |
| 6 | **Volume and row count** | The largest table and its records. Above one billion records, Preserve flags that it needs partitioning. | Every table matches the source count; lists those that do not. |
| 7 | **Access dialect** | The destination platform and its query dialect (for example PostgreSQL SQL or T-SQL). | The destination answers queries and reports its version. |

Checks 1, 3 and 5 are marked **fails silently**: if they are skipped, nothing breaks, but answers come out wrong (rows of other clients mixed in, amounts off by a factor, technical codes instead of texts).

:::note
For an **Oracle** source only checks 6 and 7 apply. Checks 1 to 5 read SAP tables and fields and show **Not applicable**.
:::

### Results

| Result | Meaning |
|---|---|
| **Passed** | The check is fine. |
| **Warning** | Something is missing. The detail says what. |
| **To decide** | Information you should review, for example a very large table. |
| **Not applicable** | The check does not apply to this selection or source. |
| **Pending** | Not run yet (the destination check runs when the extraction ends). |

---

## Pre-extraction checks in the wizard

The **Confirm** step of the **New extraction** wizard shows **Pre-extraction checks, from the inventory**.

- If all pass: *All seven pre-extraction checks passed. They run again in the destination after extracting.*
- If there are warnings: *1 warning before extracting* (or more). You can extract anyway: warnings are recorded and shown in the archive checks. Or click **Back to step 2** and add what is missing.

Without a scan there are no pre-extraction checks, and the extraction cannot start.

<!-- screenshot: Confirm step with the pre-extraction checks table -->

---

## Checks after extracting

Open **Historical vaults**, select the archive and open the **Checks** tab. Each check shows **Before extracting (inventory)**, **In the destination** and the **Detail** of both. When a support table is missing, use **Add what is missing to the next extraction**.

The **Overview** screen also shows **Dump checks** with how many passed (for example *6 of 7 · 1 warning*) and **View checks**.

<!-- screenshot: Historical vaults, Checks tab -->

---

## Readiness (preview)

The **Readiness** screen shows six phases an archive goes through after the extraction: **Checks**, **Seed**, **Adjustment**, **Validation**, **Catalog** and **Agent**. The **Overview** screen shows the same phases as a strip (*Archive readiness · phase N of 6*).

Only the first phase, **Checks**, reflects your archive today: it is the result of the seven dump checks. The other phases (questions measured against SAP, the catalog for Analyze and the chat agent) belong to a later version. In this version these screens, the **Validated questions** screen and the validation detail of a question show **example content** or *Blocked: no SAP to validate against*.

:::note
Do not rely on the fidelity figures shown in the Readiness, Validated questions or Query screens: they are illustrative. The verification against SAP that applies today is the one of each SAP transaction. See [SAP transactions](./sap-transactions.md).
:::

---

## Related pages

- [Inventory and scan](./inventory-and-scan.md)
- [Extractions](./extractions.md)
- [Archives](./archives.md)
