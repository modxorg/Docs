---
title: "xPDOCacheManager.getCacheProvider"
description: "Получает экземпляр поставщика, который реализует интерфейс xPDOCache."
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getcacheprovider"
---

## xPDOCacheManager::getCacheProvider

Получает экземпляр провайдера, который реализует интерфейс `xPDOCache`. По умолчанию используется `xPDOFileCache`.

Выбор класса обработчика:

1. Опция `<key>_cache_handler`.
2. Общая опция `cache_handler`.

Если настроенный провайдер не удалось инициализировать, xPDO заменяет его на `xPDOFileCache`.

## Синтаксис

```php
xPDOCache|null getCacheProvider ([ $key = ''], [ $options = array()])
```

## Пример

```php
$cacheManager = $xpdo->getCacheManager();
$provider = $cacheManager->getCacheProvider('default', array(xPDO::OPT_CACHE_HANDLER => 'xPDO\\Cache\\xPDOMemCached'));
```

## Смотрите также

-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")
