---
title: Findings and categories
description: Read Discover findings, check their evidence, review them and export the inventory.
sidebar_position: 5
---

# Findings and categories

A **finding** is a candidate: a column or a file where a scan saw values that look like personal data. It stays a candidate until someone in your team reviews it. Discover gives you two views of the same inventory:

- **By category** (Discover home, **Exposure by category**): where personal data is, grouped by data class and category.
- **Findings**: the full list, one row per column or file, where you review and export.

> **Note:**
> Discover never shows or stores original values. Each finding keeps only masked examples (for example `12.***.***-5`), a keyed hash and metadata. Exports never include values or masked examples.

---

## Exposure by category

Open **Discover** → **Inventory** → **By category**.

<!-- screenshot: Exposure by category screen with class tiles and category cards -->

The screen shows:

| Section | What it tells you |
|---|---|
| Status strip | Whether the detector is available, the last complete scan and any scan in progress. |
| **Review progress** | How many units have been reviewed, with a **Review next** shortcut that opens the next unreviewed finding. |
| **By data class** | Units per class: **Personal**, **Sensitive** and **Health**. Each finding has a single class. Sensitive includes manual labels, biometric, genetic and possible minors' data. |
| Category cards | **Identification**, **Contact**, **Health**, **Financial** and **Other**, each with the number of columns and files, connections and unreviewed findings, plus the entities detected. Health is marked **Experimental**. |
| **What Discover can't detect on its own** | Sensitive categories with no detector (ethnic origin, political or union affiliation, socioeconomic situation, ideology, religion, sexual life). Use **Label manually** to record them. |
| **What was looked at and what wasn't** | Coverage: units and connections scanned, sample size and units that could not be read. |

Figures count **units** (a column or a file), not rows. Click a class tile or category card to open **Findings** already filtered to that group.

---

## The Findings list

Open **Discover** → **Inventory** → **Findings**.

<!-- screenshot: Findings list filtered by category -->

The list is ordered with unreviewed findings first, then by score and hits. Each row shows:

| Column | Description |
|---|---|
| **Location** | Connection › schema › table and the column, or connection › bucket/container and the file path. Documents and images carry a **Document** or **Image** chip. |
| **Entity** | What was detected (for example RUT, Email, Phone number), with chips such as **Possible minor** or **Experimental** when they apply. |
| **Evidence in the sample** | Hits over the sample, for example *34 of 50 rows*. For documents the count is in *passages*, for images in *pages*. A low hit rate is marked *few matches*. |
| **Masked examples** | A few masked values. |
| **Status** | **Unreviewed**, **Confirmed** or **Discarded**. |
| **Last scan** | When the finding was last seen. |

Rows with a bar on the left are **manual labels**: they have no score or sample and are not reviewed, only changed or removed.

### Filters

| Filter | Options |
|---|---|
| **Class** | Personal, Sensitive, Health |
| **Category** | Identification, Contact, Health, Financial, Other |
| **Detection** | Automatic · pattern, Automatic · language model, Automatic · context, Manual label |
| **Status** | Unreviewed, Confirmed, Discarded, Manual label |
| **Connection** | Any connection with findings |
| **Minimum score** | Hides findings below that confidence score |

Turn on **Group by table or file** to group the rows by their table or file.

---

## Read a finding

Click a row to open the finding drawer.

<!-- screenshot: Finding drawer showing evidence and masked examples -->

| Section | Content |
|---|---|
| Header | Entity, status and detection level (for example *Automatic · Pattern*, *Automatic · own rule*). |
| **Full location** | Workspace, connection, schema/table/column or bucket/path, the scan code, date and sample, volume and class. |
| **Evidence in the sample** | The **Hit rate** meter. |
| **Masked examples** | Each example with **Masked value**, **Position** and **Shape**. |
| **Why it was detected** | The methods that matched and the rule set and rule version that produced the finding. |
| **History** | Every decision, with the person, email and date. |

### Detection methods

