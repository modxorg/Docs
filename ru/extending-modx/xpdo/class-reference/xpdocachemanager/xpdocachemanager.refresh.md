---
title: "xPDOCacheManager.refresh"
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.refresh"
---

## xPDOCacheManager::refresh

Обновляет провайдеры кеша. В чистом xPDO пустой массив `$providers` означает обновление только тех провайдеров, которые уже созданы этим менеджером: для каждого вызывается `clean()`. В MODX метод переопределён в `modCacheManager`: он пересобирает разделы кеша и вызывает событие `OnCacheUpdate`.

`$results` заполняется по ссылке результатами для каждого провайдера (раздела). Метод возвращает `true`, если ни один из результатов не равен `false`.

## Синтаксис

```php
boolean refresh ([array $providers = array()], [array &$results = array()])
```

## Пример


```php
$results = array();
$ok = $cacheManager->refresh(array(), $results);
```

## Смотрите также

-   [clean](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.clean "clean")
-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")
