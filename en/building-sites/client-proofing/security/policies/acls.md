---
title: "ACLs"
description: "The access control lists of MODX: the five kinds of ACL, what a group gets with one, and how the role is compared with it."
_old_id: "9"
_old_uri: "2.x/administering-your-site/security/policies/acls"
---

## What is an ACL (Access Control List)?

An ACL (Access Control List) is a set of [Permissions](building-sites/client-proofing/security/policies/permissions "Permissions") attached to an object. [Wikipedia](http://en.wikipedia.org/wiki/Access_control_list) has the general background.

## Usage

MODX 3 has five kinds of ACL. Each of them is set on a tab of a User Group:

| Kind | What it restricts |
| --- | --- |
| Context ACL | The access to a context. |
| Resource Group ACL | The access to the resources of a resource group. |
| Element Category ACL | The access to the elements of a category. |
| Media Source ACL | The access to the files of a media source. |
| Namespace ACL | The access to the elements of a namespace. |

### Context ACL

A Context ACL is made of 4 parts:

- A [Context](building-sites/contexts "Contexts")
- A [User Group](building-sites/client-proofing/security/user-groups "User Groups")
- A [Minimum Role](building-sites/client-proofing/security/roles "Roles")
- An [Access Policy](building-sites/client-proofing/security/policies "Policies")

Assign an ACL to a Context to give every User in the User Group with at least the Minimum Role all Permissions in the Access Policy.

### Resource ACL

A Resource ACL restricts access to Resources (Documents, Weblinks, etc.) through Resource Groups. It has 5 parts:

- A [Resource Group](building-sites/client-proofing/security/resource-groups "Resource Groups")
- A [User Group](building-sites/client-proofing/security/user-groups "User Groups")
- A [Minimum Role](building-sites/client-proofing/security/roles "Roles")
- An [Access Policy](building-sites/client-proofing/security/policies "Policies")
- A [Context](building-sites/contexts "Contexts")

An ACL on a Resource Group affects every User in the specified group with at least the Minimum Role. It gives them the Resource Permissions (save, load, delete, etc.) from the Policy, on all Resources in the group.

## Manager publishing and multiple groups

The Published checkbox, publish/unpublish dates and the Publish/Unpublish actions in the tree require `publish_document` (and `unpublish_document`) in the manager context **`mgr`**.

That has a few practical consequences:

1. A policy that grants `publish_document` only on a frontend context (`web` or another site context) does **not** unlock manager publish controls. You need a Context Access ACL on **`mgr`**.
2. Resource ACL permissions `publish` / `unpublish` (on the [Resource Policy](building-sites/client-proofing/security/policies/permissions/resource-policy)) are a different ACL surface. The current manager publish UI and save path do not use them.
3. Multiple user groups still **OR** together for a given context. `checkPolicy` returns true when **any** matching Context Access ACL for that context grants the permission. You do not need every group to include publish.
4. A common trap: one shared group gives **Content Editor** (no publish) on `mgr`, and a second group puts a custom policy with publish on another context. The user is in both groups, but still cannot publish in the manager until `publish_document` exists on an **`mgr`** Context Access ACL.

To fix that setup, add Context Access for **`mgr`** on at least one of the user's groups. Use a policy that includes `publish_document` (and `unpublish_document` if needed). Leave Content Editor on the other group if you want. Flush sessions/permissions and retest.

See also [Administrator Policy](building-sites/client-proofing/security/policies/permissions/administrator-policy) (`publish_document`) and [Giving a User Manager Access](building-sites/client-proofing/security/security-tutorials/giving-a-user-manager-access). Background: [modxcms/revolution#14925](https://github.com/modxcms/revolution/issues/14925).

## See Also

1. [Security (ACLs)](building-sites/client-proofing/security)
2. [Users](building-sites/client-proofing/security/users)
3. [User Groups](building-sites/client-proofing/security/user-groups)
4. [Resource Groups](building-sites/client-proofing/security/resource-groups)
5. [Roles](building-sites/client-proofing/security/roles)
6. [Policies](building-sites/client-proofing/security/policies)
    1. [Permissions](building-sites/client-proofing/security/policies/permissions)
        1. [Administrator Policy](building-sites/client-proofing/security/policies/permissions/administrator-policy)
        2. [Resource Policy](building-sites/client-proofing/security/policies/permissions/resource-policy)
    2. [ACLs](building-sites/client-proofing/security/policies/acls)
    3. [Policy Templates](building-sites/client-proofing/security/policies/policytemplates)
7. [Security Tutorials](building-sites/client-proofing/security/security-tutorials)
    1. [Giving a User Manager Access](building-sites/client-proofing/security/security-tutorials/giving-a-user-manager-access)
    2. [Making Member-Only Pages](building-sites/client-proofing/security/security-tutorials/making-member-only-pages)
    3. [Creating a Second Super Admin User](building-sites/client-proofing/security/security-tutorials/creating-a-second-super-admin-user)
    4. [Restricting an Element from Users](building-sites/client-proofing/security/security-tutorials/restricting-an-element-from-users)
    5. [More on the Anonymous User Group](building-sites/client-proofing/security/security-tutorials/more-on-the-anonymous-user-group)
8. [Troubleshooting Security](building-sites/client-proofing/security/troubleshooting-security)
    1. [Resetting a User Password Manually](building-sites/client-proofing/security/troubleshooting-security/resetting-a-user-password-manually)
