---
title: "xPDO.fromCache"
description: "Get an object from the cache by signature."
_old_id: "1841"
_old_uri: "2.x/class-reference/xpdo/xpdo.fromcache"
---

## xPDO::fromCache

Retrieves a cached object or collection by its cache signature. `$signature` may be a string or an `xPDO\Om\xPDOCriteria` instance.

The method requires `xPDO::OPT_CACHE_DB`:

- with database caching disabled it returns `null` immediately;
- with no cache provider available it returns `false`.


## Syntax

``` php
mixed fromCache (string|xPDO\Om\xPDOCriteria $signature, [string $class = ''], [array $options = array()])
```

## Example

``` php
$data = $xpdo->fromCache($signature);
```

## See Also

- [xPDO.toCache](extending-modx/xpdo/class-reference/xpdo/xpdo.tocache "xPDO.toCache")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")