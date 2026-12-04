---
title: Detection rules
description: Choose which country rule sets Discover uses and create your own detection rules.
sidebar_position: 6
---

# Detection rules

Discover decides what counts as personal data with **detection rules**, grouped into **rule sets**. Built-in sets ship with Discover and cover specific countries or industries; each workspace also has its own custom set, **Workspace rules**, for rules you write.

Open **Discover** → **Scanning** → **Detection rules**.

<!-- screenshot: Detection rules screen with the list of rule sets -->

> **Note:**
> Changes apply from the **next scan**. Every finding records the set and rule version that produced it, so past findings are never rewritten.

---

## Rule sets

Discover is multi-country: detection for each country ships as its own set, so new countries are added as new sets. Chile is the initial focus.

| Set | Coverage |
|---|---|
| `cl-core` | Chile: RUT (with check digit), phone numbers, addresses, communes. |
| `ar-core` | Argentina identifiers. |
| `es-core` | Spain: NIF, NIE, passport. |
| `us-core` | United States identifiers (SSN, passport, driver license and others). |
| `global-core` | Country-independent data: email, phone, payment card, IBAN, IP address and others, plus names, places and organizations from the language model. |
| `fin-core` | Financial view: payment card, IBAN, bank and routing numbers. |

The sets available in your installation depend on your detector version; the **Rule sets** table always shows the current list.

| Column | Description |
|---|---|
| **Set** | Name of the set. |
| **Origin** | **Built-in** (read-only) or **Custom** (your workspace rules). |
| **Country** | Chile, Argentina, Spain, United States, or **Global**. |
| **Version** | The version your workspace runs. An **Upgrade available** chip appears when a newer one exists. |
| **Rules** | Number of rules in the set. |
| **Enabled** | Whether scans in this workspace use the set. |

Click a set to see its rules (rule, entity, class, version, status) and, for built-in sets, which individual rules are enabled.

> **Note:**
> If the detector is unavailable, the screen shows **Built-in sets are unavailable** and lists only your custom rules.

---

## Enable or disable sets and rules

Requires the **admin** Discover role.

1. In **Rule sets**, use the **Enabled** switch of a set.
2. To turn off a single built-in rule, open the set and switch off that rule.

Only active rules of enabled sets run in scans.

---

## Upgrade a built-in set

Upgrades are never automatic.

1. Open a set marked **Upgrade available**.
2. Click **Review upgrade**.
3. Review **Added rules**, **Changed rules** (with the fields that changed) and **Removed rules**. Rules you had disabled stay disabled.
4. Click **Accept upgrade** (admin only). The new definitions apply from the next scan.

---

## Create a custom rule

Requires the **admin** role.

1. Click **New rule**.
2. Fill in the fields:

| Field | Description |
|---|---|
| **Rule name** | A readable name. |
| **Entity** | Letters, digits, spaces and underscores (for example `PLAN_CODE`). |
| **Class** | Personal, Sensitive or Health. |
| **Method** | **Patterns and values** or **Keywords in column name**. |
| **Patterns** | Name, regular expression and score (0–1) for each pattern. Use **Add pattern** for more. |
| **Values (optional)** / **Score for values** | A list of exact values to match. |
| **Validators** | Extra checks such as a check digit or a number range. **On failure**: **Drop the match** or **Lower the score**. |
| **Context words (optional)** | Words near a value that add confidence. |
| **Column context (optional)** | Only match in columns whose name contains one of these words. |

3. Use **Test on a sample** to run the rule against a real column of a connection. The test uses a masked sample, like a scan, and never shows original values (reviewer role or higher).
4. Click **Save draft**, or **Save and activate** to use it from the next scan.

**Limits on patterns:** at most 20 patterns of up to 500 characters; no repeated groups, backreferences or lookarounds; a pattern must not match an empty value. These limits protect scans from slow expressions.

---

## Customize a built-in rule

Built-in rules are read-only.

1. Open the rule and click **Clone to customize** (or **Clone set** to clone the whole set).
2. The copy is created as a draft in **Workspace rules**. Patterns that use features your own rules cannot use appear as **Locked patterns**: they keep running exactly as shipped.
3. Edit, activate the copy and disable the original rule if you want to replace it.

---

## Versions and lifecycle

Open a custom rule to see its definition and **Version history**.

| Action | Effect |
|---|---|
| **Edit (new version)** | Creates a new draft version. The active version keeps running until you activate the new one. |
| **Activate** (in version history) | Makes that version the one scans use. |
| **Archive** | The rule stops running; its findings keep their review status. |
| **Restore** | Brings an archived rule back. |
| **Delete** | Only for rules that never ran. A rule that already ran must be archived instead. |

---

## Export and import

- **Export set** or **Export** on a rule downloads a YAML file. Exports never contain findings or personal data. Any role can export.
- **Import rules** (admin) accepts a Discover rules file or a plain Presidio recognizer file in YAML or JSON (up to 256 KB and 200 rules).

To import:

1. Click **Import rules** and choose the file.
2. Check the report: **Will be created**, **Will get a new version**, **Unchanged**, **Conflicts**, **Errors**. Nothing is written yet.
3. For rules **Already in this workspace**, choose **New version of the existing rule** or **Import as a copy**.
4. Click **Apply import**. Importing is all or nothing: fix any errors and upload again.

Imported rules always arrive as drafts.

---

## Related pages

- [Scans](./scans)
- [Findings and categories](./findings-and-categories)
- [Quality and reports](./quality-and-reports)
