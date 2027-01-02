---
title: "Использование пользовательских загрузчиков объектов"
translation: "extending-modx/xpdo/custom-object-loaders"
---

## Изменение способа загрузки данных xPDO

Чтобы переопределить загрузку, добавьте любой из этих статических методов в свой производный класс `xPDOObject`, включая класс для конкретного драйвера:

-   `_loadRows`
-   `_loadInstance`
-   `_loadCollectionInstance`
-   `load`
-   `loadCollection`
-   `loadCollectionGraph`

У объектов MODX эти загрузчики уже переопределены: `modAccessibleObject::_loadInstance()` и `_loadCollectionInstance()` вызывают `checkPolicy('load')` и отбрасывают объект при отказе в доступе (`modAccessibleObject.php:35-70`). Если вы переопределяете их для объекта MODX, сохраните или повторите эту проверку.

Для этого используется `xPDO::call()`.

Переопределения нужны для проверки безопасности или обработки i18n перед загрузкой строки.

Смотрите также: [xPDO](extending-modx/xpdo "xPDO") и [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject").
