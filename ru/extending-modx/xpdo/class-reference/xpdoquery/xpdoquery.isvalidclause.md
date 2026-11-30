---
title: "xPDOQuery.isValidClause"
description: "Проверяет, является ли строка корректной SQL-конструкцией."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isvalidclause"
---

## xPDOQuery::isValidClause

Проверяет, является ли строка корректной SQL-конструкцией. Отклоняются:

- точка с запятой **внутри** строки (концевая срезается заранее);
- `UNION` без учёта регистра;
- `sleep(N)` с числовым аргументом;
- `benchmark()` с двумя аргументами через запятую.

Остальные строки принимаются: `sortby('RAND()')` работает, а произвольная строка с точкой с запятой — нет.


## Синтаксис

``` php
boolean isValidClause (string $clause)
```

## Пример

``` php
if (xPDOQuery::isValidClause('RAND()')) {
    $query->sortby('RAND()');
}
```

## Смотрите также

-   [xPDOQuery.sortby](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.sortby "xPDOQuery.sortby")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")