---
title: "xPDOQuery"
translation: "extending-modx/xpdo/class-reference/xpdoquery"
---

`xPDOQuery` расширяет `xPDOCriteria` и строит SQL-запросы из объектов. Так запросы работают с разными базами данных, их легко читать и собирать постепенно.

1. [xPDOQuery.andCondition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.andcondition)
2. [xPDOQuery.command](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.command)
3. [xPDOQuery.condition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.condition)
4. [xPDOQuery.distinct](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.distinct)
5. [xPDOQuery.from](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.from)
6. [xPDOQuery.groupby](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.groupby)
7. [xPDOQuery.having](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.having)
8. [xPDOQuery.innerJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin)
9. [xPDOQuery.isConditionalClause](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isconditionalclause)
10. [xPDOQuery.isValidClause](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isvalidclause)
11. [xPDOQuery.join](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.join)
12. [xPDOQuery.leftJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin)
13. [xPDOQuery.limit](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.limit)
14. [xPDOQuery.orCondition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.orcondition)
15. [xPDOQuery.prepare](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.prepare)
16. [xPDOQuery.rightJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.rightjoin)
17. [xPDOQuery.select](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.select)
18. [xPDOQuery.set](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.set)
19. [xPDOQuery.setClassAlias](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.setclassalias)
20. [xPDOQuery.sortby](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.sortby)
21. [xPDOQuery.where](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where)

## Примеры

Получите первые четыре коробки, у которых:

1. владелец содержит «а» в имени;
2. ширина не менее 10;
3. высота не 2;
4. цвет `red`, `blue` или `green`;
5. сортировка по имени по возрастанию, затем по высоте по убыванию.

```php
$query = $xpdo->newQuery('Box');
// Помните: синтаксис здесь это имя класса, ваш псевдоним. Обратите внимание, что фильтры используют псевдоним.
$query->innerJoin('Owner','User');
// Владелец на самом деле является объектом User, определенным как Владелец в псевдониме отношения
$query->where(array(
    'Owner.name:LIKE' => '%a%',
    'Box.width:>=' => 10,
    'Box.height:!=' => 2,
    'Box.color:IN' => array('red','green','blue'),
));
$query->sortby('Box.name','ASC');
$query->sortby('Box.height','DESC');
$query->limit(4);
$boxes = $xpdo->getCollection('Box',$query);
```

### Вложенные условия

```php
$query = $xpdo->newQuery('Person');
$query->where(array(
    array(
        'first_name:=' => 'Bob',
        array(
            'OR:last_name:LIKE' => 'Boblablaw',
            'AND:gender:=' => 'M',
        ),
    ),
    'password:!=' => null,
));
```


```php
(
  (      `Person`.`first_name` = 'Bob'
    OR ( `Person`.`last_name` LIKE 'Boblablaw' AND `Person`.`gender` = 'M' )
  )
  AND password IS NOT NULL
)
```

Если условие задано в ключе, например `'OR:disabled:!=' => true`, укажите и оператор: `'AND:gender:=' => 'M'`.

### Действительные операторы

```php
$c = $xpdo->newQuery('Person');
$c->where(array(
  'name:=' => 'John', /* Равно */
  'name:!=' => 'Sue', /* Неравно */
  'age:>' => '21', /* Больше чем */
  'age:>=' => '21', /* Больше или равно */
  'age:<' => '18', /* Меньше, чем */
  'age:<=' => '18', /* Меньше или равно */
  'search:LIKE' => 'Term', /* условие LIKE */
  'field' => null, /* проверка на NULL */
  'ids:IN' => array(1,2,3), /* условие IN */
));
```

Метод `prepare()` возвращает `PDOStatement|null`, а не объект запроса.

Приведённый список операторов неполон: xPDO 3.2.0 также поддерживает `<=>`, `BETWEEN`, `IS NULL`, `EXISTS`, `MATCH`, `COALESCE`, `GREATEST`, `LEAST`, `MAX`, `MIN` и `AVG`.

## Отладка

Вызовите `prepare()` и выведите `toSQL()`, чтобы увидеть сгенерированный SQL:

```php
$c = $xpdo->newQuery('Person');
// добавить фильтры здесь...
$c->prepare();
print $c->toSQL();
```

## Смотрите также

-   [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
-   [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
