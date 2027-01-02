---
title: "toArray"
description: "Копирует поля объекта и соответствующие значения в ассоциативный массив."
translation: "extending-modx/xpdo/class-reference/xpdoobject/field-accessors/toarray"
---

## xPDOObject::toArray()

Копирует поля объекта и соответствующие значения в ассоциативный массив.

## Синтаксис

```php
array toArray(
   [string $keyPrefix = ''],
   [boolean $rawValues = false],
   [boolean $excludeLazy = false],
   [boolean|integer|string|array $includeRelated = false])
)
```


-   `keyPrefix`: префикс ключей каждого поля.
-   `rawValues`: `true` — вернуть необработанные значения, `false` — получить их через `xPDOObject->get()`. Обычно нужен `->get()`.
-   `excludeLazy`: исключить ленивые поля из результата. По умолчанию xPDO включает их и запрашивает из базы перед возвратом значения.
-   `includeRelated`: включает уже загруженные связанные объекты.
    -   Целое число — все загруженные объекты до указанной глубины графа.
    -   Строка — только загруженные объекты, соответствующие представлению графа JSON.
    -   Массив — только загруженные объекты, соответствующие массиву графа.
    -   `true` — все загруженные сейчас связанные объекты.

## Примеры

Все поля и значения:

```php
$object->set('name','John Lo');
$object->set('email','jlo@gmail.com');
$a = $object->toArray();
print_r($a);
// prints "Array ( [name] => John Lo [email] => jlo@gmail.com )"
```

Ключи с префиксом `dev_`:

```php
$object->set('name','Mark');
$object->set('version','1.0');
$a = $object->toArray('dev_');
print_r($a);
// prints "Array ( [dev_name] => Mark [dev_version] => 1.0 )"
```

## Смотрите также

-   [fromArray](extending-modx/xpdo/class-reference/xpdoobject/field-accessors/fromarray "fromArray")
-   [fromJSON](extending-modx/xpdo/class-reference/xpdoobject/field-accessors/fromjson "fromJSON")
-   [toJSON](extending-modx/xpdo/class-reference/xpdoobject/field-accessors/tojson "toJSON")
