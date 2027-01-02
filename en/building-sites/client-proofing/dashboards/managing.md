---
title: "Managing Your Dashboard"
description: "Edit a Dashboard in MODX: assign and arrange the widgets, create a Dashboard of your own, and keep the template of a customizable Dashboard in order."
---

## Editing a Dashboard

On the Dashboards page (**Admin → Dashboards**), the first tab lists the Dashboards — usually only **Default**. Right-click a row and choose **Edit**.

Below the name and description fields is the widget grid. Drag widgets to reorder them, add them with **Place Widget**, or remove them with a right-click:

![](dashboard-edit.png)

You cannot rename **Default** in the form, but you can edit its description. It is the Dashboard a user gets when no group assigns another one.

## Creating and Removing a Dashboard

![Dashboards grid with Default and Studio, Create button and open row menu](dashboard-list.png)

Use **Create** to make a Dashboard of your own. A Dashboard's context menu also has **Duplicate** and **Delete** next to **Edit**. **Duplicate** copies the widgets and their placement; you can change the copy.

**Default** cannot be deleted.

Filter the grid by User Group to find the Dashboard a group uses.

## Template vs Personal Changes

Changes on this page update the Dashboard **template**. On [customizable Dashboards](building-sites/client-proofing/dashboards "Dashboards"), they reach every user with a personal copy:

- **Adding a widget** here shows it to all existing users of that Dashboard.
- **Removing a widget** here removes it from all personal Dashboards.

On the dashboard page itself, a widget's close button or adding a widget affects only the current user.

A widget added to the template arrives at its default size and may appear first. Users drag it into place.

## Permissions

Every action on this page requires the permission `dashboards`.

## See Also

1. [Dashboards](building-sites/client-proofing/dashboards)
2. [Assigning a Dashboard to a User Group](building-sites/client-proofing/dashboards/usergroups)
3. [Creating a Dashboard Widget](building-sites/client-proofing/dashboards/creating-a-widget)
4. [Dashboard Widget Types](building-sites/client-proofing/dashboards/widget-types)
    1. [Dashboard Widget Type - File](building-sites/client-proofing/dashboards/widget-types/file)
    2. [Dashboard Widget Type - HTML](building-sites/client-proofing/dashboards/widget-types/html)
    3. [Dashboard Widget Type - Inline PHP](building-sites/client-proofing/dashboards/widget-types/inline-php)
    4. [Dashboard Widget Type - Snippet](building-sites/client-proofing/dashboards/widget-types/snippet)
