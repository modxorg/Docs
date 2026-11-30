---
title: "Policies"
description: "The access policies of MODX: the twelve that ship with the core, and the template that decides what a policy may hold."
_old_id: "243"
_old_uri: "2.x/administering-your-site/security/policies"
---

## What is an Access Policy?

An Access Policy is a list of [Permissions](building-sites/client-proofing/security/policies/permissions "Permissions"), defined in the manager. By default MODX comes with twelve pre-configured Access Policies:

| Policy | What it is | Policy Template |
| --- | --- | --- |
| Administrator | Context administration policy with all default permissions. | AdministratorTemplate |
| Content Editor | Context administration policy with limited, content-editing related Permissions, but no publishing Permissions (`publish_document` / `unpublish_document`). | AdministratorTemplate |
| Context | A standard Context policy that you can apply when creating Context ACLs for basic read/write and view\_unpublished access within a Context. | ContextTemplate |
| Developer | Context administration policy with all permissions of the administrator, except the administrative and the security ones. | AdministratorTemplate |
| Element | MODX Element policy with all attributes. | ElementTemplate |
| Hidden Namespace | Hides a namespace from the lists. It grants only `view` and denies `load` and `list`. | NamespaceTemplate |
| Load Only | A minimal policy with permission to load an object. | ObjectTemplate |
| Load, List and View | Provides load, list and view permissions only. | ObjectTemplate |
| Media Source Admin | Media Source administration policy. | MediaSourceTemplate |
| Media Source User | Media Source user policy, with basic viewing and using - but no editing - of Media Sources. | MediaSourceTemplate |
| Object | An Object policy with all permissions. | ObjectTemplate |
| Resource | MODX Resource Policy with all attributes. | ResourceTemplate |

A policy's Policy Template decides which Permissions it can hold: it's the checkbox list you see when creating the policy. See [Policy Templates](building-sites/client-proofing/security/policies/policytemplates "Policy Templates").

**Duplicate a default policy before you change it**
The 3.x upgrade changes only the description of core policies; it does not recreate them.

## The Permissions of the Page


The policies page needs `policy_view` to see the list, `policy_new` and `policy_save` to create a policy, `policy_edit` to change one, and `policy_delete` to delete one. Templates need `policy_template_view`, `policy_template_new`, `policy_template_save`, `policy_template_edit` and `policy_template_delete`.

## Creating and Editing

To create an Access Policy in the manager, navigate to

> the lock icon in the user menu → **Access Control Lists** → the tab **Access Policies**

Add new policies there. Right-click a policy to edit it.

## Usage

Three default uses:

### Context Access

Assign an Access Policy as an [ACL](building-sites/client-proofing/security/policies/acls "ACLs") to a Context and User Group with a Minimum [Role](building-sites/client-proofing/security/roles "Roles"). Every User in that group with at least the Minimum Role can use the Policy's Permissions in that Context.

The default ["Administrator" Policy](building-sites/client-proofing/security/policies/permissions/administrator-policy "Permissions - Administrator Policy") contains all the [Permissions](building-sites/client-proofing/security/policies/permissions "Permissions") used in a Context ACL. Duplicate it when creating a custom policy to restrict manager users.

Manager publish controls require `publish_document` on a Context Access ACL for the **`mgr`** context. Policies attached only to another context do not unlock those controls. Details: [ACLs: Manager publishing and multiple groups](building-sites/client-proofing/security/policies/acls#manager-publishing-and-multiple-groups).

### Resource Group Access

Policies can also form Resource ACLs, limiting access to Resources by Role and Resource Group. The default ["Resource" Policy](building-sites/client-proofing/security/policies/permissions/resource-policy "Resource Policy") contains the basic Permissions used in a Resource Group ACL.

Assign the "Resource" policy to a Resource Group such as 'HR Documents', then give the "HR Department" User Group access to it through a Resource ACL:

![](acl-rg1.png)

Only Users in "HR Department" can access Resources in "HR Documents".

### Element Categories

An ACL on a Category restricts which Users see its Elements. To let only the 'Developers' User Group see Elements in the 'Gallery' Category, add an ACL on the group's **Element Categories** tab:

![](acl-ecat1.png)

## Examples

A custom policy:

![](policy1.png)

Its permissions:

![](policy1-perm.png)

The Permissions you check here are the ones the Policy grants to Users.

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
