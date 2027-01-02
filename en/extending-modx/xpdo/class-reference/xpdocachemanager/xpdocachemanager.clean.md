---
title: "xPDOCacheManager.clean"
_old_id: "1918"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.clean"
---

## xPDOCacheManager::clean

Cleans a cache provider by flushing its contents. The default `xPDOFileCache` deletes all `.cache.php` files from the cache directory, not just expired entries. Returns `true` on success.

## Syntax

``` php
boolean clean ([array $options = array()])
```

## Example

``` php
$cacheManager->clean();
```

## See Also

- [refresh](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.refresh "refresh")
- [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")