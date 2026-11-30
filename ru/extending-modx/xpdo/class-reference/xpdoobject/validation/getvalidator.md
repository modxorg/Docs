---
title: "getValidator"
description: "Возвращает класс валидатора, настроенный для этого экземпляра."
translation: "extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator"
---

## xPDOObject::getValidator()

Возвращает валидатор для этого экземпляра. Класс берётся из опции `xPDO::OPT_VALIDATOR_CLASS`:

-   по умолчанию — `xPDO\Validation\xPDOValidator`;
-   в MODX 3 — `MODX\Revolution\Validation\modValidator`.

Глобальное имя `xPDOValidator` в 3.x **недоступно**: в `core/include/deprecated.php` нет алиаса, поэтому используйте только имя с пространством имён.

В MODX сообщения проверки проходят через лексикон менеджера. Правила класса загружаются при первом обращении через [`_loadValidation()`](extending-modx/xpdo/class-reference/xpdoobject/validation/loadvalidation "_loadValidation").

## Синтаксис

```php
xPDO\Validation\xPDOValidator|null getValidator ()
```

## Пример

```php
$validator = $object->getValidator();
if ($validator->hasMessages()) {
    print_r($validator->getMessages());
}
```

## Смотрите также

-   [_loadValidation](extending-modx/xpdo/class-reference/xpdoobject/validation/loadvalidation)
-   [validate](extending-modx/xpdo/class-reference/xpdoobject/validation/validate)
-   [isValidated](extending-modx/xpdo/class-reference/xpdoobject/validation/isvalidated)