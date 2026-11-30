---
title: "Dashboards"
description: "The Dashboard of MODX: the widgets on the page a user sees after logging in, the core widgets, and the personal copy each user gets."
---

## What a Dashboard Is

A Dashboard is the page that opens when a user logs in to the manager. The MODX logo in the top left leads to it as well. It holds widgets — boxes with content. A widget is a file, a Snippet, plain HTML, or PHP code, and widgets can be arranged in any order.

Each User Group is assigned a Dashboard. If a user belongs to two groups, the Primary Group's Dashboard is used; the Primary Group is set on the User editing screen.

## The Core Widgets

MODX ships seven widgets:

| Widget | Permission |
| --- | --- |
| MODX News Feed | — |
| MODX Security Feed | — |
| Who's Online | — |
| Configuration Check | — |
| Buttons | — |
| Recently Edited Resources | `view_document` |
| Updates | `workspaces` |

Users without these permissions don't see the last two.

## Customizable Dashboards

A Dashboard has a **Customizable** setting. When it is on (the default), MODX makes each user a personal copy of the widget layout the first time they open the Dashboard. Users can rearrange, add, remove, and resize widgets on their copy without affecting anyone else's Dashboard.

When **Customizable** is off, all users share the same layout and cannot change it.

A second setting, **Hide Left-Hand Trees**, hides the left-hand trees while the Dashboard is open.

### How Template Changes Propagate

The layout set on the Dashboards manager page is the **template** of a customizable Dashboard. Adding or removing widgets there reaches every user who already has a personal copy:

- **Widgets added** to the template appear for all users with a personal copy.
- **Widgets removed** from the template disappear from all personal Dashboards.

Template changes do not reorder existing widgets. A widget added to the template arrives at its default size and can appear at the top of the list, not at the size set in the template; the user drags it into place.

Closing a widget with its close button or adding one from the Dashboard affects only that user and leaves the template unchanged.

## Permissions

The Dashboards page and all widget actions require the permission `dashboards`. Any user with manager access sees a Dashboard.

## See Also

1. [Managing Your Dashboard](building-sites/client-proofing/dashboards/managing)
2. [Assigning a Dashboard to a User Group](building-sites/client-proofing/dashboards/usergroups)
3. [Creating a Dashboard Widget](building-sites/client-proofing/dashboards/creating-a-widget)
4. [Dashboard Widget Types](building-sites/client-proofing/dashboards/widget-types)
    1. [Dashboard Widget Type - File](building-sites/client-proofing/dashboards/widget-types/file)
    2. [Dashboard Widget Type - HTML](building-sites/client-proofing/dashboards/widget-types/html)
    3. [Dashboard Widget Type - Inline PHP](building-sites/client-proofing/dashboards/widget-types/inline-php)
    4. [Dashboard Widget Type - Snippet](building-sites/client-proofing/dashboards/widget-types/snippet)
