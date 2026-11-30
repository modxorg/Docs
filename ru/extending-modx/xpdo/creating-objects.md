---
title: "Создание объектов"
translation: "extending-modx/xpdo/creating-objects"
---

## Что такое Объект?

Объект в xPDO — это абстрактное представление строки таблицы базы данных в виде класса. xPDO определяет такие объекты через `xPDO\Om\xPDOObject`.

## Создание объекта

Создавайте объекты через `xPDO::newObject()`.

Создадим объект `Box`, описанный в модели:

```php
$myBox = $xpdo->newObject('Box');
```

Можно сразу задать значения полей:

```php
$myBox = $xpdo->newObject('Box',array(
   'width' => 5,
   'height' => 12,
   'color' => 'red',
));
```

Вторым параметром `newObject()` первичный ключ задать нельзя. После `newObject()` задайте его через `fromArray()`, передав `setPrimaryKeys` равным `true`.

Объект живёт только в памяти, пока не вызван [save](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save "save"). Дальше его можно изменить: [Установка полей объекта](extending-modx/xpdo/setting-object-fields "Установка полей объекта").

До xPDO 2.1.1-pl xPDO создавал таблицу автоматически, если её ещё не было и класс объекта описывал эту таблицу. Начиная с 2.1.1-pl для этого нужно `xPDO::OPT_AUTO_CREATE_TABLES = true`. Таблицы модели лучше создавать явно в скрипте установки, а не полагаться на автоматическое создание, которое не было обязательным в ранних выпусках xPDO. Явное создание таблиц из модели — в [xPDOManager.createObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createobjectcontainer "xPDOManager.createObjectContainer").

## Смотрите также

-   [xPDO.newObject](extending-modx/xpdo/class-reference/xpdo/xpdo.newobject "xPDO.newObject")
-   [xPDOManager.createObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createobjectcontainer "xPDOManager.createObjectContainer")
