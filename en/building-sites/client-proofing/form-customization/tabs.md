---
title: "Customizing Tabs"
description: "The regions of the form of a resource in MODX that Form Customization can hide or rename, and how to add a region of your own."
_old_id: "82"
_old_uri: "2.x/administering-your-site/customizing-the-manager/form-customization-sets/customizing-tabs-via-form-customization"
---

Form Customization hides or renames tabs of the Resource form and parts of them.

**When a Tab is not a Tab**
The **Regions** list in a Set (**Admin → Form Customization**) doesn't match the familiar "Document", "Settings", "Template Variables", and "Resource Groups" tabs one to one. Region ids refer to whole tabs or _parts_ of tabs.

## Tab Regions

| ID | Default Tab Title | Description |
| --- | --- | --- |
| modx-resource-settings | Document | A primary tab |
| modx-resource-main-left | | |
| modx-resource-content-above | | |
| modx-resource-content-below | | |
| modx-resource-main-right | | |
| modx-resource-main-right-top | | |
| modx-resource-main-right-middle | | |
| modx-resource-main-right-bottom | | |
| modx-page-settings | Settings | A primary tab |
| modx-page-settings-left | | |
| modx-page-settings-right | | |
| modx-page-settings-box-left | | |
| modx-page-settings-box-right | | |
| modx-panel-resource-tv | Template Variables | A primary tab |
| modx-resource-access-permissions | Resource Groups | A primary tab |

A Set bound to **Create Resource** offers two fewer Regions: `modx-resource-content-above` and `modx-resource-content-below`.

## Adding New Tabs

To add a tab, open the **Regions** tab of the Set and press **Create**. Give the Region an ID such as `my-new-tab` and a **Title**.

![](fc_new_tab.jpg)

Use that ID when referring to the Region — for example, when moving Template Variables into the new tab.

The id must be unique within the Set. Delete a Region you created with **Delete** in its context menu; the form's own Regions cannot be deleted.

## See Also

1. [Customizing the Manager](building-sites/client-proofing/form-customization)
2. [Form Customization Profiles](building-sites/client-proofing/form-customization/profiles)
3. [Form Customization Sets](building-sites/client-proofing/form-customization/sets)
   1. [Form Customization Rules](building-sites/client-proofing/form-customization/rules)
4. [Custom Manager Themes](building-sites/client-proofing/custom-manager-themes)
