---
title: "xPDOValidator.validate"
description: "Выполняет проверку для объекта, прикрепленного к этому валидатору."
translation: "extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate"
---

## xPDOValidator::validate

Выполняет проверку объекта, прикреплённого к валидатору. Необязательный массив `$parameters` принимает ключи `stopOnFail` и `stopOnRuleFail` — они останавливают проверку при первой же ошибке в поле или в правиле.

## Синтаксис

```php
boolean validate ([array $parameters = array()])
```

## Пример

```php
$validator = $obj->getValidator();
if (!$validator->validate()) {
   echo 'Errors occurred!';
}
```

## Смотрите также

1. [xPDOValidator.addMessage](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.addmessage)
2. [xPDOValidator.getMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getmessages)
3. [xPDOValidator.hasMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.hasmessages)
4. [xPDOValidator.validate](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate)
