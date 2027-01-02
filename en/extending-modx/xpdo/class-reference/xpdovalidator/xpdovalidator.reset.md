---
title: "xPDOValidator.reset"
description: "Clear the validation results and messages."
---

## xPDOValidator::reset

Clears the `results` and `messages` arrays. `validate()` calls `reset()` automatically at the beginning of every run, so a manual call is only needed when you want to discard the current state without validating again.

## Syntax

``` php
void reset ()
```

## Example

``` php
$validator = $obj->getValidator();
$validator->addMessage('name', 'emptyName', 'Please enter a name.');
$validator->reset();
```

## See Also

1. [xPDOValidator.addMessage](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.addmessage)
2. [xPDOValidator.getMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getmessages)
3. [xPDOValidator.getResults](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.getresults)
4. [xPDOValidator.hasMessages](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.hasmessages)
5. [xPDOValidator.reset](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.reset)
6. [xPDOValidator.validate](extending-modx/xpdo/class-reference/xpdovalidator/xpdovalidator.validate)
