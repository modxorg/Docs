---
title: "xPDOQuery.leftJoin"
description: "Добавляет предложение LEFT JOIN к запросу."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin"
---

## xPDOQuery::leftJoin

Добавляет `LEFT JOIN` в запрос.

## Синтаксис

```php
xPDOQuery leftJoin ( $class, [ $alias = ''], [ $conditions = array ()], [ $conjunction = xPDOQuery::SQL_AND], [ $binding = null], [ $condGroup = 0])
```

## Пример

Получите все коробки и имя владельца.

```php
$query = $xpdo->newQuery('Box');
$query->select($xpdo->getSelectColumns('Box'));
$query->select(array(
  'Owner.name'
));
$query->leftJoin('Owner','Owner');
$boxes = $xpdo->getCollection('Box',$query);
```

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
