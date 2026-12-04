---
title: "FAQ and troubleshooting"
description: "Answers to common questions about CRESTONE Discover."
sidebar_position: 12
---

# FAQ and troubleshooting

---

## Does Discover copy or store my personal data?

No. Discover reads data from your sources only while a scan runs. It keeps a masked example and a keyed hash (HMAC) of each piece of evidence, never the value itself. See [Overview](./overview).

## Do I need a new connection to scan a source?

No. Discover uses the connections you already created in Crestone. Any supported connection appears as a repository. See [Repositories and sources](./repositories-and-sources).

## A table or file shows as "Not scannable". Why?

The source type is not supported, or the object exceeds a limit (file size, number of pages, image size), or the file is encrypted or in an unknown format. The reason is shown next to the object. See [Repositories and sources](./repositories-and-sources).

## Should I run a sample scan or a full scan?

Start with a **sample** scan. It is fast and finds most personal data columns. Use a **full** scan when you need complete coverage, for example before an impact assessment or a data subject search. See [Scans](./scans).

## A finding is wrong. What should I do?

Open the finding and select **Discard** with a reason. Your decisions improve the precision shown on the quality screen. See [Findings and categories](./findings-and-categories) and [Quality and reports](./quality-and-reports).

## Data subject search returns nothing for a person I know is in a table

The search only uses data indexed by scans run after the feature was enabled, and only columns flagged as personal data. Rescan the repository and try again. See [Data subject search](./data-subject-search).

## I can't see Data subject search, or I can't edit the inventory

These screens and actions require the Discover **Admin** role. Ask an admin to change your role in **Access**. See [Getting started](./getting-started).

## Are the compliance inventory and impact assessments legally valid documents?

They are drafts that help you prepare them. Your data protection officer or legal team must review them before use.

## Which countries are supported?

Discover is multi-country. Detection uses rule sets per country, and Chile (Ley 21.719) is the first compliance profile. See [Detection rules](./detection-rules).
