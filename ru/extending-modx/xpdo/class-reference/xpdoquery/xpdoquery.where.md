---
title: "xPDOQuery.where"
description: "Добавьте условие WHERE в запрос."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where"
---

## xPDOQuery::where

Добавляет условие `WHERE`. Оператор указывают в ключе после двоеточия:

```php
array('attribute:operator' => 'value')
```

| Оператор                 | Обозначение | Пример                                                      |
| ------------------------ | ----------- | ------------------------------------------------------------- |
| Равно                    | —        | `$query->where(array('width' => 15));`                        |
| Не равно                 | !=       | `$query->where(array('width:!=' => 15));`                     |
| Больше                   | >        | `$query->where(array('width:>' => 15));`                      |
| Меньше                   | <        | `$query->where(array('width:<' => 15));`                      |
| Больше или равно         | >=       | `$query->where(array('width:>=' => 15));`                     |
| Меньше или равно         | <=       | `$query->where(array('width:<=' => 15));`                     |
| LIKE                     | LIKE     | `$query->where(array('width:LIKE' => '%15%'));`               |
| NOT LIKE                 | NOT LIKE | `$query->where(array('width:NOT LIKE' => '%15%'));`           |
| Входит в                 | IN       | `$query->where(array('width:IN' => array(15,16,17,20)));`     |
| Не входит в              | NOT IN   | `$query->where(array('width:NOT IN' => array(15,16,17,20)));` |
| IS NULL                  | IS       | `$query->where(array('width:IS' => null));`                   |

Таблица приводит наиболее частые операторы, но не полный список. xPDO 3.2.0 также поддерживает `<=>`, `BETWEEN`, `NOT BETWEEN`, `IS NULL`, `IS NOT NULL`, `EXISTS`, `NOT EXISTS`, `MATCH`, `COALESCE`, `GREATEST`, `LEAST`, `MAX`, `MIN` и `AVG`. Четвёртый аргумент `$binding` в xPDO 3.2.0 игнорируется.

## Синтаксис

```php
xPDOQuery where ([mixed $conditions = ''],
    [string $conjunction = xPDOQuery::SQL_AND],
    [mixed $binding = null],
    [integer $condGroup = 0])
```

## Примеры

Все коробки шириной 15:

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width' => 15,
));
$boxes = $xpdo->getCollection('Box',$query);
```

Значением может также быть [xPDOExpression](extending-modx/xpdo/class-reference/xpdoexpression "xPDOExpression") — он встраивается в SQL как сырой фрагмент, а не передаётся как параметр:

```php
$query = $xpdo->newQuery('modResource');
$query->where(array(
    'createdon:<=' => $xpdo->expression('NOW()'),
));
```

Коробки шириной 15 или 10:

```php
$query = $xpdo->newQuery('Box');
$query->where(array('width' => 15));
$query->where(array('width' => 10),xPDOQuery::SQL_OR); // Вы можете использовать orCondition здесь также
$boxes = $xpdo->getCollection('Box',$query);
```

То же через `SQL_OR` во втором вызове:

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
    array( // два массива, используемые для хранения оператора OR в перечисленных условиях
        'width' => 15
    ),
    array(
        'width' => 10
    )
),xPDOQuery::SQL_OR); // используйте один массив, если нет дополнительных, где используются операторы.
$boxes = $xpdo->getCollection('Box',$query);
```

То же с вложенными массивами:

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
    array(
        'width' => 15
    ),
    array(
        'OR:width:=' => 10
    )
));
$boxes = $xpdo->getCollection('Box',$query);
```

Коробки шириной от 15, кроме 23:

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
    'width:>=' => 15,
    'width:!=' => 23,
));
$boxes = $xpdo->getCollection('Box',$query);
```

Коробки с `q` в имени:

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
    'name:LIKE' => '%q%',
));
$boxes = $xpdo->getCollection('Box',$query);
```

Совместите `AND` и `OR`: ширина 15 или 10, высота от 10 до 15:


```php
$query = $xpdo->newQuery('Box');
$query->where(array(
    array(
        'width:=' => 15, // обратите внимание, что добавляя 'AND:' или 'OR:' перед атрибутом, необходимо использовать оператор ':='
        'OR:width:=' => 10
    ),
    array(
        'AND:height:>=' => 10,
        'AND:height:<=' => 15
    )
));
$boxes = $xpdo->getCollection('Box',$query);
```

### Более сложные примеры

В модели с соединёнными таблицами `where()` должен ссылаться **только на псевдоним класса** (`class alias`), а не на имя класса. Запрос передаётся в [getCollectionGraph](extending-modx/xpdo/retrieving-objects/graphs "getCollectionGraph"); `myTable` соединён с профилем пользователя.

```php
$query = $modx->newQuery('myTable');
$query->where(array('Profile.fullname:LIKE' => '%Company%'));
$records = $this->ParentCMS->getCollectionGraph('myTable', '{"modUser": {"Profile":{} } }',$query);
```

Можно передать массив `$criteria` вторым аргументом в `newQuery()`. `Resource` — псевдоним, объявленный для `modTemplateVarResource` в схеме:

```php
$criteria = array();
$criteria['modTemplateVarResource.tmplvarid'] = 9;
$criteria['modTemplateVarResource.value:IN'] = array('Red','Green','Blue');
$criteria['Resource.template'] = 2;
$criteria = $modx->newQuery('modTemplateVarResource', $criteria);
$tvrs = $modx->getCollectionGraph('modTemplateVarResource','{"Resource":{}}', $criteria);
```

Примеры подзапросов:

<http://forums.modx.com/index.php?topic=60287.0>
<https://github.com/netProphET/revolution/commit/464b8ff3d05f7114412ef19c3ec4729fa78ffeba>

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
