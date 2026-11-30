---
title: "Restricting an Element from Users"
description: "Hide an element of MODX from the users who may not edit it, with the access to its category."
_old_id: "486"
_old_uri: "2.x/administering-your-site/security/security-tutorials/restricting-an-element-from-users"
---

## Brief Summary

1. Create a Category or use an existing one
2. Place the Element you want to protect into your Category
3. Create a User Group or select an existing User Group
4. Add the users you want to see the Element to the User Group with the role of Member.
5. Add an Element Category ACL on the **Element Categories** tab (context: mgr, minimum role: Member (9999), access policy: Element)
6. Flush permissions and reload

## Step-by-step Explanation


### 1. Create a Category

Click the Elements tab in the left tree, then the Category icon in the toolbar. Or right-click "Categories" at the bottom and click "New Category". Save the category. An existing category works too.

### 2. Place the Element into the Category

Edit the Element and set its Category to the one from step 1.

### 3. Create a User Group

Go to the lock icon → **Access Control Lists** and open the **User Groups & Users** tab. Create a user group or select an existing one. Right-click it and select **Edit User Group**.

In the Access Wizard, set Context to "mgr" and pick the Category in Element Categories. The Users field lists Users to add to the group. Without the Wizard, right-click the new User Group and update it.

### 4. Add the Users to the User Group

With the group open, add the Users who should see the Element on the Users tab, with a role of **at least** Member. Or add a User from their editing page, on the Access Permission tab.

### 5. Add the Element Category ACL

Open the **Element Categories** tab in the group panel.

Click "Add Category" above the grid. Select:

- Category: the Category from step 1
- Minimum Role: Member
- Access Policy: Element
- Context: mgr

Save in the dialog, then save at the upper right.

### 6. Flush Permissions

Open the lock icon → **Flush Your Permissions**, then **Logout All Users**.

This forces everyone to log in again. The Element Category is then protected from Users outside the User Group you created.

## Hiding Specific Elements from Certain Users

To hide Elements from everyone outside the Administrator group, put them in a Category as above, then link it to Administrator. Open the group: the lock icon → **Access Control Lists** → **User Groups & Users** → right-click "Administrator" → **Edit User Group**. On the **Element Categories** tab, click "Add Category" and set:

- Category: the Category from step 1
- Minimum Role: Super User
- Access Policy: Element
- Context: mgr

Save in the dialog and at the upper right. Then use the lock icon → **Logout All Users**.

Now only the admin Super User sees the Elements.

## Special Case for Templates


You restricted a Template as above. Another User Group should edit Resources using it but not create them. It should see the Template's TVs, but has no access to the Template: the combobox shows the Template ID and no TVs. Add an ACL on that group (call it Editors) so it loads the Template and its TVs.

Open the Editors group: the lock icon → **Access Control Lists** → **User Groups & Users** → right-click "Editors" → **Edit User Group**. On the **Element Categories** tab, click "Add Category" and set:

- Category: the Category from step 1
- Minimum Role: Member
- Access Policy: Load Only
- Context: mgr

Save in the dialog and at the upper right. Have Editors log out and back in, or click **Logout All Users** in the top menu.

Editors will now see and edit the TVs for the Template in the protected Category. The Template stays hidden from users who are not in the Editors User Group.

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
