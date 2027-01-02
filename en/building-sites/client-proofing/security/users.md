---
title: "Users"
description: "The users of MODX: their fields, the flag of the superuser, the settings of a user, and the properties of the user on the front-end."
_old_id: "329"
_old_uri: "2.x/administering-your-site/security/users"
---

## What is a User?

A User is a login in MODX.

Users are assigned to User Groups, which carry [ACLs](building-sites/client-proofing/security/policies/acls "ACLs") that provide the access.

## The Superuser

The field `sudo` makes a user a superuser. Policy checks do not run for that user. The user sees everything, whatever the ACLs say.

Only a user with the permission `set_sudo` can grant it. The administrator of a fresh installation gets it.

## User Settings

A User Setting overrides a User Group Setting of the same key. The order is:

`System setting → Context setting → User group setting → User setting`

To edit the settings of a user, open the lock icon → **Users**, right-click the user and choose **Edit**, then open the **Settings** tab.

Settings can change only after the User exists: the Settings tab is absent from the create form and visible only to sudo. Log in as sudo to edit a User's settings.

<!-- MEDIA: screenshot-admin | nice | User settings tab of the user edit form, one setting row | Lock icon → Users → right-click the user → Edit → Settings tab; one synthetic setting row; log in as sudo. File: user-settings-tab.png -->

## Users in the Front-End

On the front end, a logged-in User's ID and username are available as [Properties](building-sites/properties-and-property-sets "Properties and Property Sets"):

``` php
[[+modx.user.id]] - Prints the ID
[[+modx.user.username]] - Prints the username
```

If a user is not logged in, the ID is 0 and the username is `(anonymous)` — the value of the `default_username` setting.

**Remember**
Logging into the _manager_ does not log you into the _web_ front end. Without a site login, the chain **system setting → context setting → user group setting → user setting** does not fully apply. [Code that reads a setting](extending-modx/xpdo/class-reference/xpdoobject/configuration-accessors/getoption "getOption") follows the same split.

## The Fields of a User

Fields of a User:

| Name           | Description                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| id             | User ID.                                                                                           |
| username       | Username.                                                                                     |
| password       | Encrypted password.                                                                                |
| cachepwd       | Cached password.                                                                              |
| class\_key     | User class. A user of a derived class inherits its behaviour.                        |
| active         | 1 or 0. If 0, the user cannot log in.                                            |
| remote\_key    | Key for remote authentication apps.                                                         |
| remote\_data   | JSON array of data for remote authentication apps.                                                      |
| hash\_class    | Class that hashes the password. MODX 3 default: `MODX\Revolution\Hashing\modNative`. |
| salt           | Stored salt. The shipped hasher `modNative` does not use this column.                         |
| primary\_group | Group the user gets the dashboard and access from.                          |
| session\_stale | Whether the session is stale. Becomes true when the password changes, so older sessions stop working. Managed by MODX; do not set it by hand. |
| sudo           | Whether the user is a superuser. See [The Superuser](#the-superuser).                                         |
| createdon      | Date the user was created.                                                                                |

A Profile is attached to the User. Its fields:

| Name             | Description                                                                                                                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| internalKey      | User ID.                                                                                                                                                                                                                               |
| fullname         | Full name.                                                                                                                                                                                                                        |
| email            | Email.                                                                                                                                                                                                                            |
| phone            | Phone number.                                                                                                                                                                                                                                 |
| mobilephone      | Cellphone number.                                                                                                                                                                                                                             |
| fax              | Fax number.                                                                                                                                                                                                                                   |
| blocked          | 1 or 0. If 1, the user cannot log in.                                                                                                                                                                    |
| blockeduntil     | Timestamp; until it passes, the user cannot log in.                                                                                                                                                                |
| blockedafter     | Timestamp; after it passes, the user cannot log in.                                                                                                                                                                |
| logincount       | Number of logins.                                                                                                                                                                                                               |
| lastlogin        | Last login.                                                                                                                                                                                                                 |
| thislogin        | Login time in the current session.                                                                                                                                                                                             |
| failedlogincount | Failed logins since the last successful one.                                                                                                                                                                          |
| sessionid        | Session ID that maps to the session table. Deprecated.                                                                                                                                                                              |
| dob              | Date of birth.                                                                                                                                                                                                                                |
| gender           | 0: neither, 1: male, 2: female.                                                                                                                                                                                                       |
| address          | Physical address.                                                                                                                                                                                                                             |
| country          | Country.                                                                                                                                                                                                                          |
| city             | City.                                                                                                                                                                                                                             |
| zip              | Zip or postal code.                                                                                                                                                                                                              |
| state            | State or province.                                                                                                                                                                                                       |
| photo            | The path to the picture of the user. It is shown in the header of the manager and is loaded through the Media Source of the setting `photo_profile_source` via the phpthumb connector, which requires an authenticated session in the context and the `view` permission on that Media Source. Anonymous visitors get a 401. If the user has no picture and the setting `enable_gravatar` is on, Gravatar is used. |
| comment          | Optional comment.                                                                                                                                                                                               |
| website          | Website.                                                                                                                                                                                                                          |
| extended         | JSON array for extra fields.                                                                                                                                                                                 |

## The Settings of the Accounts

| Setting                         | What it does                                                          |
| ------------------------------- | --------------------------------------------------------------------- |
| `passwordless_activated`        | Turns login by a magic link on. Off by default.                   |
| `passwordless_expiration`       | Lifetime of the magic link, in seconds. 3600 by default.          |
| `password_min_length`           | Minimum password length. 12 by default.                      |
| `password_generated_length`     | Length of a password MODX generates. 16 by default.          |
| `allow_multiple_emails`         | Whether a user may have several addresses.                            |
| `clean_phone_number`            | Whether the phone number is cleaned before it is saved. Not shipped by default; create the setting manually if needed. |
| `default_username`              | Name of the user that is not logged in. `(anonymous)` by default. |
| `enable_gravatar`               | Whether Gravatar is used when the user has no picture.                |
| `photo_profile_source`          | Media Source the picture of the user is loaded from.              |
| `unauthorized_page`             | Page an unauthorized user is sent to.                             |
| `access_context_enabled`        | Whether access to a context is checked at all.                    |
| `access_resource_group_enabled` | Whether access to a resource group is checked at all.             |

## Custom User Fields

To write your own User class, see [Extending modUser](extending-modx/custom-users "Extending modUser").

### Using Extended Fields

Values in the `extended` field return as an array:

``` php
/* get the extended field named "color": */
$fields = $profile->get('extended');
$color = $fields['color'];
/* set the color field to red */
$fields = $profile->get('extended');
$fields['color'] = 'red';
$profile->set('extended',$fields);
$profile->save();
```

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
