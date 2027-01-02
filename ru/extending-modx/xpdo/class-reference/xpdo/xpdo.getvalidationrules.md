---
title: "xPDO.getValidationRules"
description: "Возвращает правила валидации, определённые для класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getvalidationrules"
---

## xPDO::getValidationRules

Возвращает правила валидации класса из его схемы с ключами — именами полей. Каждое правило описывает `name`, `type` и параметры.

Правила складываются от предков к потомкам. Если `inherit` равен `single`, добавляются правила потомков, отсутствующие у родителя. Если правил нет, возвращается пустой массив.

## Синтаксис

```php
array getValidationRules (string $className)
```

## Пример

```php
$rules = $xpdo->getValidationRules('modResource');
```


## Смотрите также

-   [xPDOObject.addValidationRule](extending-modx/xpdo/class-reference/xpdoobject/validation/addvalidationrule "xPDOObject.addValidationRule")
-   [Object Validation](extending-modx/xpdo/class-reference/xpdoobject/validation "Object Validation")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
