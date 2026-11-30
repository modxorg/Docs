---
title: "xPDOCacheManager.getOption"
_old_id: "1911"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.getoption"
---

## xPDOCacheManager::getOption

Gets an option value. `$key` is a string or an array of keys; an array returns an array of values.

Lookup order:

1. `$options` passed with the call.
2. The cache manager's own options.
3. `$xpdo->getOption()`.
4. `$default`.

Options are usually passed per call rather than set on the manager.

## Syntax

``` php
mixed getOption (string|array $key, [array $options = array()], [mixed $default = null])
```

## Example

``` php
$path = $cacheManager->getOption(xPDO::OPT_CACHE_PATH, $options, MODX_CORE_PATH . 'cache/');
$keys = $cacheManager->getOption(array(xPDO::OPT_CACHE_PATH, xPDO::OPT_CACHE_KEY), $options);
```

## See Also

- [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")