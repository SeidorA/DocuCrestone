---
title: "Troubleshooting"
description: "Real failure cases of Preserve scans, extractions and transactions, what they mean and what to do."
sidebar_position: 12
---

# Troubleshooting

Each failed table shows its error message under its row in **Extractions**. This page explains the messages you are most likely to see.

---

## Tables that fail and are retried at the end

**What you see:** a table first fails, then shows **Extracting** again near the end of the extraction. If it fails again, its message ends with *Retried alone at the end and it failed again.*

**What it means:** when several tables are read at the same time over a shared SAP connection, some calls can get no data from SAP. Preserve retries those failures up to three times, and when every lane has ended it retries each failed table alone, one at a time. Usually the table comes through alone.

**What to do:** if it still fails, read the first part of the message, which is the original error, and look for it below. Then start a new extraction. If many tables fail, the cause is probably common to all of them (SAP down, a missing authorization): fix that first.

---

## "Timeout: No activity for 5 minutes"

**What it means:** the node waited for data from SAP and none arrived. The SAP read hung or ended without reporting back to Crestone.

**What to do:**

1. Check that SAP and the gateway are up, and that the SAP work processes are not exhausted.
2. Check that the ABAP microservice is running (see [All nodes fail after about 60 seconds](#all-nodes-fail-after-about-60-seconds)).
3. Lower **In parallel** in the wizard, or configure Parallel Extraction slots so lanes do not share one connection. See [Parallel Extraction](../Settings/parallelExtraction.md).

---

## JCo and RFC errors

**What you see:** messages such as *connection to partner … broken*, *Error when opening an RFC connection*, *GW_TIMEOUT_REG_PRGM*, or *SAP sent no data for* a table.

**What it means:** the call between SAP and the Crestone ABAP microservice failed. When several extractors are registered with the same SAP Program ID, the gateway can hand a call to the wrong one. These errors usually clear on another try, so Preserve retries them automatically.

**What to do:** if a table keeps failing with them, check the gateway and the Program ID registration in SAP (transaction SMGW), and the SAP RFC connection of the source in **Connections**. Configuring Parallel Extraction slots gives each lane its own registration.

---

## All nodes fail after about 60 seconds

**What you see:** during a very large extraction, every node starts failing after about 60 seconds, with a Kafka error that a topic is *not present in metadata*.

**What it means:** the Crestone ABAP microservice ran out of Java memory (heap) and stopped answering. Nodes cannot publish or read their status, so all of them fail the same way.

**What to do (operator action):** whoever runs the Crestone installation must **restart the ABAP microservice and give it more memory** (a larger Java heap). Then start a new extraction with the tables that failed. For very large archives, size the microservice memory before extracting.

---

## OneLake token errors on Lakehouse extractions

**What you saw:** long extractions into a **Microsoft Fabric Lakehouse** failed after about one hour with an authorization error from OneLake.

**Status: fixed.** The OneLake access token lasts about an hour. Preserve now renews it before it expires, so long Lakehouse extractions continue.

If you still see *OneLake refused the service principal*, the credentials of the Fabric OneLake connection are wrong or expired. Check the service principal (client ID, secret, tenant) and its access to the Fabric workspace.

---

## Mismatch on log tables

**What you see:** a table such as **DDLOG** ends as **Doesn't match**, with *SAP counts N rows; the extraction delivered M.*

**What it means:** the table changed while it was being read. Log and buffer tables receive and delete rows all the time, so the count taken after the load differs from what was read. It does not mean data was lost from a business table.

**What to do:**

- Decide whether you need the table at all. Log tables are usually **Technical (class L)**: use **Don't extract this type** in the wizard.
- If you need it, extract it when the system is quiet, ideally after it has been frozen. **Re-extract the N rows** only helps when rows are missing, not when SAP deleted them in the meantime.

---

## Other messages

| Message | What to do |
|---|---|
| *Scan the source before extracting* | The source has no complete scan. Scan it in **Source inventory**. |
| *The last scan failed* | Check the source connection in **Connections** and scan again. The previous inventory is kept. |
| *A scan of this connection is already running.* | Wait for it to finish, or cancel it. |
| *Loading archives into … is not supported yet* / *An SAPABAP source is archived into …* | The destination does not support this source. See the supported pairs in [Getting started](./getting-started.md). |
| *The Preserve trial archives up to N tables…* | Remove tables from the selection. See [Limits and FAQ](./limits-and-faq.md). |
| *SAP couldn't count the table … the source rows are the rows the extraction delivered.* | SAP did not return a count, so the reconciliation compared the archive with the rows delivered. The reason is in brackets. If you need an independent count, count the table in SAP and compare. |
| *The archive table couldn't be created* | The load user cannot create tables in the destination, or a type is not accepted. Check the load user's permissions. |
| *Loaded, but the archive code and date couldn't be added* | The table loaded, but the `_archive_code` and `_archived_at` columns could not be added. Check the load user's permissions and extract again. |
| *The archive lacks …: answer this in SAP.* | The transaction needs a table that is not in this archive. See [SAP transactions](./sap-transactions.md). |
| *Transaction replicas run on PostgreSQL archives only.* | SAP transactions currently need a PostgreSQL archive. |
| *Cannot reach the archive* | The query connection cannot connect to the destination. Check that connection, its user and the network. |
| *Not a … connection of this workspace: the query connection reads the same destination…* | The query connection must be of the same type as the destination and point to the same database. |

---

## Related pages

- [Extractions](./extractions.md)
- [Limits and FAQ](./limits-and-faq.md)
