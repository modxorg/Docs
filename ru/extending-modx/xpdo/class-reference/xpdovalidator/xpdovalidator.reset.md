---
title: "xPDOValidator.reset"
description: "Очистить результаты проверки и сообщения."
translation: "extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.reset"
---

## xPDOValidator::reset

Очищает массивы `results` и `messages`. Метод `validate()` вызывает `reset()` автоматически в начале каждого запуска, поэтому вручную его нужно вызывать только тогда, когда требуется сбросить текущее состояние без повторной проверки.

## Синтаксис

``` php
void reset ()
```

## Пример

``` php
$validator = $obj->getValidator();
$validator->addMessage('name', 'emptyName', 'Please enter a name.');
$validator->reset();
```

## Смотрите также

1. [xPDOValidator.addMessage](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.addmessage)
2. [xPDOValidator.getMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getmessages)
3. [xPDOValidator.getResults](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getresults)
4. [xPDOValidator.hasMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.hasmessages)
5. [xPDOValidator.reset](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.reset)
6. [xPDOValidator.validate](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate)
