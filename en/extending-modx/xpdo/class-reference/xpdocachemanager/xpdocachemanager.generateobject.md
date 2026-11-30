---
title: "xPDOCacheManager.generateObject"
_old_id: "1916"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.generateobject"
---

## xPDOCacheManager::generateObject

Generates a PHP representation of an `xPDOObject` — a string with `newObject()` and `fromArray()` calls.

- In xPDO 3.2.0 the caller is the transport build script (`_build/transport.data.php`), not cache providers.
- `$format` is ignored.
- `$generateRelated` is not implemented: its loop is an empty TODO stub.

## Syntax

``` php
mixed generateObject (object $obj, string $objName, [boolean $generateObjVars = false], [boolean $generateRelated = false], [string $objRef = 'this->xpdo'], [integer $format = xPDO\Cache\xPDOCacheManager::CACHE_PHP])
```

## Example

``` php
$cacheManager->generateObject($resource, 'resource');
```

## See Also

- [set](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.set "set")
- [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")