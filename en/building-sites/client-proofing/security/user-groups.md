---
title: "User Groups"
description: "The user groups of MODX: the permissions they carry, the five kinds of access they define, and the roles inside them."
_old_id: "328"
_old_uri: "2.x/administering-your-site/security/user-groups"
---

## What is a User Group?

MODX grants permissions to _User Groups_, not to individual Users. A User can belong to _multiple_ User Groups and needs at least one to have any permissions. What a User can do depends on those groups; other CMS's call this a "role".

To edit a group's permissions, open the lock icon → **Access Control Lists** and right-click a group, or create a new one.

A User Group can define access permissions to five areas:


- **Contexts** — access to the manager or to a front-end login portal.
- **Resource Groups** — access to a Resource Group.
- **Element Categories** — access to the elements of a category.
- **Media Sources** — access to certain folders on the filesystem or S3 buckets.
- **Namespaces** — access to the elements of a namespace.

## Managing Members

To add or remove Users from a group, edit the User: lock icon → **Users**, right-click the User, open "Access Permissions".

Another way is to go to the lock icon in the user menu → **Access Control Lists**. From there you see a tree of User Groups and their respective Users. Assign a User to a User Group by right-clicking on the User Group and either:

- Adding the User via the context menu item
- Editing the User Group and adding a User on the grid there

### Assigning Policies

Which policy to use:

- Policies assigned on the **Contexts** tab should be based on the standard Administrator policy.
- Policies assigned on the **Resource Groups** tab should be based on the standard Resource policy.
- Policies assigned on the **Element Categories** tab should be based on the standard Element policy.

### Group Settings

The Settings tab on a User Group defines [Setting](building-sites/settings) values inherited by every member. Resolution order: User Setting → User Group Setting → Context Setting → System Setting.

## Roles in User Groups

Roles inside a User Group are optional: a User can belong without one. Roles allow finer permission control than earlier MODX versions.

To let only Supervisors in "HR Department" access some Resources, create a Role "Supervisor" with authority below 9999 — say 3. Add Users to "HR Department" on the group's edit screen and assign that Role to the Supervisors.

Add a Resource Policy (the built-in one will do) to the Resource Group you are restricting:

![](ug-rg-grid1.png)

This ACL limits all Resources in the web context and the "TestResourceGroup4" group to "HR Department" Users with at least the Supervisor Role. Roles with lower authority numbers inherit the access: a Coordinator with authority 2 also passes this ACL.

### The Permissions of the Page

The groups page needs `usergroup_view` to see the list, `usergroup_new` and `usergroup_save` to create a group, `usergroup_edit` to change one, and `usergroup_delete` to delete one. To manage members, `usergroup_user_list` shows them and `usergroup_user_edit` adds and removes them.

### Assigning User Groups and Roles in Code

To assign a User Group from PHP, see [modUser](extending-modx/core-model/moduser). In the manager, use the steps above.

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
