---
title: "xPDOCacheManager.refresh"
_old_id: "1919"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.refresh"
---

## xPDOCacheManager::refresh

Refreshes cache providers. In plain xPDO, an empty `$providers` array refreshes only the providers already created by this manager, calling `clean()` for each. In MODX the method is overridden by `modCacheManager`: it rebuilds the cache partitions and fires the `OnCacheUpdate` event.

`$results` is filled by reference with the outcome for each provider (partition). The method returns `true` when none of the results is `false`.

## Syntax

``` php
boolean refresh ([array $providers = array()], [array &$results = array()])
```

## Example


``` php
$results = array();
$ok = $cacheManager->refresh(array(), $results);
```

## See Also

- [clean](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.clean "clean")
- [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")
