---
title: "getOne"
description: "Получает объект, связанный с этим экземпляром посредством отношения внешнего ключа."
translation: "extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone"
---

## xPDOObject::getOne()

Получает объект, связанный с этим экземпляром внешним ключом.

Подходит для отношений 1:? (один:ноль или один) и 1:1. Различие задаётся схемой: установите обнуляемость поля внешнего ключа. Сам `getOne()` не проверяет этот атрибут.

## Синтаксис

```php
xPDOObject|null getOne (
   string $alias,
   [mixed $criteria = null],
   [boolean|integer $cacheFlag = true]
)
```

## Пример

Вывести адрес пользователя из связанного `modUserProfile`:

```php
$user = $modx->getObject('modUser',1);
$profile = $user->getOne('Profile');
echo $profile->get('email');
// выведет "a@bc.com"
```

## Смотрите также

-   [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")
-   [Работа со связанными объектами](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
