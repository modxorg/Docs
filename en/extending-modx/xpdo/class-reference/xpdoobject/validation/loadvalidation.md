---
title: "_loadValidation"
_old_id: "1875"
_old_uri: "2.x/class-reference/xpdoobject/validation/loadvalidation"
---

## xPDOObject::_loadValidation

Loads the class's validation rules into the validator. The validator's constructor calls this method, not the body of `getValidator()`; pass `true` to force a reload.

## Syntax

``` php
void _loadValidation ([boolean $reload = false])
```

## Example

``` php
$object->_loadValidation(true);
```

## See Also

- [getValidator](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator "getValidator")
- [addValidationRule](extending-modx/xpdo/class-reference/xpdoobject/validation/addvalidationrule "addValidationRule")
- [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject")