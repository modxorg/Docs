---
title: "Получение объектов"
translation: "extending-modx/xpdo/retrieving-objects"
---

В xPDO есть три способа получить объекты:

| Что | Метод | Что возвращает |
|---|---|---|
| Объект | `xPDO::getObject()` | один `xPDOObject` — одна строка таблицы |
| Коллекция | `xPDO::getCollection()` | массив `xPDOObject` — список строк |
| Итератор | `xPDO::getIterator()` | особый вид коллекции с последовательным доступом: строки не загружаются в память одновременно |

> [!IMPORTANT]
> Не передавайте в критерии недоверенные данные. Всегда очищайте значение, приводите первичный ключ к integer или передавайте критерии массивом — иначе возможна SQL-инъекция или доступ к чужим данным. xPDO пытается обнаруживать инъекции, но поддерживает и сырые критерии.
>
> То же верно для `sortby()`: направление принимает `ASC`, `DESC`, `ASCENDING`, `DESCENDING`, а имя столбца проверяется по списку допустимых конструкций. Подозрительные значения (`;`, `UNION`, `sleep()`, `benchmark()`) отклоняются, но проверка имени столбца по списку разрешённых — самый надёжный вариант.

## [xPDO::getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")

`getObject` принимает 3 аргумента:

-   `$className` — имя класса, который нужно получить.
-   `$criteria` — критерий поиска.
-   `$cacheFlag` — кэширование объекта:

    - целое число — время жизни объекта в кэше;
    - `false` — без кэша;
    - `true` — бесконечно долго.

`$criteria` бывает четырёх видов:

-   Значение первичного ключа
-   массив полей
-   Сырая SQL-строка с условием (только для строковых первичных ключей; для целочисленных — массив или `xPDOCriteria`).
-   Объект `xPDOCriteria` или его производная.

```php
$box23 = $xpdo->getObject('Box',23);
```

Если объекта нет, `getObject()` вернёт `null`.

Несколько условий передаются массивом:

```php
// GroupUser - это таблица с двумя полями - `user` и `group`
$gu = $xpdo->getObject('GroupUser',array(
    'user' => 12,
    'group' => 4,
));
```

Первый объект `Box` шириной 150:

```php
$bigbox = $xpdo->getObject('Box',array('width' => 150));
```

**Полезный совет**
Если критерию соответствует несколько объектов, `getObject()` вернёт только _первый_. Какой именно — решает база данных и её естественный порядок сортировки.

## [xPDO::getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")

`xPDO::getCollection` принимает те же три аргумента, но `$criteria` должно быть массивом или объектом `xPDOCriteria`.

Все объекты `Box` шириной 14:

```php
// предположим, у нас есть 3 коробки
$boxes = $xpdo->getCollection('Box',array(
  'width' => 14,
));
foreach ($boxes as $box) {
   echo $box->get('color')."\n";
}
// Если бы наши 3 коробки имели цвет 'red','blue' и 'yellow', это напечатало бы:
// red
// blue
// yellow
```

## [xPDO::getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")

`getIterator()` работает как `getCollection()`, но возвращает по одному `xPDOObject` за раз: строки не загружаются в память одновременно. Если нужны все объекты сразу, используйте `getCollection()`.

Тот же перебор через `getIterator()`:

```php
// предположим, у нас есть 3 коробки, с цветами 'red','blue' и 'yellow'
$boxes = $xpdo->getIterator('Box', array(
  'width' => 14,
));
foreach ($boxes as $box) {
   echo $box->get('color')."\n";
}
// это напечатало бы:
// red
// blue
// yellow
```

Индекс объекта в итераторе — не первичный ключ, в отличие от индекса массива в `getCollection()`.

## [xPDO::newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")

