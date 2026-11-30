---
title: "Creating a Second Super Admin User"
description: "Create a second administrator of MODX, with the group and the role that give the rights."
_old_id: "74"
_old_uri: "2.x/administering-your-site/security/security-tutorials/creating-a-second-super-admin-user"
---

## The Problem

You want another User with full manager access and all the [Permissions](building-sites/client-proofing/security/policies/permissions "Permissions") of an Administrator. A second Administrator gets the keys to the _entire_ site: they can modify or delete your account. Check whether that fits what you need.

For manager access on a smaller scale, see [Giving a User Manager Access](building-sites/client-proofing/security/security-tutorials/giving-a-user-manager-access "Giving a User Manager Access"). The [Understanding MODX Revolution Security](http://vimeo.com/13856994) video covers complex permission schemes.

## The Solution


1. Create a new User: the lock icon in the user menu → **Users** → New User
2. Give the new User a unique username, password, and email.
3. Before saving the user, click the tab marked **Access Permissions** and click the button marked **Add User to Group**
    1. **User Group:**`Administrator`
    2. **Role:**`Super User`
4. Save the User. To change it later, go to the lock icon → **Users** and right-click the User.
5. Log into the manager from a different browser to verify it works.

## Why can't I add another Administrator with a different [Role](building-sites/client-proofing/security/roles "Roles"), e.g. a "Member"?

Log in under the other username with only "Member" and permission is denied. The reason is [Context Access](building-sites/contexts "Contexts") and [Access Policies](building-sites/client-proofing/security/policies "Policies"). To see it, open the lock icon → **Access Control Lists**, right-click the Administrator group → **Edit User Group**, then **Contexts**:

![](user-group-perms.jpg)

MODX has two contexts: **web** (the front end) and **mgr** (the manager). The table shows the _minimum_ role is Super User and the context's Access Policy is "Administrator".

### Minimum Role

The Context Access screen requires at least "Super User". "Member" is not enough, so an Administrator with only "Member" cannot log in.

### Roles

If the second Administrator has the _same_ privileges as you, their role is equivalent to yours. You don't need a new role.

The Access Policy says what a User with a given role can and cannot do.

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
