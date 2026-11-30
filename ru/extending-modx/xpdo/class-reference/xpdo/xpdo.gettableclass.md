---
title: "xPDO.getTableClass"
description: "Получает класс, задающий таблицу для класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.gettableclass"
---

## xPDO::getTableClass

Возвращает имя класса, который задаёт таблицу для переданного класса: сам класс или класс-предок с записью `table` в карте. Если такого класса нет, возвращается `null`. Имя самой таблицы возвращает [xPDO.getTableName](extending-modx/xpdo/class-reference/xpdo/xpdo.gettablename "xPDO.getTableName").

## Синтаксис

``` php
string|null getTableClass (string $className)
```

## Пример

``` php
$tableClass = $xpdo->getTableClass('modResource');
// 'MODX\Revolution\modResource'
```

## Смотрите также

-   [xPDO.getTableName](extending-modx/xpdo/class-reference/xpdo/xpdo.gettablename "xPDO.getTableName")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
