---
title: "xPDOValidator.getResults"
description: "Получить результаты проверки, сгенерированные validate()."
translation: "extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getresults"
---

## xPDOValidator::getResults

Возвращает результаты, собранные [validate()](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate "xPDOValidator.validate"). Ключи — имена полей, значения — логические флаги успешности проверки поля. Результаты очищаются в начале каждого вызова `validate()`.

## Синтаксис

``` php
array getResults ()
```

## Пример


``` php
$validator = $obj->getValidator();
$validator->validate();
$results = $validator->getResults();
```

## Смотрите также

1. [xPDOValidator.addMessage](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.addmessage)
2. [xPDOValidator.getMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getmessages)
3. [xPDOValidator.getResults](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getresults)
4. [xPDOValidator.hasMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.hasmessages)
5. [xPDOValidator.reset](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.reset)
6. [xPDOValidator.validate](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate)