`newQuery()` создаёт [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery") — обёртку над `xPDOCriteria`. Её можно передать прямо в `getObject()` или `getCollection()`. Метод принимает 3 параметра:

-   `$class` - Имя класса, для которого создается запрос.
-   `$criteria` - Это необязательно, но вы можете указать критерии здесь.
-   `$cacheFlag` - Как и в `getObject's cacheFlag`, вы можете указать поведение кэширования для этого запроса.

```php
$c = $xpdo->newQuery('Box');
$c->where(array('width' => 14));
$c->sortby('name','ASC');
$boxes = $xpdo->getCollection('Box',$c);
```

[xPDOQuery.innerJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin "xPDOQuery.innerJoin") присоединяет связанную таблицу. Пример: первые пять ящиков шириной 5 с владельцем `2`, отсортированные по имени. `Box` связан с `BoxOwner` отношением «многие ко многим».

```php
$c = $xpdo->newQuery('Box');
$c->innerJoin('BoxOwner','Owner'); // аргументами являются className, alias
$c->where(array(
    'width' => 5,
    'Owner.user' => 2,
));
$c->sortby('name','ASC');
$c->limit(5);
$boxes = $xpdo->getCollection('Box',$c);
```

Второй [xPDOQuery.innerJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin "xPDOQuery.innerJoin") присоединяет третью таблицу. Смещение — второй аргумент `limit()`; оно вернёт следующие пять ящиков:

```php
$c = $xpdo->newQuery('Box');
$c->innerJoin('BoxOwner','Owner'); // аргументами являются: className, alias
$c->innerJoin('User','User','Owner.user = User.id');
// обратите внимание на третий аргумент, который определяет отношения во innerJoin
$c->where(array(
    'Box.width' => 5,
    'User.user' => 2,
));
$c->sortby('Box.name','ASC');
$c->limit(5,5); // limit, offset
$boxes = $xpdo->getCollection('Box',$c);
```

`sortby()` и `where()` поддерживают запись «псевдоним.столбец» — она нужна, чтобы избежать конфликтов имён.

Схема MODX лежит в `_model/schema/modx.mysql.schema.xml_` — там есть имена классов и псевдонимы для запросов.

### Отладка

Чтобы увидеть сырой SQL, вызовите `prepare()` и `toSQL()`:

```php
$c = $xpdo->newQuery('Box');
// ... добавить еще несколько критериев...
$c->prepare();
print $c->toSQL();
```

## Графы

Граф — объект со ссылками на связанные объекты вместо отдельного объекта или коллекции. Это альтернатива JOIN.

### xPDO::getObjectGraph

То же, что `getCollectionGraph()`, но возвращает один объект.

### xPDO::getCollectionGraph

```php
$collection= $xpdo->getCollectionGraph('Zip', '{"TZ":{},"ST":{},"CT":{}}');
if ($collection) {
    foreach ($collection as $obj) {
        $out = $obj->toArray();
        $out['timezone'] = $obj->TZ->get('tzname');
        $out['state'] = $obj->ST->get('statename');
        $out['county'] = $obj->CT->get('countyname');
        print_r($out);
    }
}
```

**Псевдонимы в JSON**
Хэш JSON, переданный в `getObjectGraph()` или `getCollectionGraph()`, должен использовать _псевдонимы_, а не имена классов.

Поля всех четырёх таблиц доступны напрямую. Граф строится по псевдонимам; главная таблица здесь — `Zip`, отношения смотрят от неё.

Как и `getObject` и `getCollection`, `getCollectionGraph()` принимает `$criteria`. Пример: индексы Калифорнии.

```php
$criteria = $modx->newQuery('Zip');
$criteria->where(array('ST.statename' => 'CA'));
$collection= $xpdo->getCollectionGraph('Zip', '{"TZ":{},"ST":{},"CT":{}}', $criteria);
if ($collection) {
    foreach ($collection as $obj) {
        $out = $obj->toArray();
        $out['timezone'] = $obj->TZ->get('tzname');
        $out['state'] = $obj->ST->get('statename');
        $out['county'] = $obj->CT->get('countyname');
        print_r($out);
    }
}
```

**Псевдонимы в критериях**
Имена таблиц, которые вы указываете в своих критериях, должны использовать _псевдонимы_, а не имена классов (как хеши JSON).

Ещё пример — таблицы MODX. Фильтрация по TV (переменным шаблона) ненадёжна: значения в базе не всегда совпадают с тем, что вы видите в менеджере и шаблонах. Пример показывает псевдонимы и то, что связанные объекты бывают единичными и массивами.

```php
$criteria = array();
$criteria['modResource.id:IN'] = array(1,2,3);
$criteria['TemplateVarResources.tmplvarid'] = 5;
$criteria = $modx->newQuery('modResource', $criteria);
$pages = $modx->getCollectionGraph('modResource', '{"TemplateVarResources":{"TemplateVar":{}}}', $criteria);
if ($pages) {
    foreach ($pages as $p) {
        print $p->get('pagetitle');
        foreach ($p->TemplateVarResources as $tvr) {
            $name = $tvr->TemplateVar->get('name');
            print $name . ' is '. $tvr->get('value');
        }
    }
}
```

Подробнее: [getCollectionGraph](extending-modx/xpdo/retrieving-objects/graphs "getCollectionGraph").

## Смотрите также

-   [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
-   [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
-   [getCollectionGraph](extending-modx/xpdo/retrieving-objects/graphs "getCollectionGraph")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
-   [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
-   [xPDO.where](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where "xPDO.where")
-   [Сложные запросы: xPDOCriteria и xPDOQuery](extending-modx/xpdo/retrieving-objects/complex-queries "Сложные запросы")
