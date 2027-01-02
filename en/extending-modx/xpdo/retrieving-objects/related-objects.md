---
title: "Working with Related Objects"
_old_id: "1228"
_old_uri: "2.x/getting-started/using-your-xpdo-model/working-with-related-objects"
---

Read related objects with `newQuery()` or with the [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne") and [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany") helpers, depending on the relation.

## Retrieving Objects

### [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")

A `Car` has one `Owner` with `id`, `name` and `email` fields. Get it from the `Car`:

``` php
$car = $xpdo->getObject('Car',123);

$owner = $car->getOne('Owner');
echo 'The owner of this car is: '.$owner->get('name');
```

`getOne()` also accepts `$criteria` and `$cacheFlag`, like `getObject()` and `getCollection()`.

### [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")

A `Car` has several `Wheel` objects with `id` and `position` fields. Get the whole collection:

``` php
$car = $xpdo->getObject('Car',123);

$wheels = $car->getMany('Wheel');
foreach ($wheels as $wheel) {
   echo 'Got the '.$wheel->get('position').' wheel!<br />';
}

/* This would echo:
Got the Front Left wheel!
Got the Front Right wheel!
Got the Back Left wheel!
Got the Back Right wheel! */
```

`getOne()` and `getMany()` keep the related objects they load in the parent object's internal `_relatedObjects` cache. Repeated calls for the same alias return the already loaded object or collection from `_relatedObjects` without running another query, so changes made to those relations in the database will not show up until the parent object is loaded again.

## Adding Related Objects

Add related objects before saving; xPDO writes the links for you.

### [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne")

Assign a newly created `Owner` to a `Car`:

``` php
$car = $xpdo->getObject('Car',123);
$owner = $xpdo->getObject('Owner',array('name' => 'Mark'));
$car->addOne($owner);
$car->save();
```

`save()` writes the `Owner` ID into the `Car` row's `owner` field, as the relation defines.

This also works with unsaved objects: [save()](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save "save") cascades. Here the `Owner` is new:

``` php
$car = $xpdo->getObject('Car',324);

$owner = $xpdo->newObject('Owner');
$owner->set('name','John');
$owner->set('email','john@doe.com');

$car->addOne($owner);
$car->save();
```

[addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne") and [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany") take a second parameter, `alias`. Use it when one class has several relations to the same class — for example, `Owner` and `Seller`, both `User` objects:

``` php
$car->addOne($ownerUser,'Owner');
$car->addOne($sellerUser,'Seller');
```

The alias tells xPDO which relation each object belongs to.

### [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany")

For one-to-many relations, [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany") adds a whole collection at once. Add all `Wheel` objects with `position = front`:

``` php
$wheels = $xpdo->getCollection('Wheel',array(
   'position' => 'front',
));

$car->addMany($wheels);
$car->save();
```

## See Also

- [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")
- [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")
- [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne")
- [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany")
- [Defining Relationships](extending-modx/xpdo/custom-models/defining-a-schema/relationships "Defining Relationships")
