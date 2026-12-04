---
title: "Data subject search"
description: "Find where a person's identifiers appear in the scanned data, to answer access, rectification, erasure and other ARCOP requests."
sidebar_position: 11
---

# Data subject search

**Data subject search** tells you **where** a person's identifier (for example a RUT or an email address) appears in the data Discover has scanned: which repository, table or file and column, and how many times. It never shows the data itself.

Use it as the starting point to answer data subject requests. Open it from the sidebar: **Compliance › Data subject search**. It is available to admins only.

> **Note:** Results show where an identifier was found in scanned data only. They are a starting point for your response, not legal advice; the handling of each request should be reviewed by your DPO or legal team.

---

## 1. Legal context

Ley 21.719 (arts. 4 to 11 of Ley 19.628 as amended) gives data subjects the **ARCOP** rights: access, rectification, erasure (*cancelación*), objection and portability. Other countries have equivalent rights. To answer such a request you first need to know where the person's data is; this page answers that question.

---

## 2. Supported identifiers

| Identifier type | Country | Example |
|---|---|---|
| Chile RUT / RUN | Chile | `12.345.678-5` |
| Argentina DNI | Argentina | `12.345.678` |
| Argentina CUIT / CUIL | Argentina | `20-12345678-6` |
| Spain DNI / NIF | Spain | `12345678Z` |
| Spain NIE | Spain | `X1234567L` |
| Mexico CURP | Mexico | `GOMC800101HDFRRR00` |
| Brazil CPF | Brazil | `123.456.789-09` |
| US Social Security number | United States | `123-45-6789` |
| Email address | Global | `name@example.com` |
| Phone number | Global | `+56912345678` |

- Dots, hyphens and spaces do not matter.
- Check digits are validated. An identifier with a wrong check digit is rejected and not searched.
- Phone numbers without a country code are read as numbers of the configured default country (Chile by default).

---

## 3. Search for a person

1. In **Search a person**, choose the **Identifier type**.
2. Type the **Identifier**.
3. In **Request it answers**, pick the request: **Access request**, **Rectification request**, **Erasure request**, **Objection request**, **Portability request** or **Other**.
4. Select **Search**.

The identifier field is cleared after each search.

<!-- screenshot: Data subject search form and results -->

### Results

The summary shows **Found in N locations · M occurrences**, or **Not found in the indexed data**.

| Column | Content |
|---|---|
| **Repository** | Connection where the identifier was found. |
| **Table or file** | Table, or file path. |
| **Column** | Column (empty for documents). |
| **Entity** | Detected entity type. |
| **Occurrences** | How many times it appears there. |
| **Last scan** | Last scan of that location. |
| **Review** | Status of the related finding; links to the findings. |

If some locations were last scanned in sample mode, a notice reminds you that other rows of those tables were not indexed.

### Export

Select **Excel** or **CSV** to download the locations. The export includes the search reference and purpose, but **not** the identifier.

---

## 4. What is indexed

Discover builds the search index while scans run:

- Only columns and documents flagged with an identifier entity are indexed.
- **Sample** scans index the sampled rows only; **Full** scans index every row. See [Scans](./scans).
- A complete rescan replaces what a table held before, so a person deleted at the source stops matching after the next scan. A partial scan (stopped by size or time limits) only adds entries.
- Very large tables have a cap on indexed identifiers per object.

The **What is indexed** box shows **Identifiers indexed**, **Columns and files** and **Last indexed**.

> **Note:** Scans made before this feature was enabled are not indexed. Rescan those repositories to make them searchable.

---

## 5. Privacy guarantees

- The identifier is sent to the server only in the request body, hashed in memory with a secret per-tenant key, and **never stored, logged or returned**.
- The index holds keyed hashes and counts only, never values.
- Index hashes cannot be matched with finding evidence hashes, audit references, or other tenants.

If the server has no hash key, the page shows **Discover is not configured** and searches are not possible. If indexing is off, the page shows **Indexing is off**: existing entries can still be searched, but new scans do not add identifiers.

---

## 6. Limits and audit

Because a search reveals whether a person is in your data, it is **restricted and audited**:

| Control | Detail |
|---|---|
| **Admin only** | Requires the Discover Admin role. |
| **Rate limit** | 20 searches per user per hour (default). Past it: "Search limit reached. Try again later." The page shows how many searches you have used. |
| **Audit** | Every search is recorded, including invalid identifiers and attempts over the limit. |

The **Search audit** table shows the last 200 searches:

| Column | Content |
|---|---|
| **When** | Date and time. |
| **Who** | User email. |
| **Identifier type** | Kind searched. |
| **Purpose** | Request it answered. |
| **Outcome** | **Searched**, **Invalid identifier** or **Over the limit**. |
| **Locations** | Number of locations found. |
| **Reference** | Short reference that repeats when the same person is searched again, without revealing the identifier. |
