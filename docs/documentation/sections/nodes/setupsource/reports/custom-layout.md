---
title: Custom report layout
description: "Configure SAP reports where each record is written across several lines (multi-line records)."
iconName: "newspaper"
---

## Introduction

Some SAP reports (for example list-mode ALV reports) write **each record across more than one line** of the spool: the first line carries some fields and the following lines carry the rest.

By default, Crestone assumes that **one line of the report is one record**. With the **Custom report layout** option you tell Crestone how many lines make up each record and in which line each column is located, so the extraction returns one row per record.

:::info
The option is **off by default**. With the switch off, the report is configured and extracted exactly as before: existing nodes keep working with no changes and nothing new is saved in the node.
:::

---

## When to use it

Use it when, in the report preview (**Report Settings**), you see that:

- The data of one record is split across two or more consecutive lines.
- The automatic detection only finds some columns, because the other fields are in the second (or third) line of the record.

If every record fits in a single line, you do not need this option.

---

## Configuration

Go to the node, select the **Report** extraction type and open **Report Settings**. The **Custom layout** section is on the right of the column and row settings.

![Report Settings with the Custom layout section](/img/node/Reports/customlayout/a.png)

### 1. Turn on "Custom report layout"

Enable the **Custom report layout** switch.

### 2. Set "Lines per record"

Enter the number of lines that make up one record (minimum 1). For example, `2` if every record uses two lines in the report.

### 3. Set the rows to ignore

Before grouping lines, Crestone discards the ones that are not data. Use the **Rows** section the same way as in a regular report:

- **Skip rows from top** and **Skip rows from bottom**: titles, headers and totals.
- **Skip rows by keyword**: any line that contains the text (separator lines such as `-----`, subtotals, page headers, etc.).

Blank lines are also discarded. The rows that remain are grouped **in blocks of N lines** (N = *Lines per record*), and each block is one record.

:::info
Make sure the header and page titles are discarded. If any of those lines remains, it is counted as part of a record and the grouping shifts by one line.
:::

### 4. Define the columns and assign each one to its line

In the **Columns** table, each column has:

| Field | Description |
|---|---|
| **Name** | Name of the column in the output file. |
| **Offset** | Position (in characters) where the column starts. |
| **Width** | Number of characters the column occupies. |
| **Line** | Line of the record where the column is located. **1 is the first line** of the record. Only editable when the switch is on. |

You can create the columns in three ways:

- **Automatically detect columns**: detects the columns from the header of the report. It is useful for the first line of the record; the columns of the following lines usually have to be added manually.
- **Add column**: adds a new column at the end of the table. It starts right after the last column of line 1 and with a width of 1 character; adjust **Offset**, **Width** and **Line** afterwards.
- **Selecting with the mouse**: drag over the text of the report, on the row where the field is, to mark it. Crestone creates a column with the **offset** and **width** you selected and assigns the **line** of the record that row belongs to. The name field gets the focus so you can type the name right away.

![Selecting a column by dragging the mouse over the report](/img/node/Reports/customlayout/c.png)

:::info
Dragging only works over rows that are not discarded (rows skipped by *Skip rows* or by keyword cannot be selected). **Add column** and the mouse selection also work with the switch off; the switch is only needed to work with records of several lines.
:::

### 5. Check the result in the viewer

![Columns highlighted in the line they belong to](/img/node/Reports/customlayout/b.png)

In the report viewer, each column is highlighted **only in the line it belongs to**. Check that:

- The highlighted areas cover the data of each field in the correct line.
- The discarded rows appear dimmed.

If a column is shifted, adjust its **Offset** and **Width**, or change its **Line**.

### 6. Verify the preview and save

Go to **Preview** and confirm that each record appears as **a single row** with all its columns. Then save the node.

![Preview with each record in a single row](/img/node/Reports/customlayout/d.png)

---

## Important notes

- **Dynamic column width and offset** is disabled when *Lines per record* is greater than 1. Dynamic detection assumes a header written in a single line, so in this mode the columns are defined by their fixed **Offset** and **Width**.
- If you reduce *Lines per record*, the columns assigned to a line that no longer exists are moved to the last available line.
- The preview shows only a sample of the report. The extraction applies the same configuration to the whole report.
- Turning the switch off returns the node to the regular behavior: the *Line* values are not saved and each line of the report is a record again.
