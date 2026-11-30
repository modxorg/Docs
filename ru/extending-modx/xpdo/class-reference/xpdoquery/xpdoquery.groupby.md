---
title: "xPDOQuery.groupby"
description: "Добавьте предложение GROUP BY к запросу."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.groupby"
---

## xPDOQuery::groupby

Добавляет `GROUP BY`. `$column` может быть:

- именем поля;
- `xPDOExpression`, чья SQL-строка вставляется дословно, — например, `$query->groupby($xpdo->expression('YEAR(createdon)'))`.

## Синтаксис

```php
xPDOQuery groupby (string|xPDOExpression $column, [string $direction = ''])
```

## Пример

Получите типы коробок, среди которых есть коробка шириной 15.

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width' => 15,
));
$query->groupby('type');
$boxes = $xpdo->getCollection('Box',$query);
```

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
