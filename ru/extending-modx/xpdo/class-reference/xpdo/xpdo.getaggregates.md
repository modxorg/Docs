---
title: "xPDO.getAggregates"
description: "Получает определённые для класса агрегатные связи по внешнему ключу."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getaggregates"
---

## xPDO::getAggregates

Возвращает определения агрегатных связей класса, сгруппированные по алиасу связи.

В агрегатной связи внешний ключ находится в текущем объекте (поле `local`), а связанный объект даёт значение, на которое ссылаются (`foreign`). В композитной связи, наоборот, ключ находится в связанном объекте.

## Синтаксис

``` php
array getAggregates (string $className)
```

## Пример

``` php
$aggregates = $xpdo->getAggregates('modResource');
print_r($aggregates['Template']);
```

## Смотрите также

-   [xPDO.getComposites](extending-modx/xpdo/class-reference/xpdo/xpdo.getcomposites "xPDO.getComposites")
-   [xPDO.getFKDefinition](extending-modx/xpdo/class-reference/xpdo/xpdo.getfkdefinition "xPDO.getFKDefinition")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")