---
title: "xPDOCacheManager.getOption"
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getoption"
---

## xPDOCacheManager::getOption

Получает значение опции. `$key` — строка или массив ключей; массив возвращает массив значений.

Порядок поиска:

1. `$options`, переданные в вызове.
2. Собственные опции менеджера кеша.
3. `$xpdo->getOption()`.
4. `$default`.

Опции кеша обычно передаются при каждом вызове, а не задаются в самом менеджере.

## Синтаксис

``` php
mixed getOption (string|array $key, [array $options = array()], [mixed $default = null])
```

## Пример

``` php
$path = $cacheManager->getOption(xPDO::OPT_CACHE_PATH, $options, MODX_CORE_PATH . 'cache/');
$keys = $cacheManager->getOption(array(xPDO::OPT_CACHE_PATH, xPDO::OPT_CACHE_KEY), $options);
```

## Смотрите также

-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")