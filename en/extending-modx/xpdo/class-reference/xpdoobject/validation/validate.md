---
title: "validate"
description: "Validate the field values using the object's validator."
_old_id: "1224"
_old_uri: "2.x/class-reference/xpdoobject/validation/validate"
---

## xPDOObject::validate()

Checks field values with the validator from [`getValidator()`](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator "getValidator"), `xPDO\Validation\xPDOValidator` by default. If no validator loads, the method returns `true` and writes a debug message.

`$options` accepts:

- `stopOnFail` — stop after the first failing column;
- `stopOnRuleFail` — stop after the first failing rule.


## Syntax

``` php
boolean validate ([array $options = array()])
```