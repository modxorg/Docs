---
title: "modChunk.getContent"
description: "Get the source content of this chunk"
---

## modChunk::getContent

Returns the source content of this Chunk. The content contains raw tags; see [Parsing MODX Tags](extending-modx/parsing-tags).

## Syntax

``` php
string getContent ([array $options = array()])
```

| Parameter | Type | Description |
|---|---|---|
| `$options` | `array` | Optional. The `content` key sets the content instead of reading stored content, but only while the content is not yet set. Default: `[]`. |

The method is inherited from `modElement` (`core/src/Revolution/modElement.php`); `modChunk` does not declare it. For a static Chunk, the method reads the source file and writes it back with `save()` if the file differs from the stored content. The write-back runs only for instances loaded from the database (`!isNew()`).

## Example

``` php
$chunk = $modx->getObject('modChunk',array('name' => 'MyChunk'));
if ($chunk) {
  $content = $chunk->getContent();
}
```

## See Also

- [modChunk](extending-modx/core-model/modchunk)
- [modChunk.setContent](extending-modx/core-model/modchunk/modchunk.setcontent)
- [Parsing MODX Tags](extending-modx/parsing-tags)
