---
title: "_loadValidation"
translation: "extending-modx/xpdo/class-reference/xpdoobject/validation/loadvalidation"
---

## xPDOObject::_loadValidation

Загружает в валидатор правила класса объекта. Его вызывает конструктор валидатора, а не тело `getValidator()`; `true` принудительно перезагружает правила.

## Синтаксис

```php
void _loadValidation ([boolean $reload = false])
```

## Пример

```php
$object->_loadValidation(true);
```

## Смотрите также

-   [getValidator](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator "getValidator")
-   [addValidationRule](extending-modx/xpdo/class-reference/xpdoobject/validation/addvalidationrule "addValidationRule")
-   [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject")