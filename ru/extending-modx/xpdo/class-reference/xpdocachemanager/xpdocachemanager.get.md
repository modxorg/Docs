---
title: "xPDOCacheManager.get"
description: "Получает значение от поставщика кеша по ключу."
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.get"
---

## xPDOCacheManager::get

Получает значение от провайдера кеша по ключу. Параметры:

-   `cache_format` - `\xPDO\Cache\xPDOCacheManager::CACHE_JSON` возвращает содержимое массива: так удобнее обрабатывать данные JSON, если запись сделана с тем же форматом. `\xPDO\Cache\xPDOCacheManager::CACHE_SERIALIZE` (`2`) читает значения, сохранённые в виде сериализованной PHP-строки. В MODX перечислены три формата: PHP (`0`), JSON (`1`) и serialize (`2`).
-   `removeIfEmpty` - удалить файл кеша, если он пуст. По умолчанию именно так.
-   `xPDO::OPT_CACHE_MULTIPLE_OBJECT_DELETE` (`multiple_object_delete`) - используется при чтении кеша объектов для работы с несколькими ключами сразу.

## Синтаксис

```php
mixed get (string $key, [array $options = array()])
```

## Пример

```php
$test = $xpdo->cacheManager->get('test');
```

Данные JSON:

```php
$myJsonData = $xpdo->cacheManager->get('myjson',array('cache_format' => \xPDO\Cache\xPDOCacheManager::CACHE_JSON));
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
