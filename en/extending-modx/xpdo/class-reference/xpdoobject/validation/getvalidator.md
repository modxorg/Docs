---
title: "getValidator"
description: "Get the validator class configured for this instance."
_old_id: "1182"
_old_uri: "2.x/class-reference/xpdoobject/validation/getvalidator"
---

## xPDOObject::getValidator()

Returns the validator for this instance. Its class comes from `xPDO::OPT_VALIDATOR_CLASS`:

- default — `xPDO\Validation\xPDOValidator`;
- in MODX 3 — `MODX\Revolution\Validation\modValidator`.

The global name `xPDOValidator` is **not** available in 3.x: `core/include/deprecated.php` defines no alias for it, so use the namespaced name.

In MODX, validation messages pass through the manager lexicon. The class's rules load on first use through [`_loadValidation()`](extending-modx/xpdo/class-reference/xpdoobject/validation/loadvalidation "_loadValidation").

## Syntax

``` php
xPDO\Validation\xPDOValidator|null getValidator ()
```

## Example

``` php
$validator = $object->getValidator();
if ($validator->hasMessages()) {
    print_r($validator->getMessages());
}
```

## See Also

- [_loadValidation](extending-modx/xpdo/class-reference/xpdoobject/validation/loadvalidation)
- [validate](extending-modx/xpdo/class-reference/xpdoobject/validation/validate)
- [isValidated](extending-modx/xpdo/class-reference/xpdoobject/validation/isvalidated)