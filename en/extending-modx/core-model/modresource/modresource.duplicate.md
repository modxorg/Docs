---
title: "modResource.duplicate"
description: "Duplicate a Resource with its TVs and groups"
---

## modResource.duplicate

Creates a copy of the Resource with a fresh ID. The method keeps the `pagetitle` unless `newName` or `prefixDuplicate` is given. The publication fields follow `publishedMode`. The method copies Template Variable values and Resource Group memberships too.

The method returns the new `modResource`. When the copy cannot be saved, it returns the `resource_err_duplicate` lexicon string. Outside `modX`, it returns `false`. The method duplicates children recursively unless `duplicateChildren` is disabled. Recursion stops when the user lacks the `add_children` policy. When `add_children` is missing, the method returns the already-saved copy without its descendants.

## Syntax

``` php
mixed duplicate ([array $options = array()])
```

| Parameter | Type | Description |
| --- | --- | --- |
| `newName` | string | pagetitle for the copy |
| `prefixDuplicate` | boolean | prefix the pagetitle with the `duplicate_of` lexicon entry |
| `publishedMode` | string | `preserve` (default), `publish` or `unpublish` |
| `overrides` | array | field values merged into the copy |
| `parent` | int | parent of the copy, by default the same parent |
| `preserve_alias` | boolean | keep the original alias instead of rebuilding it, by default `false` |
| `preserve_menuindex` | boolean | keep the original menuindex instead of appending, by default `false` |
| `global_duplicate_uri_check` | boolean | check alias uniqueness across all contexts, by default `false` |
| `duplicateChildren` | boolean | duplicate descendants as well, by default `true` |

## Example

``` php
$resource = $modx->getObject('modResource', array('id' => 5));
$copy = $resource->duplicate(array(
    'newName' => 'foobar copy',
    'publishedMode' => 'unpublish',
));
```

## See Also

- [modResource](extending-modx/core-model/modresource)
- [modResource.getAliasPath](extending-modx/core-model/modresource/modresource.getaliaspath)
