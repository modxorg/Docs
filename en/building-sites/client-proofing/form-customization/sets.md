---
title: "Sets"
description: "A Form Customization set in MODX: the page it applies to, the template and the condition it is restricted by, and the three grids of rules it holds."
_old_id: "134"
_old_uri: "2.x/administering-your-site/customizing-the-manager/form-customization-sets"
---

## What is a Form Customization Set

A Form Customization Set is a collection of Rules applied to one manager page (action). A Set can be marked inactive so it doesn't load.

A set is bound to one of three actions: **Create Resource**, **Edit Resource** or **Create & Edit Resource**. See [Customizing the Manager](building-sites/client-proofing/form-customization "Customizing the Manager").

### Restricting to a Template

Select a Template to restrict the Set to Resources that use it. A Set without a Template runs for all Resources. On Create Resource, MODX chooses the Template first, using `automatic_template_assignment`: by default, the Template of the last created sibling Resource; with `parent` or `system`, the parent's Template or `default_template`.

A Template also limits the editable Template Variables to those assigned to it.

### Using Constraints

A Constraint limits a Set to a value. With field `parent` and value `123`, it applies to all direct children of Resource 123. With `class_key` and `MODX\Revolution\modWebLink`, it applies to all WebLinks on the Set's page.

Fill in both parts; with only one, the Set won't save.

The value can be a comma-separated list; the Constraint then applies to any listed value.

The value is compared with the Resource field as is. `class_key` holds the full class name with its namespace.

## Making Set Rules

Edit Rules in the grids on the Set editing page: **Set Information and Fields**, **Regions**, and **Template Variables**. Save with the button at the top right.

Changing the Set's Template reloads the page and rebuilds the TV list.

### Adjusting Fields

On the **Set Information and Fields** tab, change a field's visibility, Label, or default value. Leave a field blank to restore its normal Label.

The Fields grid shows the names used by the form: `id`, `pagetitle`, `alias`, `longtitle`, `description`, `introtext`, `modx-resource-content`, `published`, `deleted`, `publishedon`, `pub_date`, `unpub_date`, `template`, `hidemenu`, `menutitle`, `link_attributes`, `menuindex`, `class_key`, `content_type`, `parent-cmb`, `content_dispo`, `isfolder`, `show_in_tree`, `hide_children_in_tree`, `alias_visible`, `uri_override`, `uri`, `richtext`, `cacheable`, `searchable`, `syncsite`.

### Hiding or Renaming Regions

On the **Regions** tab, change a Region's visibility or title, or create a new Region for the editing page.

See [Customizing Tabs](building-sites/client-proofing/form-customization/tabs "Customizing Tabs").

### Adjusting Template Variables

On the **Template Variables** tab, change a TV's Label, default value, visibility, or Region.

To move a TV, set its Region field to the target Region's id. The 'Region Rank' column orders the TV among the other TVs moved into that Region.

Rules apply in a fixed order: moving TVs comes last, so a TV can move into a Region the same Set just created. See [Form Customization Rules](building-sites/client-proofing/form-customization/rules "Form Customization Rules").

## Editing Sets via XML

Right-click a Set on the Profile editing page to export it to XML and download the file. Edit the file, then import it with the button on the Sets grid. Use this to keep identical Sets across sites or to work outside the UI.

Importing creates a **new** Set; it does not overwrite existing ones. Deactivate the older Sets yourself.

**The rules of the TVs do not survive the import**
The importer writes the rules of a TV under the bare id of the variable. Everything that reads them looks for the id with the prefix `tv`. Re-enter the TV Rules by hand in the Set grids.

## See Also

1. [Customizing the Manager](building-sites/client-proofing/form-customization)
2. [Form Customization Profiles](building-sites/client-proofing/form-customization/profiles)
3. [Form Customization Rules](building-sites/client-proofing/form-customization/rules)
4. [Customizing Tabs](building-sites/client-proofing/form-customization/tabs)
5. [Custom Manager Themes](building-sites/client-proofing/custom-manager-themes)
