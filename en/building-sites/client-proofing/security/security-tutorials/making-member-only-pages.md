---
title: "Making Member-Only Pages"
description: "Protect the pages of a MODX site so that only the members of a group can see them."
_old_id: "186"
_old_uri: "2.x/administering-your-site/security/security-tutorials/making-member-only-pages"
---

## The Steps

These steps hide front-end pages from everyone but chosen Users. They assume registration and login come from the [Login](/extras/login "Login") package. Manager visibility and editing are unaffected.

1. Create a Resource Group (the lock icon in the user menu → **Resource Groups** → **Create Resource Group**)
2. Link the member-only Resource to the Resource Group: edit the Resource, or drag it from the resource tree to the right.
3. Create a User Group (the lock icon in the user menu → **Access Control Lists** → the tab **User Groups & Users** → **Create User Group**)
4. Add a resource group entry on the **Resource Groups** tab (context: web, minimum role: Member (9999), access policy: Resource)
5. Add users to the user group with the role of Member. (the lock icon in the user menu → **Users**)
6. Flush permissions (**Flush Your Permissions**) and try it in another browser (not just another browser window: another browser)

## Access Wizard

The Resource Group wizard walks through the same steps with the same result.

### 1. Create a Resource Group

A [Resource Group](building-sites/client-proofing/security/resource-groups "Resource Groups") collects Resources you can link to User Groups and ACL entries.

Go to the lock icon in the user menu → **Resource Groups** and click **Create Resource Group**. A window similar to this should pop up: ![](create-resource-group.png)

| Section | Explanation | Tutorial Default |
| --- | --- | --- |
| Name | The name of the resource group that we're generating. Make it descriptive and easy-to-remember. | Protected |
| Contexts | The context where you want the rules to apply. For this tutorial, we only have one context, "web", and we only want to hide things there. | web |
| Automatically Give Administrator Group Access | Checking this box gives every user in the default administrator group access to the resource group. The default admin user is marked as a "sudo" user. A sudo user bypasses the checks of the policies, so they see every resource group whether or not the administrator group has access. Check the box if other administrators lack sudo and should see the resources in the group. | checked |
| Automatically Give Anonymous Access | Checking this box will give the anonymous user access to the resource group. When someone comes to your website and is not logged in, they are the anonymous user. We want to protect our pages from users who aren't logged in, so let's leave this box unchecked for this tutorial. | unchecked |
| Create Parallel User Group | You may not wish to have everyone who can view the member-only pages be in the administrator group (if you've checked the "Automatically Give Administrator Group Access" option). In this case, you can create another user group that has access to the resources in this resource group. Let's check that, as our members aren't administrators. | checked |
| Automatically Give Other User Groups Access | If you have any other user groups that you've defined previously to this tutorial to whom you want to give access, you can list them here. | |

### 2. Add Resources to the Resource Group

Tell MODX which Resources to protect. Stay on the Step 1 page (the lock icon → **Resource Groups**). Open the web context on the right and drag the pages into your Resource Group. Or edit each Resource, open the Resource Groups tab, and check **Access** on the "Protected" row.

### 3. Add Users to the User Group

Go to the lock icon → **Access Control Lists**. On the **User Groups & Users** tab, right-click "Protected" → **Add User to Group**. Choose the User in "Name" and "Member" as the Role. Roles set what a User can do inside the group; this tutorial needs no finer control. Click Save.

A Resource is protected when it belongs to one or more Resource Groups linked to a User Group by an ACL. Pages then stop showing for Users outside that link. The default response is 404. To return 401, give the anonymous user "load" permission on the Resource Group.

The page is not visible yet: the Resource Group has no ACL entry for the User Group.

If registration uses a websignup Snippet, make sure it puts new Users into the right User Group.

The User Group has no context access to the front-end context, web. Without it, the protected Resources stay hidden. Add that access next.

### 4. Add Context Access to the User Group

Go to the lock icon → **Access Control Lists**. Right-click the protected user group and select **Edit User Group**. Open the **Contexts** tab and click **Add Context Access**. The dialog has these fields: ![](context-access.png)

| Section | Explanation | Tutorial Default |
| --- | --- | --- |
| Context | The context being opened: web (public front end) or mgr (the manager). | web |
| Minimum Role | Roles the rule applies to. For everyone in the group, choose "Member - 9999". | Member - 9999 |
| Access Policy | Permissions the Users get. Different policies grant different abilities. | Administrator |

Make one rule: "web", "Member - 9999", "Load, List and View". To show the manager, add a second rule for mgr: "mgr", "Member - 9999", "Administrator". Those Users get admin access; choose "Content Editor" or "Developer" to limit it. Your own policy can be made on the **Access Policies** tab of **Access Control Lists**.

### 5. Flush Permissions

Flush permissions to apply the change: **Flush Your Permissions**. Test the front end in a different browser. Most failures come from testing in the same browser or skipping the flush.

If needed, clear the site cache, especially for the mgr context: Elements and Resources may cache their permissions.

## Still can't get it to work?

Check the steps and the flush. If the pages still fail, ask on the [MODX Community](https://community.modx.com).

Two references on the permission model: [Bob's permissions guide](http://bobsguides.com/revolution-permissions.html) covers it in depth; [Login.Basic Setup](/extras/login/login.tutorials/basic-setup "Login.Basic Setup") builds a basic "Members Only" area with the Login Snippet.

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
