---
title: "xPDO.toCache"
description: "Сохраняет объект в кеше по сигнатуре."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.tocache"
---

## xPDO::toCache

Сохраняет объект или значение в кеше под заданной сигнатурой с необязательным временем жизни в секундах. Возвращает `false`, если менеджера кеша нет или `cache_db` отключён.

Значение `true` в `$lifetime` трактуется как `0`. Если `$lifetime` нулевой, а включён `cache_db_expires`, используется его значение.

## Синтаксис

``` php
boolean toCache (string|Om\xPDOCriteria $signature, mixed $object, [integer|boolean $lifetime = 0], [array $options = array()])
```

## Пример

``` php
$xpdo->toCache($signature, $collection, 3600);
```

## Смотрите также

-   [xPDO.fromCache](extending-modx/xpdo/class-reference/xpdo/xpdo.fromcache "xPDO.fromCache")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
