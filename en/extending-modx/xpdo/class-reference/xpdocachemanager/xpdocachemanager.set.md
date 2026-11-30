---
title: "xPDOCacheManager.set"
description: "Set a key-value pair in a cache provider."
_old_id: "1271"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.set"
---

## xPDOCacheManager::set

Sets a key-value pair in a cache provider. Options:

- `cache_format` - `\xPDO\Cache\xPDOCacheManager::CACHE_JSON` writes the string as the only data in the file rather than returning it, which makes JSON data easier to parse. `\xPDO\Cache\xPDOCacheManager::CACHE_SERIALIZE` (`2`) stores the value as a serialized PHP string. MODX lists three formats: PHP (`0`), JSON (`1`) and serialize (`2`).

## Syntax

``` php
boolean set (string $key, mixed &$var, [integer $lifetime = 0], [array $options = array()])
```

## Example

Cache a string for two hours:

``` php
$str = 'This will be cached.';
$xpdo->cacheManager->set('mycachefile',$str,7200);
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
