---
title: "xPDO.newQuery"
description: "Создает новый xPDOQuery для указанного класса xPDOObject."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.newquery"
---

## xPDO::newQuery

## Синтаксис

```php
xPDO\Om\xPDOQuery|false newQuery (string $class, [mixed $criteria = null], [boolean|integer $cacheFlag = true])
```

**Действительный класс.** Передайте имя класса объекта — то же, которое используется в [getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject"), [getObjectGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getobjectgraph "xPDO.getObjectGraph"), [getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection") и [getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph").

## Примеры

```php
$xpdo->newQuery('Box');
```

```php
$xpdo->newQuery('Box',array(
   'width:>' => 10,
));
```

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
-   [xPDO](extending-modx/xpdo "xPDO")
