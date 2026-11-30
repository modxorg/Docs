---
title: "Работа со связанными объектами"
translation: "extending-modx/xpdo/retrieving-objects/related-objects"
---

Связанные объекты получают через `newQuery()` или методы [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne") и [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany") — в зависимости от отношения.

## Получение объектов

### [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")

У `Car` один владелец `Owner`: в таблице есть идентификатор, имя и адрес электронной почты. Получим владельца по объекту `Car`:

```php
$car = $xpdo->getObject('Car',123);

$owner = $car->getOne('Owner');
echo 'The owner of this car is: '.$owner->get('name');
```

[getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne") принимает `$criteria` и `$cacheFlag`, как `getObject()` и `getCollection()`: это даёт дополнительную фильтрацию.

### [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")

У `Car` несколько объектов `Wheel` с полями `id` и `position`. Соберём их коллекцию:

```php
$car = $xpdo->getObject('Car',123);

$wheels = $car->getMany('Wheel');
foreach ($wheels as $wheel) {
   echo 'Got the '.$wheel->get('position').' wheel!<br />';
}

/* Это выведет:
Got the Front Left wheel!
Got the Front Right wheel!
Got the Back Left wheel!
Got the Back Right wheel! */
```

## Добавление связанных объектов

Чтобы добавить связанный объект к существующему и сохранить связь:

### [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne")

Назначим `Car` нового владельца через [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne"):

```php
$car = $xpdo->getObject('Car',123);
$owner = $xpdo->getObject('Owner',array('name' => 'Mark'));
$car->addOne($owner);
$car->save();
```

После `save()` в поле `owner` строки `Car` появится идентификатор владельца — согласно определению отношения.

[save()](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save "save") работает и с новыми объектами: он сохранит оба каскадно. Пример с новым владельцем:

```php
$car = $xpdo->getObject('Car',324);

$owner = $xpdo->newObject('Owner');
$owner->set('name','John');
$owner->set('email','john@doe.com');

$car->addOne($owner);
$car->save();
```

Второй параметр [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne") и [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany") — `alias`. Он нужен, когда объект имеет несколько отношений с одним классом. Например, `Owner` и `Seller` — оба объекта `User`:

```php
$car->addOne($ownerUser,'Owner');
$car->addOne($sellerUser,'Seller');
```

Это помогает xPDO различать, какой объект принадлежит к какому отношению.

### [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany")

Отношения «один ко многим» можно добавить пакетно через [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany"). Пример: все `Wheel` с `position = front`:

```php
$wheels = $xpdo->getCollection('Wheel',array(
   'position' => 'front',
));

$car->addMany($wheels);
$car->save();
```

## Смотрите также

-   [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")
-   [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")
-   [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne")
-   [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany")
-   [Defining Relationships](extending-modx/xpdo/custom-models/defining-a-schema/relationships "Defining Relationships")
