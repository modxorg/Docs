---
title: "xPDO.fromCache"
description: "Получает объект из кеша по сигнатуре."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.fromcache"
---

## xPDO::fromCache

Возвращает закэшированный объект или коллекцию по её сигнатуре кеша. В качестве `$signature` можно передать строку или экземпляр `xPDO\Om\xPDOCriteria`.

Метод требует настройку `xPDO::OPT_CACHE_DB`:

- при выключенном кешировании базы данных сразу возвращает `null`;
- при отсутствии провайдера кеша возвращает `false`.


## Синтаксис

``` php
mixed fromCache (string|xPDO\Om\xPDOCriteria $signature, [string $class = ''], [array $options = array()])
```

## Пример

``` php
$data = $xpdo->fromCache($signature);
```

## Смотрите также

-   [xPDO.toCache](extending-modx/xpdo/class-reference/xpdo/xpdo.tocache "xPDO.toCache")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")