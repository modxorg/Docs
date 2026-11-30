---
title: "xPDOQuery.join"
description: "Добавляет условие соединения с явным типом join."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.join"
---

## xPDOQuery::join

Добавляет соединение с явно заданным типом. Методы [innerJoin()](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin "xPDOQuery.innerJoin"), [leftJoin()](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin "xPDOQuery.leftJoin") и [rightJoin()](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.rightjoin "xPDOQuery.rightJoin") — короткие формы этого метода.

## Синтаксис

```php
xPDOQuery join (string $class, [string $alias = ''], [string $type = xPDOQuery::SQL_JOIN_CROSS], [mixed $conditions = array()], [string $conjunction = xPDOQuery::SQL_AND], [mixed $binding = null], [integer $condGroup = 0])
```

`$type` принимает:

- константы класса `SQL_JOIN_CROSS`, `SQL_JOIN_LEFT`, `SQL_JOIN_RIGHT`, `SQL_JOIN_NATURAL_LEFT`, `SQL_JOIN_NATURAL_RIGHT` и `SQL_JOIN_STRAIGHT`;
- сырую SQL-строку соединения, например `'LEFT OUTER JOIN'`, — так делает MODX в `Processors/Security/User/GetList.php:93`.


## Пример

```php
$query = $xpdo->newQuery('Box');
$query->join('Owner', 'Owner', xPDOQuery::SQL_JOIN_LEFT, array('Owner.id:=' => 'Box.owner_id'));
```

## Смотрите также

-   [xPDOQuery.innerJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin "xPDOQuery.innerJoin")
-   [xPDOQuery.leftJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin "xPDOQuery.leftJoin")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")