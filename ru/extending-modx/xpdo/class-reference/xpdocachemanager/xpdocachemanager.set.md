---
title: "xPDOCacheManager.set"
description: "Устанавливает пару ключ-значение в поставщике кэша."
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.set"
---

## xPDOCacheManager::set

Устанавливает пару ключ-значение в провайдере кеша. Параметры:

-   `cache_format` - `\xPDO\Cache\xPDOCacheManager::CACHE_JSON` записывает строку как единственные данные в файле (а не как возвращаемую строку), что позволяет корректнее разбирать данные JSON. `\xPDO\Cache\xPDOCacheManager::CACHE_SERIALIZE` (`2`) сохраняет значение в виде сериализованной PHP-строки. В MODX перечислены три формата: PHP (`0`), JSON (`1`) и serialize (`2`).

## Синтаксис

```php
boolean set (string $key, mixed &$var, [integer $lifetime = 0], [array $options = array()])
```

## Пример

Кэшируем строку на два часа:

```php
$str = 'This will be cached.';
$xpdo->cacheManager->set('mycachefile',$str,7200);
```

## Смотрите также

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
