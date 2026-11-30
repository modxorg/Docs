---
title: "validate"
description: "Проверяет значения полей с помощью валидатора объекта."
translation: "extending-modx/xpdo/class-reference/xpdoobject/validation/validate"
---

## xPDOObject::validate()

Проверяет значения полей валидатором из [`getValidator()`](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator "getValidator"); по умолчанию это `xPDO\Validation\xPDOValidator`. Если загрузить валидатор не удалось, метод возвращает `true` и пишет сообщение уровня debug.

`$options` принимает:

-   `stopOnFail` — остановиться после первого столбца с ошибкой;
-   `stopOnRuleFail` — остановиться после первого правила с ошибкой.


## Синтаксис

```php
boolean validate ([array $options = array()])
```
