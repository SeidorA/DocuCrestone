---
title: "Getting started"
description: "Prerequisites for Preserve (source, destination, access) and a walkthrough of your first archive."
sidebar_position: 2
---

# Getting started with Preserve

This page lists what you need before archiving and walks you through your first archive, from the scan to the first query.

---

## Before you start

### Preserve license

Preserve has its own license, separate from Move. If your organization does not have it, opening Preserve shows **Preserve is not enabled for your organization** and the module does not appear in the navigation. Talk to whoever manages Crestone in your organization. See [Limits and FAQ](./limits-and-faq.md) for the trial.

### Access

- To **see** Preserve you need a role with at least **View** level on the Preserve module.
- To **scan** and **extract** you need the **Operate** level and the permission **manage Preserve (scan and extract)**.

See [Roles and permissions](./roles-and-permissions.md).

### Source connection

Preserve archives from the connections of the workspace. It does not ask for its own credentials.

| Source | Connection | Notes |
|---|---|---|
| **SAP ECC or S/4HANA** | An SAP ABAP connection, through the Crestone ABAP microservice (the same one Move uses). | Preserve reads the tables directly over RFC. It never writes, creates or deletes anything in SAP. Preserve detects whether the system is ECC or S/4HANA during the scan. |
| **Oracle Database 19c** | An Oracle connection. | Preserve reads the database catalog with the connection's own user. Tables are named `OWNER.TABLE`. |

For faster SAP extractions, configure **Parallel Extraction** slots. See [Parallel Extraction](../Settings/parallelExtraction.md).

### Destination connection

The archive lives in a destination of your own. Each source type can be archived into these destinations:

| Source | Supported destinations |
|---|---|
| SAP | **PostgreSQL**, **Microsoft Fabric SQL database**, **Microsoft Fabric Warehouse** (both with a Fabric SQL connection), **Microsoft Fabric Lakehouse** (with a Fabric OneLake connection) |
| Oracle | **SQL Server** |

:::note
Snowflake and Databricks connections may appear in the destination list, but loading archives into them is not supported yet: starting an extraction answers *Loading archives into … is not supported yet*.
:::

:::tip
SAP transactions over the archive currently run on archives stored in **PostgreSQL**. If you plan to use them, choose a PostgreSQL destination. See [SAP transactions](./sap-transactions.md).
:::

### Two users on the destination

Use **two different users** on the destination, each in its own Crestone connection to the same server and database:

| User | Chosen as | What it does | Permissions |
|---|---|---|---|
| Load user | **Destination** | Creates the archive schema and loads the tables. | Create schemas and tables, write. |
| Query user | **Query connection** | Reads the archive for SAP transactions (and, later, the query grid and Analyze). | **Read only**. |

Crestone does not create these users: create them in your destination first.

- **PostgreSQL**: Preserve grants the query user read access (`USAGE` on the archive schema and `SELECT` on its tables, including tables loaded later). You only create the user and let it connect to the database.
- **SQL Server, Fabric SQL database and Fabric Warehouse**: grant the read access yourself, for example by adding the query user to `db_datareader` on the archive database. The load user needs to create schemas and tables (for example `db_ddladmin` and `db_datawriter`).
- **Fabric Lakehouse**: the query identity only needs the **Viewer** role on the workspace (or `ReadData` on the Lakehouse SQL endpoint). Do not give it **Contributor** or higher.

---

## Your first archive

### 1. Scan the source

1. Open **Preserve** → **Source inventory**.
2. Choose the **Source connection**.
3. Click **Scan the source** (or **Scan again** for a later scan).
4. Wait until the scan finishes. You can keep working meanwhile.

See [Inventory and scan](./inventory-and-scan.md).

### 2. Choose the tables

1. In the inventory, use the search and the **Component**, **Delivery class** and **Only with data** filters.
2. Tick the tables to archive. Nothing is preselected.
3. Click **Use in a new extraction**.

### 3. Run the wizard

The **New extraction** wizard has four steps: **Source**, **Tables**, **Cut-off and destination** and **Confirm**. Review the warnings, choose the destination and the **Query connection**, check the plan and click **Start extraction**. See [Extractions](./extractions.md).

### 4. Follow the progress

Preserve opens **Extractions** with the new extraction. Each table shows **Left SAP**, **Arrived in the archive**, the **Difference** and the **Result**.

### 5. Query the archive

When the archive shows **Queryable**, open **SAP transactions**, type a transaction code (for example `FBL3N`) and execute it. See [SAP transactions](./sap-transactions.md).

<!-- screenshot: SAP transactions launcher with the module filter -->

---

## Related pages

- [Overview](./index.md)
- [Roles and permissions](./roles-and-permissions.md)
- [Troubleshooting](./troubleshooting.md)
