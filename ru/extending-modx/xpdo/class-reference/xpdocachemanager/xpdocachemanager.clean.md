---
title: "xPDOCacheManager.clean"
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.clean"
---

## xPDOCacheManager::clean

Очищает провайдер кеша, полностью удаляя его содержимое. Стандартный `xPDOFileCache` удаляет из каталога кеша все файлы `.cache.php`, а не только просроченные записи. Возвращает `true` в случае успеха.

## Синтаксис

``` php
boolean clean ([array $options = array()])
```

## Пример

``` php
$cacheManager->clean();
```

## Смотрите также

-   [refresh](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.refresh "refresh")
-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")