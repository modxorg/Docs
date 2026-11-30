---
title: "xPDO.getCriteria"
description: "Получает предопределённый объект критериев для класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteria"
---

## xPDO::getCriteria

Преобразует объявленное в классе определение критериев в экземпляр `xPDO\Om\xPDOCriteria`.

`$type` выбирает определение. По соглашению:

- `'object'` — один экземпляр;
- `'collection'` — несколько экземпляров.

## Синтаксис

``` php
xPDO\Om\xPDOQuery getCriteria (string $className, [string $type = null], [boolean|integer $cacheFlag = true])
```

## Пример

``` php
$criteria = $xpdo->getCriteria('modResource', 'collection');
```

## Смотрите также

-   [xPDO.getCriteriaType](extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteriatype "xPDO.getCriteriaType")
-   [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")