| Method | Meaning |
|---|---|
| Pattern | The value has the shape of this data type. |
| Check digit | The check digit is valid (for example the RUT módulo 11), so it is unlikely to be a random number. |
| Language model | A language model read it as a name or place. This is the noisiest method. |
| Official list | It matches an official list (Chilean communes). |
| Nearby words | Words near the value point to this data type. |
| Column name | The column name points to this data type. |

### Where evidence sits in documents and images

PDF, Word files and images have no columns, so each masked example says where it was found:

| Source | Location shown |
|---|---|
| PDF | *Page 3 · paragraph 2* |
| Word (DOCX) | *Table 1 · row 4 · cell 2*, or *Header* / *Footer* and paragraph |
| Image or scanned page | *Region left,top · width×height px* (plus the page, for scanned PDFs and TIFFs) |

### Warnings you may see

- **Health: sensitive data with experimental detection**: health detection relies on keywords and the shape of ICD-10 codes and does not understand clinical content. Review these first.
- **Possible data of minors**: the column may hold data of people under 18. Discover shows only the count, never dates or ages.
- **The language model has known noise**: common words (plants, products, streets) can be flagged as names or places. Check the hit rate before confirming.

---

## Review findings

Reviewing requires the **reviewer** or **admin** Discover role.

1. Open a finding.
2. In **Your decision: did the detector get it right?**, choose:
   - **Confirm** (key `C`): the column contains this kind of personal data. It stays in the inventory. Optionally tick **Justified processing** to tell legal the data is where expected and there is a reason to process it.
   - **Discard** (key `D`): the detector was wrong. Choose a reason and where to apply it.
3. Optionally add a note (up to 500 characters).
4. Click **Save and continue** to save and move to the next unreviewed finding, or **Skip**. Press `J` for the next finding and `Esc` to close.

**Discard reasons:** **False positive**, **Not personal data**, **Test data**.

**Apply the discard to:**

| Option | Effect |
|---|---|
| **This column** | Only this column and entity. |
| **Similar columns of this table** | Columns of the same table with similar names and the same entity. |
| **The whole connection** | Every current and future finding of this entity on the connection. Use it for test environments. |

Discards are re-applied on every scan. A discarded finding goes back to **Unreviewed** if a later scan sees clearly different evidence (hit rate or score changes noticeably). Every decision is logged with your user and date, and history is never deleted.

### Review in batches

1. Tick the rows (or a whole table or file when grouped).
2. In the bar that appears, click **Confirm** or **Discard…**.
3. Check the list in the confirmation dialog; for a discard pick a **Reason for all**.
4. Apply. Each finding stores the decision as if you reviewed it one by one.

When several RUT columns look like company RUTs, Findings shows a suggestion with **Review the N together** so you can discard them as *Not personal data* in one step.

---

## Label manually

Some sensitive categories cannot be detected automatically. To record them:

1. Click **Label manually** (requires reviewer role or higher).
2. Search for the connection, table or file and pick the column or file.
3. Choose one **Category** and write a note explaining what the unit contains.
4. Click **Save label**.

The label appears in Findings as a **Manual label** in the **Sensitive** class. Open it to **Change label** or **Remove label**; both actions are recorded in history.

---

## Export

1. In **Findings** (or **Export** on the By category screen), click **Export**.
2. Under **What to export**, choose:

| Option | Formats | Content |
|---|---|---|
| **Full inventory (one row per column or file)** | CSV, Excel .xlsx | Repository, location, entity, class, detection, hits, sample size, max score, volume, status, who decided and last-scan date. You can export **All** or **Confirmed only**. |
| **Summary by repository (volume, classes and exposure)** | CSV, Excel .xlsx | One row per repository with coverage, findings per class, review status, manual labels, exposure, impact and priority. |
| **Assessment report (PDF)** | PDF | Opens the printable report. See [Quality and reports](./quality-and-reports). |

3. Click **Export**.

Exports contain only counts and metadata, never original values or masked examples, and each export is logged in your name.

---

## Related pages

- [Scans](./scans)
- [Detection rules](./detection-rules)
- [Quality and reports](./quality-and-reports)
