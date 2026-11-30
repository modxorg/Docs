---
title: "xPDOQuery.isConditionalClause"
description: "Проверяет, является ли строка условной секцией."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isconditionalclause"
---

## xPDOQuery::isConditionalClause

Проверяет, является ли строка условием: содержит ли оператор и должна ли разбираться как условие, а не как значение или имя столбца. Если проверка SQL-выражения не проходит, метод выбрасывает `xPDOException`.

## Синтаксис

``` php
boolean isConditionalClause (string $string)
```

## Пример

``` php
if ($query->isConditionalClause('width:>')) {
    // обрабатывается как условие
}
```

## Смотрите также

-   [xPDOQuery.where](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where "xPDOQuery.where")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")