---
title: "xPDOQuery.select"
description: "Укажите столбцы для возврата из запроса SQL."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.select"
---

## xPDOQuery::select

Задаёт столбцы, которые вернёт запрос.

## Синтаксис

```php
xPDOQuery select ([string|array $columns = '*'])
```

Принимает строку со списком столбцов через запятую или массив имён.

- `'*'` раскрывается в полный список столбцов класса с префиксами; соединённый запрос гидратирует все объекты.
- Чтобы ограничить результат, передайте [getSelectColumns](extending-modx/xpdo/class-reference/xpdoobject/metadata-accessors/getselectcolumns "getSelectColumns") — он возвращает строку со списком через запятую.

Всегда включайте первичный ключ. Без него xPDO не сможет ключевать гидратируемые объекты, и отложенная загрузка будет повторяться до ограничения глубины вложенности PHP.

## Пример

Получите коллекцию коробок только с полями `id` и `name`.

```php
$query = $xpdo->newQuery('Box');
$query->select($xpdo->getSelectColumns('Box','Box','',array('id','name')));
$boxes = $xpdo->getCollection('Box',$query);
```

## Использование с toArray()

`toArray()` по умолчанию догружает отсутствующие поля, поэтому выведет больше, чем было запрошено через `select()`. Установите третий параметр в `true`, чтобы ограничить массив только выбранными полями.

```php
$query = $xpdo->newQuery('modUser');
$query->select('id,username');
$users = $xpdo->getCollection('modUser',$query);
foreach ($users as $u) {
    print_r($u->toArray()); // выведет ВСЕ поля.
    print_r($u->toArray('',false,true)); // выведет ТОЛЬКО выбранные поля.
}
```

## Смотрите также

-   [getSelectColumns](extending-modx/xpdo/class-reference/xpdoobject/metadata-accessors/getselectcolumns "getSelectColumns")
-   [xPDOExpression](extending-modx/xpdo/class-reference/xpdoexpression "xPDOExpression")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
