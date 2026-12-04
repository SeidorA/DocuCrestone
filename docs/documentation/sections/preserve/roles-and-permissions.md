---
title: "Roles and permissions"
description: "Who can see Preserve, who can scan and extract, and who can only read the archive."
sidebar_position: 10
---

# Roles and permissions

Access to Preserve is decided by three things: the organization's **license**, the user's **role** (module level and internal permissions) and **workspace membership**.

:::note
The names of the Preserve roles are still being defined and may change in a later version. This page describes the access levels and permissions as they work today.
:::

---

## License

Preserve must be enabled for the organization by its own license. Without it, nobody sees Preserve, including superadmins, and opening a Preserve link shows **Preserve is not enabled for your organization**. See [Limits and FAQ](./limits-and-faq.md).

---

## Workspace membership

Preserve works **per workspace**. You only see the archives, extractions, scans and connections of the workspaces where you are an active member. An archive of another workspace is not visible, even by its link.

---

## Module level and permission

Each role has a level on the Preserve module, set in **Settings** → **Roles** (see [Roles & Permissions](../Settings/rol.md)):

| Level | What the role can do in Preserve |
|---|---|
| **No access** | Preserve does not appear. |
| **View** | Read everything: overview, historical vaults, source inventory (including opening a table's fields), extractions and their reconciliation, checks and datasets. Run **SAP transactions** over queryable archives. |
| **Operate** | Everything in **View**, plus what the internal permission allows. |

Preserve has one internal permission: **manage Preserve (scan and extract)**. Checking it lets the role operate the module. With it, the role can also:

- **Scan the source** and cancel a running scan.
- Compute the plan and **Start extraction**.
- **Re-extract** missing rows.
- Change the **query connection** of an archive.

Buttons the role cannot use are disabled (for example **Re-extract the N rows**).

The tenant **superadmin** always operates Preserve.

### Summary

| Action | View | Operate with manage Preserve |
|---|---|---|
| See archives, inventory, extractions, checks | Yes | Yes |
| Run SAP transactions and view their query | Yes | Yes |
| Scan or cancel a scan | No | Yes |
| Start an extraction | No | Yes |
| Re-extract missing rows | No | Yes |
| Change the query connection | No | Yes |

:::note
Roles created before module levels existed keep the access they had: a role with **manage Preserve (scan and extract)** operates Preserve; any other role can view it.
:::

---

## The jobs and nodes of an archive

The jobs and nodes Preserve creates are ordinary Crestone jobs and nodes, visible in **Jobs**, **Nodes** and **Monitor** to whoever has those permissions. Editing or deleting one asks for confirmation, because it belongs to a Preserve archive. See [Extractions](./extractions.md).

---

## Users on the destination

Crestone roles control what people can do in Crestone. The archive itself is protected in the destination by using two database users:

- The **load user** (the **Destination** connection) creates and writes the archive.
- The **query user** (the **Query connection**) only reads it. SAP transactions read the archive with this user.

Nothing that reads the archive from Crestone can then modify it. Preserve cannot prevent someone with another user from changing the tables outside Crestone: the destination belongs to your organization, and so does its access control. See [Archives](./archives.md).

---

## Related pages

- [Getting started](./getting-started.md)
- [Limits and FAQ](./limits-and-faq.md)
