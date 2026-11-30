---
title: "Гидратация полей"
translation: "extending-modx/xpdo/create-xpdo-instance/hydrating-fields"
---

## Что такое гидратация?


Гидратация (hydration) заполняет значениями поля и связанные объекты `xPDO\Om\xPDOObject`. По умолчанию доступ к ним идёт только через `get()`, `getOne()` и `getMany()`, а поля должны быть описаны метаданными в карте объекта.

Опции передаются в параметр `$config` [конструктора xPDO](extending-modx/xpdo/create-xpdo-instance "The xPDO Constructor"):

- `xPDO::OPT_HYDRATE_FIELDS` - если true, поля гидратируются как публичные свойства объекта.
- `xPDO::OPT_HYDRATE_RELATED_OBJECTS` - если true, связанные объекты гидратируются как публичные свойства объекта.
- `xPDO::OPT_HYDRATE_ADHOC_FIELDS` - если true, разрешены и гидратируются ad-hoc поля (также учитывает `xPDO::OPT_HYDRATE_FIELDS`).

## Гидратация полей

Если `xPDO::OPT_HYDRATE_FIELDS` равен true, помимо доступа через `xPDO\Om\xPDOObject::get()` все поля объекта доступны для чтения напрямую как публичные свойства. Пример:

``` php
$object->set('name',$name);
echo $object->name;
```

Поле `name` выведется, если оно описано в схеме объекта.

**Это «сырые» значения**
Прямой доступ к полям объекта даёт только «сырое» значение, загруженное из БД, без метаданных поля и без логики метода `get()` вашего класса `xPDO\Om\xPDOObject` (или родительских классов). Рекомендуется всегда использовать `get()` для доступа к полям объекта, кроме случаев, когда вам нужно сырое значение или нужно обойти логику `get()` по конкретной причине.

## Гидратация ad-hoc полей

Если `xPDO::OPT_HYDRATE_ADHOC_FIELDS` равен true, гидратация полей включается и для произвольных полей, не описанных в карте классов. Допустим, вы хотите задать поле `puns` у объекта Person:

``` php
$object->set('name','Arthur Dent');
$object->set('puns',42);
echo $object->get('name') .' has '. $object->get('puns') . ' puns.';
```

Значение выведется, даже если `puns` нет в схеме.

Доступ к ad-hoc полям как к публичным свойствам зависит от `xPDO::OPT_HYDRATE_FIELDS`.

## Гидратация связанных объектов

Если `xPDO::OPT_HYDRATE_RELATED_OBJECTS` равен true, связанные объекты доступны как публичные свойства. По умолчанию они доступны только через [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne") или [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany"); эта опция, как и `xPDO::OPT_HYDRATE_FIELDS`, делает уже загруженные объекты доступными напрямую. Пример:

``` php
$fordPrefect->getMany('Beers');
foreach ($fordPrefect->Beers as $beer) {
   echo $beer->get('name').'<br />';
}
```

Выведется список всех `Beers`, загруженных через [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany").

**Один и многие**
Объекты, загруженные через [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne"), доступны напрямую как объект этого класса, а через [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany") как массив объектов класса.

## Смотрите также

- [Конструктор xPDO](extending-modx/xpdo/create-xpdo-instance "The xPDO Constructor")
- [Установка полей объекта](extending-modx/xpdo/setting-object-fields "Setting Object Fields")
- [Работа со связанными объектами](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
