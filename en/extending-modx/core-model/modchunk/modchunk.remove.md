---
title: "modChunk.remove"
description: "Delete the Chunk, firing OnChunkBeforeRemove and OnChunkRemove"
---

## modChunk::remove

Deletes the Chunk row with its composite records: property set links and element ACL entries. The method does not delete a static Chunk's source file. The `Element/Chunk/Remove` processor deletes it via `cleanupStaticFiles()` when the `static_elements_automate_chunks` setting is enabled and no other Chunk uses the same file.

Both events fire only when the Chunk's xPDO instance is a `modX`: `OnChunkBeforeRemove` before the deletion, `OnChunkRemove` after it succeeded. Each event receives a reference to the `chunk` and the `ancestors` array. The parent implementation checks the `remove` access policy first. A failed deletion is logged with `chunk_err_remove`.

## Syntax

``` php
boolean remove ([array $ancestors = []])
```

| Parameter | Type | Description |
|---|---|---|
| `$ancestors` | `array` | Records already deleted, so circular composite references do not loop. Default: `[]`. |

The method is declared in `modChunk` (`core/src/Revolution/modChunk.php`); the parent implementation is `modAccessibleObject::remove` (`core/src/Revolution/modAccessibleObject.php`).

## Example

``` php
$chunk = $modx->getObject('modChunk', ['name' => 'MyChunk']);
if ($chunk) {
    $chunk->remove();
}
```

## See Also

- [modChunk](extending-modx/core-model/modchunk)
- [OnChunkBeforeRemove](extending-modx/plugins/system-events/onchunkbeforeremove)
- [OnChunkRemove](extending-modx/plugins/system-events/onchunkremove)
