---
title: "xPDOCacheManager.get"
description: "Get a value from a cache provider by key."
_old_id: "1266"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.get"
---

## xPDOCacheManager::get

Gets a value from a cache provider by key. Options:

- `cache_format` - `\xPDO\Cache\xPDOCacheManager::CACHE_JSON` returns the array contents, so a value stored with the same constant is read back as JSON data. `\xPDO\Cache\xPDOCacheManager::CACHE_SERIALIZE` (`2`) reads values stored as a serialized PHP string. MODX lists three formats: PHP (`0`), JSON (`1`) and serialize (`2`).
- `removeIfEmpty` - Remove the cache file if it is empty. This is the default.
- `xPDO::OPT_CACHE_MULTIPLE_OBJECT_DELETE` (`multiple_object_delete`) - used by object cache lookups to handle several keys at once.

## Syntax

``` php
mixed get (string $key, [array $options = array()])
```

## Example

``` php
$test = $xpdo->cacheManager->get('test');
```

JSON data:

``` php
$myJsonData = $xpdo->cacheManager->get('myjson',array('cache_format' => \xPDO\Cache\xPDOCacheManager::CACHE_JSON));
```

## See Also

1. [xPDOCacheManager.copyFile](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copyfile)
2. [xPDOCacheManager.copyTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copytree)
3. [xPDOCacheManager.delete](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.delete)
4. [xPDOCacheManager.deleteTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.deletetree)
5. [xPDOCacheManager.endsWith](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.endswith)
6. [xPDOCacheManager.escapeSingleQuotes](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.escapesinglequotes)
7. [xPDOCacheManager.get](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.get)
8. [xPDOCacheManager.getCachePath](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getcachepath)
9. [xPDOCacheManager.getCacheProvider](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getcacheprovider)
10. [xPDOCacheManager.matches](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.matches)
11. [xPDOCacheManager.replace](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.replace)
12. [xPDOCacheManager.writeFile](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.writefile)
13. [xPDOCacheManager.set](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.set)
14. [xPDOCacheManager.writeTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.writetree)
15. [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")
