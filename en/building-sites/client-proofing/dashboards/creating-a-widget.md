---
title: "Creating a Dashboard Widget"
description: "Create a Dashboard Widget in MODX: the fields of a widget, the sizes it takes, and how to put it on a Dashboard."
---

## Creating a Basic Widget

On the Dashboards page (**Admin → Dashboards**), open the **Widgets** tab and click **Create**. The creation screen has these fields:

| Field | What it holds |
| --- | --- |
| **Name** | The name of the widget. It must be unique. |
| **Description** | A short description of the widget, used internally. |
| **Widget Type** | Select **HTML** for a first widget. |
| **Size** | One of seven sizes: Quarter, One Third, Half, Two Third, Three Quarters, Full Size and Double Size. |
| **Permission** | The manager permission a user needs for the widget to appear. Empty means the widget is shown to everyone. |
| **Namespace** | The Namespace to associate the widget with. Leave it at "core" unless you build an Extra. |
| **Lexicon** | The lexicon to load with the widget. The default is "core:dashboards". |
| **Properties** | Arbitrary properties of the widget, stored as JSON. A file widget reads them from `$scriptProperties['properties']`. A snippet widget does not receive them; use the snippet's own parameters. |

As you type the name, its translation from the widget's lexicon appears below the field — for example, `w_configcheck`.

Put this in the widget's content:

``` php
<p>Hello, world!</p>
```

![](dashboard-create1.png)

Save the widget.

### Assigning the Widget to the Default Dashboard

Back on the Dashboards page, open the **Dashboards** tab, right-click **Default** and choose **Edit**.

Click **Place Widget** above the widgets grid and select **Hello World** from the dropdown. To put it in position #2, drag it between **Configuration Check** and **MODX News Feed**:

![](dashboard-create2.png)

Save the Dashboard.

> [!NOTE]
> Adding a widget through the Dashboards manager page places it on the dashboard **template**. If the dashboard is [customizable](building-sites/client-proofing/dashboards "Dashboards"), the widget appears for all existing users of that dashboard and for new users.
>
> Adding a widget on the dashboard itself affects only the current user. Other users will not see it unless it is added to the template.
>
> A widget added to the template arrives at its default size and may appear first. Drag it into place.
>
> On large sites with many users, adding a widget to the template creates a placement record for every user with a personal copy of that dashboard, which can affect performance.

### Viewing the Widget

Click the MODX logo in the top left to see the widget on your Dashboard.

![](dashboard-create3.png)

## Removing a Widget

Remove a widget on the **Widgets** tab; this removes it from every Dashboard it was placed on. Widgets that ship with MODX cannot be removed.

## See Also

1. [Dashboards](building-sites/client-proofing/dashboards)
2. [Managing Your Dashboard](building-sites/client-proofing/dashboards/managing)
3. [Assigning a Dashboard to a User Group](building-sites/client-proofing/dashboards/usergroups)
4. [Dashboard Widget Types](building-sites/client-proofing/dashboards/widget-types)
    1. [Dashboard Widget Type - File](building-sites/client-proofing/dashboards/widget-types/file)
    2. [Dashboard Widget Type - HTML](building-sites/client-proofing/dashboards/widget-types/html)
    3. [Dashboard Widget Type - Inline PHP](building-sites/client-proofing/dashboards/widget-types/inline-php)
    4. [Dashboard Widget Type - Snippet](building-sites/client-proofing/dashboards/widget-types/snippet)
