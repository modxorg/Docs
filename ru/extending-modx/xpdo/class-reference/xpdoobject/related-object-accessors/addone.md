---
title: "addOne"
description: "Добавляет объект, связанный с этим экземпляром посредством отношения внешнего ключа."
translation: "extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone"
---

## xPDOObject::addOne()

Добавляет объект, связанный с этим экземпляром внешним ключом.

## Синтаксис

```php
boolean addOne (
   mixed &$obj,
   [string $alias = '']
)
```

## Пример

Добавьте `Rank` к новому `Person`, затем сохраните оба каскадно.

```php
$person = $xpdo->newObject('Person',1);
$person->set('fname','Johnny');
$person->set('lname','Benjamins');
$rank = $xpdo->newObject('Rank');
$rank->set('title','CEO');
$rank->set('level',1);
$person->addOne($rank);
$person->save(); // сохранит и person, и rank
```

## Исправление проблем

Если вызов не работает, повысьте уровень ведения журнала:

```php
$modx->setLogLevel(4); // показать всю отладочную информацию
```

Если вы получаете эту ошибку:

```php
Foreign key definition for class , alias XXXXX not found, or cardinality is not 'one'.
```

- Возможно, вместо `addOne()` нужен [addMany()](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany).
- Проверьте XML-схему класса, который вызывает `addOne()`: отношение к добавляемому объекту должно быть определено с `cardinality="one"`.

## Смотрите также

-   [Работа со связанными объектами](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
-   [addMany()](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany)
