---
title: "Работа со связанными объектами"
translation: "extending-modx/xpdo/retrieving-objects/related-objects"
---

Связанные объекты получают через `newQuery()` или методы [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne") и [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany") — в зависимости от отношения.

## Получение объектов

### [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")

У `Car` один владелец `Owner` с полями `id`, `name` и `email`. Получим его:

```php
$car = $xpdo->getObject('Car',123);

$owner = $car->getOne('Owner');
echo 'The owner of this car is: '.$owner->get('name');
```

Метод также принимает `$criteria` и `$cacheFlag`, как `getObject()` и `getCollection()`.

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

Методы `getOne()` и `getMany()` сохраняют загруженные связанные объекты во внутреннем кэше `_relatedObjects` родительского объекта. Повторные вызовы с тем же псевдонимом возвращают уже загруженный объект или коллекцию из `_relatedObjects` без нового запроса, поэтому изменения этих связей в базе данных не отразятся, пока родительский объект не будет загружен заново.

## Добавление связанных объектов

Связанные объекты добавляют до сохранения — `save()` запишет связь.

### [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne")

Назначим `Car` нового владельца через [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne"):

```php
$car = $xpdo->getObject('Car',123);
$owner = $xpdo->getObject('Owner',array('name' => 'Mark'));
$car->addOne($owner);
$car->save();
```

После `save()` в поле `owner` строки `Car` появится идентификатор владельца — согласно определению отношения.

[save()](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save "save") работает и с новыми объектами: сохраняет оба каскадно. Здесь `Owner` новый:

```php
$car = $xpdo->getObject('Car',324);

$owner = $xpdo->newObject('Owner');
$owner->set('name','John');
$owner->set('email','john@doe.com');

$car->addOne($owner);
$car->save();
```

[addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne") и [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany") принимают второй параметр `alias`. Он нужен, когда у класса несколько отношений с одним и тем же классом: например, `Owner` и `Seller` — оба объекта `User`:

```php
$car->addOne($ownerUser,'Owner');
$car->addOne($sellerUser,'Seller');
```

Псевдоним показывает xPDO, к какому отношению относится каждый объект.

### [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany")

Для отношений «один ко многим» [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany") добавляет всю коллекцию сразу. Пример: все `Wheel` с `position = front`:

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
-   [Определение отношений](extending-modx/xpdo/custom-models/defining-a-schema/relationships "Defining Relationships")
