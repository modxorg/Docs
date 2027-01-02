---
title: "modResource.canPreviewResource"
description: "Check that a preview target exists and is not deleted"
---

## modResource.canPreviewResource

Checks that a preview target exists and is not deleted.

The first guard is the zero-id check `strpos($targetId, 0) === 0`: when the check matches, the method logs `resource_err_preview_no_zero_id` and returns `false`. In the current implementation the integer `0` is interpreted as the NUL byte, so this guard does not match an ID written with a leading digit `0`.

The target is then loaded; it must exist and not be deleted. Otherwise the method logs `resource_err_preview_target_not_found` or the matching `*_deleted` message and returns `false`.

Each failure path writes a `resource_err_preview_*` lexicon message to the error log. `$sourceId` only selects which message a failure logs. Self-previews — `$sourceId` equal to `$targetId` or not passed at all — get their own entries.

Only `getPreviewUrl()` calls it in core.

## Syntax

``` php
boolean canPreviewResource (int|string $targetId [, int|string|null $sourceId = null])
```

- `$targetId` _(int|string)_ ID of the Resource to be previewed
- `$sourceId` _(int|string|null)_ ID of the Resource the preview was requested from, by default `null`

## Example

``` php
$resource = $modx->getObject('modResource', array('id' => 5));
if ($resource->canPreviewResource(5)) {
    $url = $resource->getPreviewUrl();
}
```

## See Also

- [modResource](extending-modx/core-model/modresource)
- [modResource.getPreviewUrl](extending-modx/core-model/modresource/modresource.getpreviewurl)
