---
title: "Repositories and sources"
description: "Which Crestone connections Discover can scan, their limits, and how to manage repositories and their exposure."
sidebar_position: 3
---

# Repositories and sources

In Discover, a **repository** is one of the workspace's Crestone connections. You do not create repositories in Discover: you create (or reuse) a connection in **Management connection**, and it becomes available to scan. Once it has scans, findings or declared exposure factors, it appears in **By repository**.

---

## Add a source to Discover

1. Create the connection in **Management connection** as usual (or use an existing one). See the connector documentation for each system.
2. Make sure the connection user has **read permission** on the tables or files you want to scan.
3. In Discover, go to **Scans** → **New scan**: the connection is listed in the **Connection** step.

Discover only reads, uses the connection's own credentials and never modifies the source.

---

## Supported source types

### Databases

| Connection | Unit | What a table name looks like |
|---|---|---|
| PostgreSQL | Table | `schema.table` |
| MySQL | Table | `schema.table` |
| Oracle | Table | `owner.table` |
| SQL Server | Table | `schema.table` |
| IBM DB2 | Table | `schema.table` |
| SAP ASE (Sybase) | Table | `owner.table` |

System schemas are excluded from the table list.

### Data warehouses

Shown with the **Warehouse** chip in the scan wizard.

| Connection | Namespace | Example |
|---|---|---|
| Snowflake | Database.Schema | `DWH.CRM.CLIENTES` |
| Google BigQuery | Dataset (project of the service account) | `analytics.clientes` |
| Databricks | Catalog.Schema (Unity Catalog) | `main.crm.clientes` |

Warehouses bill by compute or by bytes, so Discover keeps their cost bounded: every sampling query is limited and has a timeout.

- **BigQuery:** only base tables are listed (views cannot be sampled). A sampling query that would bill more than the configured cap (1 GiB by default) is rejected by BigQuery without being billed, and the table is reported as **Not scannable**.
- **Databricks:** for cheap sampling of large tables, run `ANALYZE TABLE ... COMPUTE STATISTICS` on them. Without statistics, sampling reads the selected columns of the whole table.

### File storage

Shown with the **Storage** chip in the scan wizard.

| Connection | Browsing |
|---|---|
| AWS S3 | Files of the connection's bucket |
| Azure Storage | Files of every container |
| Google Cloud Storage | Files of every bucket the service account can see |

Each file is one unit. Supported formats:

| Format | Extensions | How it is read |
|---|---|---|
| **Tabular** | `csv`, `tsv`, `json`, `parquet`, `xlsx`, `xls` | Columns of the file, like a table. For Excel, only the first sheet. |
| **Document** | `pdf`, `docx` | Text of PDF pages; DOCX paragraphs, table cells, headers and footers. A PDF page without text (a scanned page) is read with OCR. |
| **Image** | `png`, `jpg`, `jpeg`, `tif`, `tiff` | OCR (Spanish and English). Each frame of a multi-page TIFF is a page. |

Documents and images are shown with a **Document** or **Image** chip. They have no columns: findings point to a location such as *Page 3 · paragraph 2*, *Table 1 · row 4 · cell 2*, *Header*, or a region of the image. Their counts are in **passages** (documents) or **pages** (images) instead of rows. No text, fragment or thumbnail from the file is ever stored.

> **Note:** OCR runs in the local Discover detector, inside your network. No external OCR service is used.

### File limits

| Limit | Value |
|---|---|
| Maximum file size | 100 MB (checked before downloading) |
| Maximum pages per PDF or TIFF | 500 |
| Maximum image size | 40 megapixels |
| DOCX | 200 MB uncompressed, 50,000 paragraphs/cells |

Compressed files (for example `.zip`) are not read. Other file types are shown as **Out of scope** in the wizard.

> **Note:** The page and pixel limits can be changed by your Crestone administrator.

---

## "Not scannable" and other unit results

Every table or file in a scan ends with one result:

| Result | Meaning | What to do |
|---|---|---|
| **Read** | Read, with findings. | Review the findings. |
| **No findings** | Read and nothing was recognized. This is not the same as "no personal data". | Consider a bigger sample or a full read. |
| **Not scannable** | Cannot be read for a reason that a retry will not fix. | Fix the cause (see below) and scan again. |
| **Could not read** | A real error (timeout, lock, cut connection). | Click **Retry**. |
| **Out of scope** | Not read by Discover. | — |

Reasons for **Not scannable**:

| Reason | Message |
|---|---|
| No read permission | The connection user cannot read the table or file. The connection admin must grant it. |
| File too large | *File over the 100 MB Discover limit: not downloaded* |
| Too many pages | *Document over the Discover page limit: not read* |
| Image too large | *Image over the Discover pixel limit: not read* |
| Password-protected | *Password-protected file: its contents cannot be read* |
| Warehouse cost cap | *The query would bill over the warehouse cost cap: not run* |

---

## Manage repositories (By repository)

**By repository** (**Exposure by repository**) lists each repository with its findings by class, review status, **Exposure (protection)**, **Impact** and **Priority**.

<!-- screenshot: Exposure by repository with the priority matrix -->

- **Exposure** is how unprotected the data is: public access, broad read, no encryption, duplicate copies. It can be remediated; lower is better.
- **Impact** is how serious a leak would be, from data class and volume. It only drops if data is deleted or minimized.
- **Priority** crosses both.

A repository shows **Not evaluated** until its exposure factors are declared, and *Insufficient coverage* while too few of its tables have been read.

### Declare exposure factors

Discover cannot read permissions from Crestone yet, so admins describe them by hand.

1. In **By repository**, click **Declare exposure factors** on the repository.
2. Describe each factor that applies (up to 255 characters); leave it empty when it does not apply.

| Factor | Example |
|---|---|
| **Public or anonymous access** | Bucket, resource or link without authentication |
| **Broad read** | Many users or a generic role |
| **No encryption** | At rest or at column level |
| **Duplicate copies** | Same data in other connections |

3. Enter the **Volume (TB)** and the total number of tables or files.
4. Click **Save factors**.

### Adjust exposure criteria

The criteria that turn factors into exposure levels are **one for the whole company** and are versioned. Admins click **View and adjust** to change the points per factor, the **Broad-read threshold (users)**, **Medium exposure from (points)**, **High exposure from (points)** and **High impact from (TB with personal data)**. Each change requires a reason and recalculates exposure, impact and priority in all workspaces.
