---
title: "xPDOQuery.rightJoin"
description: "Добавляет оператор RIGHT JOIN в запрос."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.rightjoin"
---

## xPDOQuery::rightJoin

Добавляет `RIGHT JOIN`. Строки правой таблицы сохраняются, даже если в левой нет совпадений.

## Синтаксис

```php
xPDOQuery rightJoin ( $class, [ $alias = ''], [ $conditions = array ()], [ $conjunction = xPDOQuery::SQL_AND], [ $binding = null], [ $condGroup = 0])
```

## Пример

Получить всех владельцев, включая тех, у кого нет коробки.

```php
$query = $xpdo->newQuery('Owner');
$query->rightJoin('Box','Box');
$owners = $xpdo->getCollection('Owner',$query);
```

Если `$conditions` не задано, xPDO берёт условие соединения из определения внешнего ключа между основным и присоединяемым классами.

## Смотрите также

-   [xPDOQuery.leftJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin "xPDOQuery.leftJoin")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
