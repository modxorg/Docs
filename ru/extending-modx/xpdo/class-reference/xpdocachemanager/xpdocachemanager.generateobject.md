---
title: "xPDOCacheManager.generateObject"
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.generateobject"
---

## xPDOCacheManager::generateObject

Генерирует PHP-представление объекта `xPDOObject` — строку с вызовами `newObject()` и `fromArray()`.

- В xPDO 3.2.0 метод вызывает сборочный скрипт транспорта (`_build/transport.data.php`), а не кеш-провайдеры для сериализации.
- Аргумент `$format` игнорируется.
- `$generateRelated` не реализован: его цикл — пустая заглушка с TODO.

## Синтаксис

```php
mixed generateObject (object $obj, string $objName, [boolean $generateObjVars = false], [boolean $generateRelated = false], [string $objRef = 'this->xpdo'], [integer $format = xPDO\Cache\xPDOCacheManager::CACHE_PHP])
```

## Пример

```php
$cacheManager->generateObject($resource, 'resource');
```

## Смотрите также

-   [set](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.set "set")
-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")